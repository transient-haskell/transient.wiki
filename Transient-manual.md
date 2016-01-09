Consider this program, written in Haskell:


```haskell
import Control.Monad(forM)

main= do
    putStrLn "What is your name?"
    name <- getLine
    forM[1..10 :: Int] $ \ n -> do
             print name
             print n
```

This program print  your name ten times. It uses the IO monad. That means that the do block executes IO computations. Haskell has no loop keywords so `forM` is a normal routine. it takes ten integers in succession and call a function with each one of the values.

Neither `[1..10]` is a language construction. it is a list of 1 to then.

Let's look at how this program should be with the Transient monad: 


```haskell
import Control.Monad(forM)
import Transient.Base

main= keep $ do
    liftIO $ putStrLn "What is your name?"
    name <- liftIO $ getLine
    forM[1..10 :: Int] $ \ n -> liftIO $ do
             print name
             print n
```

Almost exactly the same. Since the do block now run the Transient monad, I use keep to convert it to IO, which is what main expects:

```haskell
keep :: TransIO a -> IO a
```

Since `getLine` and all the rest of the computations run in the IO monad, I have to use `liftIO`to lift them to the Transient monad.

So the above code is absurd: I had no advantage using  TransIO here. 

What if I want to run in parallel the ten lines?

```haskell
import Transient.Base
import Transient.Nondetermism

main= keep $ do
    liftIO $ putStrLn "What is your name?"
    name <- liftIO $ getLine
    n <- choose'[1..10 ::Int] 
    liftIO $ do
             print name
             print n
```

Now this is another history: this time `choose'` is a Transient primitive that stop the current thread and launch a thread for each one of the elements in the list. Since the  main thread dies, the computation could finish before the launched threads complete. This is the reason for the name "transient": because it manages transient threads. And this is why the name of `keep`. it prevent the program from exiting when the main thread dies. `exit` will escape the `keep` block.

How is `choose` defined?  it uses `async`  to get an idea of what `async` does look at this program:

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   th <- liftIO $ myThreadId
   print th
   r <- async $ do threadDelay 1000000; return "hello"
   th' <- liftIO $ myThreadId
   print th'
   print r
```

`async` stop the initial thread and spawn another  that executes the computation given as his parameter and continues with the rest. The great advantage of `async` is that it is composable:

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   r <- (,) <$> async (do threadDelay 1000000; return "hello")
            <*> async (return "world")
   liftIO $ print r
```

will print `("hello","world")` .

In this applicative expression, both `async` operations are executed in parallel, within different threads. when the first finish, it inspect the result of the other. If it has not yet a result, the inspecting thread stores his result and dies. When the other thread finish, he will see the result of the previous one, will complete the applicative expression and will print the result. The computation brought to `async` in the IO monad:

```haskell
async :: IO a -> TransIO a
```

This is an example of how transient can express concurrency in a composable way.

what if one of the `async` statements are suppressed?

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   r <- (,) <$> async (do threadDelay 1000000; return "hello")
            <*> liftIO (return "world")
   liftIO $ print r
```

it will produce the same result. Without async, is the original thread the one that execute the IO computation instead of dying. 

Let's see what is the difference with this other expression:

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   th <- liftIO myThreadId
   r <- async (do threadDelay 1000000; return "hello")
            <|> async(return "world")
   th' <- liftIO myThreadId
   liftIO $ print (th, th', r)
```

Output:

    (ThreadId 89,ThreadId 91,"world")
    (ThreadId 89,ThreadId 90,"hello")
 
See that there are two responses instead of one. I included the thread ids to show what happens here: The alternative expressions trigger two parallel independent threads: 90 and 91, like `choose'`.  The first that finish is the one of "world" since it has no delay.

But if we supress the second async (and put `liftIO` which has the same type):

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   th <- liftIO myThreadId
   r <- async (do threadDelay 1000000; return "hello")
            <|> liftIO(return "world")
   th' <- liftIO myThreadId
   liftIO $ print (th, th', r)
```

Output:

    (ThreadId 91,ThreadId 91,"world")
    (ThreadId 91,ThreadId 92,"hello")

Now the "world" thread is the original thread that initiated the computation.

Thus, the operator <|> can express parallelism with `async`. If you manage haskell folds, now you can imagine how to define `choose` with `async` and `<|>`

Note that since the operaton <|> if the first term does not fail, the second never executed. `async` forces the failure of the current computation so it gives the opportunity to execute the second.

Failure in the alternative computation is expressed with `empty`:  `stop` is a synonym. It interrupts the current execution sequence. It is  performed by an internal Maybe monad.
```haskell
main= keep $ do
    liftIO $ print "hello"
    stop
    liftIO $ print "world"
```

will never print "world"

```haskell
main= keep $ 
  do
    liftIO $ print "hello"
    stop
    liftIO $ print "world"
 <|>
  do
    liftIO $ print "another world"
```

will print 

    "hello"
    "another world"


