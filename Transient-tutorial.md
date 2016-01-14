
Introduction
------------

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

Neither `[1..10]` is a language construction. it is a list of 1 to ten Integers.

Let's look at how this program should be with the Transient monad: 


```haskell
import Control.Monad(forM)
import Transient.Base

main= keep $ do
    liftIO $ putStrLn "What is your name?"
    name <- input (const True) :: TransIO String
    forM[1..10 :: Int] $ \ n -> liftIO $ do
             print name
             print n
```

Almost exactly the same. Since the do block now run the Transient monad, I use `keep` to convert it to IO, which is what main expects:

```haskell
keep :: TransIO a -> IO a
```

input is a Transient primitive for console IO. It user a validation expression `const True` means that it accept any string. But I will talk about it later.

Since `print` and all the rest of the computations run in the IO monad, I have to use `liftIO`to lift them to the Transient monad.

I had no advantage using `TransIO` here. It is a chain of liftings and unliftings between TransIO and IO to do things that IO can do alone. 

What if I want to run in parallel the ten lines?

```haskell
import Transient.Base
import Transient.Nondetermism

main= keep $ do
    liftIO $ putStrLn "What is your name?"
    name <- input (const True) :: TransIO String
    n <- choose'[1..10 ::Int] 
    liftIO $ do
             print name
             print n
```

Now this is another story: this time `choose'` is a Transient primitive that stop the current thread and launch a new thread for each one of the elements in the list. Since the  main thread dies, the computation could finish before the launched threads complete. This is the reason for the name "transient": because it manages transient threads. And this is why the name of `keep`. it prevent the program from exiting when the main thread dies. `exit` will escape the `keep` block.

Asynchronous primitives
-----------------------
Asynchronicity is the earth of Transient. It was explicitly done to allow full composability in presence of asynchronous input-output. That means that you don´t have to break your program in pieces because it receives asynchronous inputs like events, network requests, hardware interrups or console input.

How is `choose` defined?  it uses `async`.  To get an idea of what `async` does look at this program:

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

`async` stop the initial thread and spawn another  that executes the computation given as his parameter and continues with the rest of the computation. The great advantage of `async` is that it is composable:

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   r <- (,) <$> async (do threadDelay 1000000; return "hello")
            <*> async (return "world")
   liftIO $ print r
```

will print `("hello","world")` .

This is an example of how transient can express concurrency in a composable way.

In this applicative expression, both `async` operations are executed in parallel, within different threads. when the first finish, it inspect the result of the other. If it has not yet a result, the inspecting thread stores his result and dies. When the other thread finish, he will see the result of the previous one, will complete the applicative expression and will print the result. The computation brought to `async` run the IO monad:

```haskell
async :: IO a -> TransIO a
```

what if , in the above composition, one of the `async` statements are suppressed?

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   r <- (,) <$> async (do threadDelay 1000000; return "hello")
            <*> liftIO (return "world")
   liftIO $ print r
```

it will produce the same result, but this time, without async, is the original thread the one that execute the IO computation instead of dying. 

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
 
See that there are two responses instead of one. I included the thread ids to show what happens here: The alternative expressions trigger two parallel independent threads: 90 and 91.  The first that finish is the one of "world" since it has no delay.

But if we suppress the second async (and put `liftIO`, which has the same type):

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

The output is sligtly different:

    (ThreadId 91,ThreadId 91,"world")
    (ThreadId 91,ThreadId 92,"hello")

Now the thread that print "world" is the original thread (91) that initiated the computation.

Thus, the operator <|> can express parallelism with `async`. 

If you know how to manage folds, now you can imagine how to define `choose` with foldl `async` and `<|>`

Note that in the alternative operator `<|>` by definition, if the first term does not fail, the second never is executed. `async` forces the failure of the current executing thread so it gives the opportunity to execute the second.

Failure in the alternative computation is expressed with `empty`.  `stop` is a synonym. It interrupts the current execution sequence. It is  performed by an internal Maybe monad.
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


`async` is a form of asyncronous execution. but there are more asynchronous primitives. `waitEvents` perform async repeatedly:

```haskell
import Transient.Base
main= keep $ do
  r <- waitEvents $ do threadDelay 1000000 ; print "hi"
  liftIO $ print r
```
will print "hi" once each second. 

Imagine `waitEvents` used to spawn a blocking call that waits for input coming from a communication channel, for example.

The general form of parallelism is `parallel`. All the asynchronous primitives use `parallel`. Let's see for example an implementation of `choose` is implemented in terms of `parallel`:

```haskell
import Transient.Base
choose  ::  [a] -> TransientIO a
choose []= empty
choose   xs = do
    evs <- liftIO $ newIORef xs
    r <- parallel $ do
           es <- atomicModifyIORef' evs $ \es -> let !tes= tail es in (tes,es)
           case es of
            [x]  -> return $ SLast x
            x:_  -> return $ SMore x
    return $ toData r
    where
    toData r= case r of
      SMore x -> x
      SLast x -> x
```

`parallel` creates threads that continue the monadic sequence, like `waitEvents` but it tell the computation if the current thread is the last or there are more. It also may signal errors or the done condition. In the above example, only more and last are used. The types are:

```haskell
parallel  ::    IO (StreamData b) -> TransientIO (StreamData b)

data StreamData a=  SMore a | SLast a | SDone | SError String deriving (Typeable, Show,Read)
```

