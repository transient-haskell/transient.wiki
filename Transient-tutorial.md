![](http://upload.wikimedia.org/wikipedia/commons/thumb/9/9f/Orca_pod_southern_residents.jpg/300px-Orca_pod_southern_residents.jpg)
Introduction
------------
This is a quick guide for programmers who want to use Trasient. For a description of the internals for haskellers, see the [README](https://github.com/agocorona/transient/blob/master/README.md)

Transient gives the heavy-lifting  effects necessary for making the programmer, even the beginner Haskell programmer, to concentrate in solving the problem at hand instead of dealing with the haskell language. 

All effects can be combined freely: multi-threading, distributed computing, event handling, early termination, state management, Web interfaces, console IO, backtracking and anyone that you may need.

It is not a domain specific language. That means that it does not encapsulate effects in order to restrict the programmer to a single domain. It is general purpose and it is probably the most higher level way of programming ever, but the code has very little overhead and everything is composable. 

What *composable* means is something that you will understand and appreciate as soon as you read this tutorial. 

Transient does not emphasizes the purity of Haskell. It tries to fulfill the promise of Haskell as the most fine imperative language. Since, except number crunching, ninety percent of computer engineering is about programming effects, Transient is for these kinds of problems (and for number crunching too) and raises computer engineering to a new level. 

Am I overstating? Judge for yourself.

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
import Transient.Indetermism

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
Asynchronicity is at the hearth of Transient. It was explicitly done to allow full composability in presence of asynchronous input-output. That means that you don´t have to break your program in pieces because it receives asynchronous inputs like events, network requests, hardware interrupts or console input.

How is `choose` defined?  it uses `async`.  To get an idea of what `async` does, look at this program:

```haskell
import Transient.Base
import Control.Concurrent

main= keep $ do
   th <- liftIO  myThreadId
   print th
   r <- async $ do threadDelay 1000000; return "hello"
   th' <- liftIO  myThreadId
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

it will produce the same result, but this time, the original thread is the one that execute the IO computation of the second term, instead of dying. 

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

Some recapitulation: To present a synchronous interface to something inherently asynchronous is a great abstraction in computing. That is what the OS does with files: When your program read a file, he pretend that your program wait for the output of the file system, but really your program is stopped. is the OS (or the GHC runtime) the one that stop your thread and resume it when the data is available. That is what `async` does, but since he has not ownership of thread management, he restart it as another thread. The OS, or the GHC runtime does a monadic friendly composition for IO operations, but it does not allow the same for applicative and alternative operations. IO operations block, so they can not be composed, so your program can not compose and at he same time, perform parallelism and concurrency.

usually, when doing concurrency by means of forkIO or with some higher level libraries like `async`, a controlling thread wait for other spawned threads, so the resulting component is inherently single threaded. Transient is inherently multithreaded and can generate multithreaded components that can me composed with others.

If you know how to manage folds, now you can imagine how to define `choose` with `foldl` `async` and `<|>`

Note that in the alternative operator `<|>` by definition, if the first term does not fail, the second never is executed. `async` forces the failure of the current executing thread so it gives the opportunity to execute the second. This allows `<|>` to compose an arbitrary number of `async` computations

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

Imagine `waitEvents` used to spawn a blocking IO call that waits for input coming from a communication channel, for example.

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

`SLast` `SDone` and `SError` prevent `parallel` from spawning again the IO computation. An `SMore` result will force the respawn of the IO computation again. The latter can be used for streaming asynchronous inputs (events) in the computation. Now you can understand the definition of `choose` above. 

On the contrary `waitEvents` spawn endlessly the IO computation:

```haskell
waitEvents ::   IO b -> TransientIO b
waitEvents io= do
   SMore r <- parallel (SMore <$> io)
   return r
```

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

A different thread control primitive is `oneThread`: if a new thread is spawned, it kill all the alive threads that were spawned previously by the current computation and all their children. It has a reasonable use with `parallel` and `waitEvents` rather than with `choose` since the latter produces bursts of threads that would try to kill between themselves, while the former ones produce them in sequence.

console input output
--------------------

To allow composability and multithreading, console input must be non blocking, and this is a characteristic of the transient input primitives. You saw `input`, that wait for one string. `option` is another input primitive:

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

`option`uses `waitEvents` and it is feed by a  background thread spawned by `keep`.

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
    >ops
    "ops" chosen
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2
    >op1
    "op1" chosen
    "op1"
    >op2
    "op2" chosen
    "op2"
    >ops
    "ops" chosen
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2

But also note that whenever you enter "ops" the two options are displayed again. And note that all the options are active simultaneously. If you have complex trees and you want to make active a single branch, use `oneThread` associated with the alternative expression. It will disable (kill) the options that do not correspond with the current branch.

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

Yes, the three options are displayed at the first shoot, since `return ""` makes the computation progress beyond the first option:

    Press end to exit
    Enter  "ops"    to: see the two options
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2
    >op1
    "op1" chosen
    "op1"
    >op2
    "op2" chosen
    "op2"
    >ops
    "ops" chosen
    Enter  "op1"    to: op1
    Enter  "op2"    to: op2

option does not only return strings. It can return anything that has Read/Show instances:

```haskell
option :: (Typeable b, Show b, Read b, Eq b) => b -> String -> TransientIO b
```

This is a haskell "boutade":

```haskell
 keep $ do
   r<- foldl  (<|>) empty [option (i :: Int) ("return this number")| i<- [1..5 :: Int]]
   liftIO $ print r
```

It displays five integer options to choose from.

when `input` is invoked, it ask for an expression until it validates, but oncce it is validated, it does not ask again.

```haskell
input :: (Typeable a, Read a) => (a -> Bool) -> TransIO a
```
As any transient primitive, it is not blocking. While input is running the  `option`s are active and watching, so you can interrupt the current branch by activating an `option`.

Programmer defined State
------------------------

You can define your own data types, store them  using `setSData` and read them later using `getSData`. Session state is handled like the state in a state monad, but you can store and retrieve as much different kinds of data as you like. The session data management uses the type of the data to discriminate among them. But the semantic is the same. This means that if you add or update some session data, the change is available for the next sentences in the execution, but not in the previous ones.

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

I like how `getSData` return the data, apparently out of thin air!. It uses the type of the result to locate the data in the global state of the Transient monad. For this reason it needs to be `Typeable`.

getSData :: Typeable a => TransIO a

What happens if there is no such data? Simply, the computation stop. if `doSomething` find no Person data it will stop the current branch.  

This may be good specially when there are alternative computations:

```haskell
processPerson <|> processOther
```

That will execute processOther if there is no Person data.

If the type system can not deduce the type of the data that you want to recover, then you can annotate the type:

```haskell
getSData :: TransIO Person
```

Sometimes you need to be sure that there is data available. 

The line below return `p` if there is not data stored for the type of `p`:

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
This other produces a message, but continue execution if an alternative branch is available:

```haskell
getSData <|> (liftIO (putStrLn "Person data not avilable") >> stop) :: TransIO Person
```

Backtracking
------------

Multithreaded non-determinism
-----------------------------
I told you about `choose`. It is the basic multi-threaded non deterministic primitive. Any combination of `async` and `<|>` can perform multithreaded non-determinism either. You can see some examples above in the introduction.

Any example of non-determinism that works for the list monad can be executed in the Transient monad.

```haskell
import Transient.Base
import Transient.Nondeterminism
import Control.Concurrent

main=  do
      x <- choose  [1,2,3]
      y <- choose  [4,5,6]
      th <- liftIO myThreadId
      return (x,y,ThreadId)
```

Will print all the combinations of `x` and `y` and the thread that produced the output.
 
Unlike in the case of the list monad, each result is printed in a different line. 

If you want the results in a list, `collect` will do it:

```haskell
collect :: Int -> TransIO a -> TransIO [a]
```

It will gather the number of results indicated by the first parameter. Then it will finish the rest of the active threads. if the number is 0, it will wait until there is no thread active.

Since, unlike the list monad, the transient monad is multi-threaded and can perform IO, non determinism can be used to perform complex divide-and-conquer computations by slightly modifying single threaded programs. 

A more detailed description of the non-deterministic effects of transient is [here](https://www.schoolofhaskell.com/user/agocorona/beautiful-parallel-non-determinism-transient-effects-iii?show=tutorials#) where you can see how a multi-threaded file search can be performed slightly modifying a single-threaded program, so that the transient program has *less* lines of code. 

Event variables: publish/suscribe
---------------------------------

Look at this:

```haskell
import Transient.EVars

main= keep $ do
  var <- newEVar
  comp1 <|>  comp3
  liftIO $ putStrLn "world"

comp1= do
   r <- readEVar var
   liftIO $ putStrLn r

comp2= writeEVar var "hello"

```

Will print

```
   hello
   world
```
`EVars` are event vars. They allows the communication of two different branches of a transient computation. When an EVar is updated anywhere with `writeEVar`, all branches which are reading that EVar with `readEVar` will be executed in order. 

When all of then are executed, the code that is after `writeEVar` is executed.

To release a branch from executing each time a EVar is updated, `unsubscribe` would do it:

```Haskell
r <- readEVar var
unsuscribe var
```

will de-register this branch , so the next time the var is updated, it will not be executed. 

Remote execution
----------------

The new basic primitives of Transient are `wormhole`  and `teleport` (now only available in the ghcjs branch).  The first open a connection with a remote node. the second uses this opened connection to translate the computation back and forth between the two nodes.

For example, to run something in a node:

```haskell
runAt :: Loggable a => Node -> Cloud a -> Cloud a
runAt node something= 
      wormhole node $ do
           teleport
           r <- something
           teleport
           return r
```
In that example  `teleport` is invoked two times one translates the computation to the remote node, the other translates the result to the initial node again. The result is what we intended: the execution of `something` in the remote node and get the result back. 

`Cloud` is a monad on top of `TransIO` that I added just to force the programmer to log the results of the computations.
`local` does this logging. 

```haskell
local :: Loggable a => TransIO a -> Cloud a

sommething= local <any TransIO expression>
```

The name evokes the fact that once the computation is logged, `teleport` will not execute this computation in the remote node. More on that later. 

The nice and unique thing about these two primitives is that they produce composable components, as allways in transient. It means that `runAt` can be combined with monadic, applicative and alternative combinators. `runAt` (also called callTo) [is in fact a composable primitive of transient](https://www.schoolofhaskell.com/user/agocorona/moving-haskell-processes-between-nodes-transient-effects-iv#forwarding-events-across-the-network).

For examaple, monadic composition can be used to orchestrate a process using different nodes:

```haskell
do
   x <- runAt node1 calc
   y <- runAt node2 calc2
```
In the first example, there may be further teleport sentences, so the computation goes back and forth as many times as you like. Also, the body of a `wormhole` can invoke further wormholes to other nodes, so a process executing on the cloud can get as complex and use as many nodes as you may need. That means that `calc` and `calc2` in the above example could invoke computations in other nodes and so on. Isn't nice?

How a Cloud computation is executed? with `runCloud`:

```haskell
runCloud :: Cloud a => IO a
```

A process that only watch for remote request uses `listen`:

```haskell
listen ::  Node ->  Cloud ()
```
The `Node` data has information about the host and the port. `listen` open the port and wait for requests. It spawn asynchronously a thread for each request using `parallel`. 

Unlike in cloud Haskell and other distributed frameworks that use static closures, Transient distributed programs shouldn't have to be identical in all the nodes, neither the nodes have to share the same architecture. It is enough to share the same code that is called. 

To be continued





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