`SLast` `SDone` and `SError` prevent `parallel` from spawning again the IO computation. On the contrary `waitEvents` spawn endlessly the IO computation.

Thread control
--------------

`choose` spawn a thread for each entry. That may be not optimal specially if the work to be done is light, like in the above examples. To limit the number of threads, use  `threads`:

```haskell
main= keep $ do
    liftIO $ putStrLn "What is your name?"
    name <- input (const True) :: TransIO String
    n <- threads 2 $ choose[1..10 ::Int] 
    liftIO $ do
             threadDelay 1000000
             print name
             print n
```

you can see how the number of threads change the way the results are printed: with no thread limit, all the threads will be spawned at the same time, and after a second, all the result will be presented simultaneously. with `threads 1` you will have one result each second and so on. 

A different thread control primitive is `oneThread`: if a new thread is spawned, it kill all the others alive threads that were spawned previously by the computation taken as parameter. It has a reasonable use with `parallel` and `waitEvents` rather than with `choose` since the latter produces bursts of threads that would try to kill between themselves, while the former ones produce them in sequence.

console input output
--------------------

To allow composability and multithreading, input must be non blocking, and this is a characteristic of the transient input primitives. You saw `input` that wait for one string. `option` is another input primitive:

```haskell
main= keep $ do
   r <- option "op" "to go to the options below"
   print r
```

will output

    >op
    op chosen
    op

The first line is the input, the second, tell that "op" has been detected and the third is the result.

`option can be composed:

```haskell
main = keep $ do
  r <- option "op1"  "op1" <|>  option "op2" "op2"
  liftIO $ print r
```
you can enter either of the two options. If you do not enter one of them, the computation will not progress.

`option`uses `waitEvents` and it is feed by a  background thread spawned by `keep`. each option inspect the input until it matches, then waitEvents executes the continuation. 

So this code:

```haskell
main = keep $ do
  option "ops"  "see the two options"
  r <- option "op1"  "op1" <|>  option "op2" "op2"
  liftIO $ print r
```
will show the two options only if you enter "ops"

    Press end to exit
    Enter  "ops"    to: see the two options
    ops
    "ops" chosen
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2
    op1
    "op1" chosen
    "op1"
    op2
    "op2" chosen
    "op2"
    ops
    "ops" chosen
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2

But also note that whenever you enter "ops" the two options are displayed again. And note that all the options are active simultaneously. If you have complex trees and you want to make active a single branch, use `oneThread` associated with the alternative expression:

```haskell
oneThread  $ option1 <|> option2 <|> option3....
```

What happens if in the previous example I add  `<|> return ""`  to the first option?

```haskell
main = keep $ do
  option "ops"  "see the two options" <|> return ""
  r <- option "op1"  "op1" <|>  option "op2" "op2"
  liftIO $ print r
```

Yes, the three options are displayed at the first shoot, since the return makes the computation progress beyond the first option:

    Press end to exit
    Enter  "ops"    to: see the two options
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2
    op1
    "op1" chosen
    "op1"
    op2
    "op2" chosen
    "op2"
    ops
    "ops" chosen
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2

option does not only return strings. It can return anything that has Read/Show instances:

```haskell
option :: (Typeable b, Show b, Read b, Eq b) => b -> String -> TransientIO b
```

This is a haskell boutade:

```haskell
 keep $ do
   r<- foldl  (<|>) empty [option (i :: Int) ("return this number")| i<- [1..5 :: Int]]
   liftIO $ print r
```

It displays five integer options.

`input` when invoked, ask for an expression once and validates it, but does not ask again.

```haskell
input :: (Typeable a, Read a) => (a -> Bool) -> TransIO a
```

State
-----

You can define your own data types, store them  using `setSData` and read them later using `getSData`

```haskell

import Transient.Base
import Data.Typeable

data Person = Person{name :: String, age :: Int} deriving Typeable

main= keep $ do
     setSData $ Person "Alberto"  55
     processPerson

processPerson= do
     Person name age <- getSData
     liftIO $ print (name, age)
```

I like how  `getSData` return the data out of thin air apparently. It uses the type of the result to locate the data in the global state of the Transient monad. For this reason it needs to be `Typeable`.

getSData :: Typeable a => TransIO a

What happens if there is no such data? Simply, the computation stop. if `doSomething` find no Person data it will stop all the computation.  

This may be good specially when there are alternative computations:

```haskell
processPerson <|> processOther
```

That will execute processOther if there is no Person data.

If the type system can not deduce the type of the data that you want to recover, then you can annotate the type of the data that you want to return:

```haskell
getSData :: TransIO Person
```

But sometimes you like to be sure that there is data available. This return p if there is not data stored for the type of p:

```haskell
getSData <|>  return p
```
This other does the same than above but set the session data for that type:

```haskell
getSData <|> (setSData p >> return p)
```
This other produces an error if the data is not available:

```haskell
getSData <|> error "Person data not avilable"  :: TransIO Person
```
This other poduces a message, but continue execution if an alternative branch is available:

```haskell
getSData <|> (liftIO (putStrLn "Person data not avilable") >> stop) :: TransIO Person
```

Backtracking
------------

Non determinism
---------------

Event variables: publish/suscribe
---------------------------------

Remote execution
----------------

Remote streaming
----------------

Remote installation of services
-------------------------------

Distributed Computing: Map-Reduce
---------------------------------

Transient in the Web Browser
----------------------------

Web Programming: HPlayground
----------------------------
