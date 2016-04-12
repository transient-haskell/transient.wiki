![](http://upload.wikimedia.org/wikipedia/commons/thumb/9/9f/Orca_pod_southern_residents.jpg/300px-Orca_pod_southern_residents.jpg)
Introduction
------------
This is a quick guide for programmers who want to use Transient. For a description of the internals for haskellers, see the [README](https://github.com/agocorona/transient/blob/master/README.md)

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

usually, when doing concurrency by means of forkIO or with some higher level libraries like `async`, a controlling thread wait for other spawned threads, so the resulting component is inherently single threaded. Transient is inherently multithreaded and can generate multithreaded components that are composable.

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
   r <- option "op" "choose this option"
   print r
```

will output

    press "op"  to: choose this option"
    >op
    op chosen
    op

The second line is the input, the second, tell that "op" has been detected and the third is the result.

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
`EVars` are event vars. They allows the communication of two different branches of a transient computation. When an EVar is updated anywhere with `writeEVar`, all branches which are reading that EVar with `readEVar` will be executed. 

In previous releases, When all of then are executed, the code that is after `writeEVar` is executed. Now everything executes in parallel follwing more the philosophy of Transient.

`delEVar` will delete the EVar and all its subscriptors calling `readEVar`

Remote execution : The Cloud monad
----------------------------------

The new basic primitives of Transient are `wormhole`  and `teleport` (now available in the HEAD branch).  The first open a connection with a remote node. the second uses this opened connection to translate the computation back and forth between the local and remote nodes. Each time that `teleport` is called, the computation changes from a node to the other.

For example, to run something in a remote, there is a primitive `runAt` defined as:

```haskell
runAt :: Loggable a => Node -> Cloud a -> Cloud a
runAt node something= 
      wormhole node $ do
           teleport
           r <- something
           teleport
           return r
```

In that example  `teleport` is invoked two times; one translates the computation to the remote node, the other translates the result to the initial node again. The result is what we intended: the execution of `something` in the remote node and get the result back. 

These two primitives `wormhole` and `teleport` allow to use a single connection to migrate code back and forth at different places without breaking composability. this means that the code that uses these two primitives is fully composable for the first time in cloud computing!  

But there is more, it is possible to perform streaming in both directions. More on that later.

`Cloud` is a monad on top of `TransIO` that I added just to force the programmer to log the results of the computations.
`local` does this logging. 

```haskell
local :: Loggable a => TransIO a -> Cloud a

-- the something of the previous example:
something= local <any TransIO expression>
```

The name evokes the fact that once the computation is logged, `teleport` will recover the value of this computation in the remote node. More on that later. 

In the other side, for values that are not serializable, the Cloud monad can execute it in the remote node too:

```haskell
onAll :: TransIO a -> Cloud a
```

A computation with `onAll` is executed in both nodes, the local and the remote one, when the computation pass trough `teleport`. 

The nice and unique thing about these two primitives is that they produce composable components, as allways in transient. It means that `runAt` can be combined with monadic, applicative and alternative combinators. `runAt` (also called `callTo`) [is in fact a composable primitive of transient](https://www.schoolofhaskell.com/user/agocorona/moving-haskell-processes-between-nodes-transient-effects-iv#forwarding-events-across-the-network).

For examaple, monadic composition can be used to orchestrate a process using different nodes:

```haskell
do
   x <- runAt node1 calc
   y <- runAt node2 calc2
```

In the first example, there may be further teleport sentences, so the computation goes back and forth as many times as you like. Also, the body of a `wormhole` can invoke further wormholes to other nodes, so a process executing on the cloud can get as complex and use as many nodes as you may need. That means that `calc` and `calc2` in the above example could invoke computations in other nodes and so on. Isn't nice?

The applicative, monadic and alternative operators, used with `runAt` since permit parallel and concurrent executions amond different nodes, can be combined to create complex cloud operations:

```haskell
    r <- runAt (node1) (return "hello ") <> runAt (nodes2) (return "world")
    lliftIO $ putStrLn r
```
This program will return "hello" from the first node and "world" from the second one. Then will compose both using the monoid instance, that in the case of strings is the composition of the strings, and will print

     > hello world

This program return two results

```haskell
helloWorld= do
   runAt node1 (return "hello ") <>  (runAt node2 (return "world1") <|> runAt node3 (return "world2")
   lliftIO $ putStrLn r
```
With return two results:

    > hello world1
    > hello world2

In whatever order. 

It can be used to implement resilience: we can stack alternative computations and get the first response:

```haskell
resilientWorld= collect 1 $ runCloud helloWorld
```
Will take the first response whatever node it comes from, and will discard the second .

To make resilient also the first call, simply add another alternative node that return "hello".

```haskell`
runCloud :: Cloud a -> TransIO a
```

Is the opposite of `local` . Really, a Cloud computation is a transient one with a very thin layer in order to assure that the type system make the program aware of the need to log the and recover intermediate result in order to re-create the closures at the remote node.

How a Cloud computation is executed? with `runCloudIO`:


```haskell
runCloudIO :: Cloud a => IO a
```

A process that only watch for remote request uses `listen`:

```haskell
listen ::  Node ->  Cloud ()
```
The `Node` data has information about the host and the port. `listen` open the port and wait for requests. It spawn asynchronously a thread for each request using `parallel`. 

Unlike in cloud Haskell and other distributed frameworks that use static closures, Transient distributed programs shouldn't have to be identical in all the nodes, neither the nodes have to share the same architecture. It is enough to share the same snippet of code that is called. 

Connecting
==========

The above snippets of code can not work if we do not connect the nodes in the first place. there are different ways to do it. 

For debugging purposes, we can simulate two or more nodes in the same program:

``` haskell
runNodes nodes= do
    onAll $ addNodes nodes
    foldl (<|>) empty (map listen nodes) <|> return()


main= do
     let numNodes = 2
         ports = [2000 .. 2000 + numNodes - 1]
         createLocalNode = createNode "localhost"
         nodes = map createLocalNode ports
     
     runCloudIO $ do
        runNodes nodes
        x <- runAt (nodes !! 0) calc
        y <- runAt (nodes !! 1) calc2
        ....
```

Note the strange combination: the alternative operator (<|>) is used, as we saw above, to compose parallel threads in Transient. 

If you know how  foldl works, you can deduce that, for two nodes:


``` haskell
foldl (<|>) empty (map listen nodes) <|> return() 
```

is the same than:

``` haskell
  listen (nodes !! 0) <|> listen (nodes !! 1) <|> return ()
```

That means that there are three threads: two are `listen`'ing and a third is the original thread, according with what we talked about parallel composition. That last one  executes the `runAt` sentences. These sentences will wake up the `listen`'ing threads, they will execute the calculations "remotely" , will return the results  and will execute the continuations. All run in the same program but the communications, serialization, deserialization and socket operations takes place as if they were distributed.

Seriously, the way to connect with real remote nodes is either manually, if you know the hostnames and the ports of the remote nodes, or with `connect`.

```haskell
connect ::  Node ->  Node -> Cloud ()
```

The first node is the local one, and the second is the remote. The local node information is necessary, since `connect` also start the `listen`'ing of the local node.

Simple, but is not as simple as it seems, since `connect` return the list of nodes connected to the remote node, that is, all the known nodes in the cloud, and the local node stores this response, with `addNodes` in the state of the computation. 

After `connect` is executed the list of node are received, to get the list of nodes, use `getNodes`. It will include at least the local node and the remote node that we connected.

```haskell
main= runCloudIO $ do
    connect  (createNode "myhost.organization.com" 8000)  
             (createNode "cloudMaster.organization.com" 8000)
    
    nodes <- onAll getNodes
    
    r <- runAt (nodes !! 0) (return "hello ") <> runAt (nodes !! 1) (return "world")
    lliftIO $ putStrLn r
```
This program will return "hello" from the local node and "world" from the remote one. Then will compose both using the monoid instance, that in the case of strings is the composition of the strings, and will print

     > hello world

`connect` is more useful for creating programs that execute in flexible clouds where the nodes are not know in advance. 

Clustered operations
--------------------

There is a generalization of the line that uses <> to compose two nodes.

If we ask for the nodes, execute the same operation in all of them and sum up the results then we have `mclustered`:

```haskell
mclustered :: (Monoid a, Loggable a)  => Cloud a -> Cloud a
mclustered proc=  do
     nodes <-  onAll getNodes
     foldr (<>) mempty $ map (\node -> runAt node proc) nodes  
```

it is like the composition that generates "hello world" but with an arbitrary number of nodes.

All the executions in the different nodes are performed in parallel.

An alternative to returning all the results together is to get them as soon as they arrive without waiting for the rest. using the alternative `<|>` operator:

```
clustered :: Loggable a  => Cloud a -> Cloud a
clustered proc= do
     nodes <-  onAll getNodes
     foldr (<|>) empty $ map (\node -> runAt node proc) nodes 
```
`clustered` use the `<|>` operator. In Transient, this return the result coming from each node in a different thread, that executes in parallel the rest of the computation.

Clustered primitives can be used for many kinds of distributed computing without knowing the real topology of the cloud.


Remote streaming
----------------

Looking at the above definition of  `runAt`, it can execute a remote Cloud program and return the result back. But a Cloud program includes Transient computations, that can produce many results in different threads right? 

If you  looked at the parallelism section you would know that `waiEvents` `choose` etc can produce many results. What if the remote process return many results? They are forwarded by `teleport` one by one to the other node and continue execution in the new node, in a different thread.

If you run this program in different nodes, This program forward what you enter in the remote console to the display of the local console:

```Haskell
callTo remoteNode ( local $ waitEvents getLine) >>= lliftIO . print
```

This is equivalent to:

``` haskell
wormhole remoteNode $ do
    teleport
    r <- local $ waitEvents getLine
    teleport
    lliftIO $ print r
```
`lliftIO` executes an IO computation in the local node.

```haskell
lliftIO = local . liftIO
```

What if I want the other way around, to forward from my *local* console to a remote console?

```haskell
wormhole remoteNode $ do
   r <- waitEvents getLine
   teleport
   lliftIO $ print r
```

Since this time `waitEvents...` is before `teleport`, it is executed locally, and the results are streamed to the remote node, where they are printed. A second `teleport` is not necessary since this time we do not need anything back.

Straming Contention
-------------------

This ability to stream back and forth can be used by the receiver to control the sender.

```haskell
do
         op <-  startOrCancel
         teleport          -- translates the computation to the server
         r <- local $ case op of
                   "start"  ->  killChilds >> waitEvents someSource
                   "cancel" ->  killChilds >> stop

         teleport          -- back to the browser again
         lliftIO $ print r


startOrCancel :: Cloud String
startOrCancel= local  $   (option "start"  "start")
                      <|> (option "cancel" "start")
                             
```

This program will start and stop a remote stream; When start is pressed,  `waitEvents someSource` is initiated. This will forward results to the calling node trough the second teleport, and they are printed.

When cancel is called, `killChilds` kill all the sibling threads initiated by the asynchronous primitive that spawned the cancel thread. This is wormhole (that uses `paralell` to spawn thread), that includes everything that "start" initialized, so the streaming stop.

Note that `killChilds` is also necessary in the start thread since each new start spawn a different `waitEvents` so the streaming would duplicate. 

This same mechanism can be used to reduce or augment the frequency of the streaming. Transient is push based, so it need a way to send feedback to the sender and this is the way to do it.

Mailboxes
---------
Threads in a node can communicate trough EVars, but there is a well know EVar initialized by `listen` that is used for communication among all the threads spawned by it.

```haskell
sendNodeEvent :: Typeable a => a -> TransIO ()

waitNodeEvents :: Typeable a => TransIO a

newMailBox :: MonadIO m => m String

putMailBox name dat= sendNodeEvent (name, dat)

getMailBox :: Typeable a => String -> TransIO a
```

The mailbox primitives can be used when there are different groups of data to be interchanged. The semantics are the one of EVars (since it use EVars in the background). This means that the `get*` primitives will be executed immediately when the `set*` primitives are executed and the type of data/ mailbox identifier match.

Connectionless primitives:
-------------------------



Remote installation of services
-------------------------------




Distributed Computing: Map-Reduce
---------------------------------

To make the best use of of cloud resources not only the program must be distributed, but also the data, so that the processing is done in each mode with each portion of data. To allow it it is necessary a kind of structure for distributed data that can be seen in the Cloud monad as a single entity. 

In transient the DDS (Distributed Data Sets) are data partitoned among the nodes, similar to the RDS (Resilient Data Sets) used in [spark](http://spark.apache.org/docs/latest/programming-guide.html#rdd-operations). Map-reduce primitives in transient are very similar in phylosophy to the ones of spark, the Java VM frameworks for distributed computing.

However, while spark is a framework, transient is a pure library where the primitives are first class in the language, and map-reduce is a particular operation in transient, but it is not hard-coded in a rigid framework.

In the other side, Map-reduce with Distributed Data Sets in in the infancy in transient. Although it implement boxed and unboxed vector operations. 

transformations of the data are done in memory. They can swapped to disk and can be cached, but the interface for this latter is not yet ready.

Like in the case of spark, reduce is the operation that executes everything, while map is declarative. Let's see an example:

```haskell
   runCloud $ do
        connect localnode remoteNode
        r <- reduce  (+) . mapKeyB (\w -> (w, 1 :: Int))  $ getText  words text
        lliftIO $ putStrLn r
```

This program will get a text, distribute it among all the nodes connected to `remotenode` and will return to the `localnode`  a list of words and the number of times that the word appear in the text, in a map.

For example, if text is `"hello world hello"`, the program will print:

> fromList [("hello",2),("world",1)]

`getText` convert a text into a DDS:

```haskell
getText  :: (Loggable a, Distributable vector a) => (String -> [a]) -> String -> DDS (vector a)
```
`Distributable vector a` is a class constraint that restrict `vector` to either [Data.Vector](https://hackage.haskell.org/package/vector/docs/Data-Vector.html) or [Data.Vector.Unboxed](https://hackage.haskell.org/package/vector-0.11.0.0/docs/Data-Vector-Unboxed.html).

The first parameter is the parser, that convert the text into a list of elements that we want to manage. In the case of the example, I used `words` that split the text in a list of words.

There are similar primitives to get content form URls, or files and convert them into Distributed Data Sets: `getUrl` and  `getFile` respectively. 

All these `get*` primitives assume that each node can access to the content, the file and the URL respectively. for files, all the nodes must have mounted the file in the same path (That is also the way spark works).

``` haskell
mapKeyB :: (Loggable a, Loggable b,  Loggable k,Ord k)
     => (a -> (k,b))
     -> DDS  (Data.Vector.Vector a)
     -> DDS (M.Map k(Data.Vector.Vector b))
```

mapKeyB works with unboxed vectors. Variable length data like text need unboxed vectors. A boxed vector manage pointers while unboxed vectors store the the data of each element directly.

A vector in Haskell is also called array in other languages. It is a blob of memory with several elements of the same type, unlike lists, that are linked by means of pointers, vectors occupy contiguous memory and can be potentially processed by a single core in the L2 cache with less page faults.

```haskell
mapKeyU :: (Loggable a, DVU.Unbox a, Loggable b, DVU.Unbox b,  Loggable k,Ord k)
     => (a -> (k,b))
     -> DDS  (Data.Vector.Unboxed.Vector a)
     -> DDS (M.Map k(Data.Vector.Unboxed.Vector b))
```

`mapKeyU` Is the boxed version, for `Unbox`-able data types, for example, numbers.  Both are pure, declarative operations that transform DDSs according with different keys and transform the values according with a indexed map operation. The result in each node is a set of vectors associated with different keys in structure called Map, with which is is possible to query for the key and obtain the corresponding vector very fast.

``` haskell
reduce ::  (Hashable k,Ord k, Distributable vector a, Loggable k,Loggable a)
             => (a -> a -> a) -> DDS (M.Map k (vector a)) ->Cloud (M.Map k a)
```

`reduce` is the primitive that execute the expression and produce a normal result in the calling node, within the `Cloud` monad.  It accept a result of `mapKeyX` . It uses the first parameter to, well, reduce each vector to a single value, by repeatedly applying the operation. In the case of the example, by summing all the values of the vector.

There are still many things to do. Optimizations, test with really  big data, more primitives, implement resilience, caching, [DataFrames](http://spark.apache.org/docs/latest/sql-programming-guide.html), and some standard data analysis and machine learning algorithms. 

But data analysis and machine learning in the style of spark is not the only application, since map-reduce can be used for implementing NoSQL queries in distributed systems more in the line fo Haddop. A DDS or a DataFrame can be the database of a distributed system in a web application, since transient also may run in a web brorser and can also a create a web Interface.

Additionally a web node can present the data analysis results of map-reduce requests. I want to create an standard web notebook for the execution of interactive map-reduce queries.

However, the execution of map-reduce wit a full [shuffle](http://spark.apache.org/docs/latest/programming-guide.html#shuffle-operations) stage is a complex choreography that test almost all the transient primitives and I´m quite satisfied with the results. Since map and reduce primitives are first class, that is, simple haskell primitives in a monadic computation, it is easy to port algorithms already made for single haskell nodes for other monads in other packages.

Transient in the Web Browser
----------------------------
transient nodes running in a Web browser are fully functional they can execute the same primitives, thanks to the completeness of the GHCJS compiler. 

How to set up the application to run in in a Web Browser? You have to compile it too with the GHCJS compiler with the option `-o ./static/out` . the static folder must be in the same folder where the program is executed.

By default `listen port`, when invoked with the HTTP protocol, tries to find the javascript sources in the folder "./static.out.jsexe"  . If they are, the browser load them and execute a new transient node, that may connect with the server using normal transent connection primitives like `connect` `wormhole` etc.



One way to initialize a server node that accept deliver browser nodes and allows transient server/client distributed primitives is  

```haskell
  simpleWebApp port app
```
`app` is the  Could expression with `wormholes`, `teleports` etc.

simpleWebApp relies on cloud primitives:

```haskel
simpleWebApp :: Integer -> Cloud x -> IO ()
simpleWebApp port app=  do
    serverNode  <- getWebServerNode port

    let  mynode    = if isBrowserInstance
                       then createWebNode
                       else serverNode

    runCloudIO $ do
          listen mynode
          setData serverNode
          app
    return ()
```
getWebServerNode use javascript tricks to obtain the server node. Then detect if it is running as server or as browser (since both the server and each node run the same code). Then, in the Cloud monad, listen is called, the server node is stored in the state and the application `app` is executed.

after simpleWebApp, how to invoke the server? getting the server node with `getSData` and using `runAt`for example:
but there are a primitive `atServer` for it:

```haskell
atServer :: Loggable a => Cloud a -> Cloud a
atServer proc= do
     server <- onAll getSData <|> error "server not set, previously, set serverNode"
     wormhole server $ atRemote proc

-- | if invoked from the server or browwser, run the computation in the other node  (need to be in a wormhole)
atRemote proc= do
     teleport
     r <- proc
     teleport
     return r
```

`atRemote` can be used either from the browser to call the server or the other way around. In `atServer`, it is used to invoque the server, but this is an example where the server invokes the browser, so it is possible to create applications controlled by the server:

```haskell
do
  server <- onAll getSData <|> error "server not set, previously, set serverNode"
  wormhole server
  teleport -- now we are on the server
  ....
  r <- atRemote  displayAndInputSomething   -- do something in the browser
  doOtherThings r   --- we follow in the server
  ....
``` 

The computation start in the browser, that act initially as master, but `teleport` can change this at any moment.

In the browser, `listen === return()`  so listen in the browser do nothing and continue the execution, that is why it is the master. The communication Browser/server is via WebSockets, that have no `listen`. But the server do can invoke the browser with `atRemote` *once* the connection has been initiated by the browser and control has been given with `teleport`.

Web Programming: HPlayground
----------------------------
Transient computations can create reactive widgets in the browser using HPlayground. the package is called [ghcjs-hplay](http://github.com/agocorona/ghcjs-hplay).

HPlayground ran previously using the Haste compiler and ran purely client based applications. [See this onlide IDE/Demo](http://tryplayg.herokuapp.com/) for some examples and to try hplayground. Now with transient it can execute full Haskell client and server applications using GHCJS in the client. It will be ported to Haste too, since Haste produces shorter code that is convenient for some applications. 

It is more, A widget can have browser and Server code, and being fully composable at the same time. A full stack "widget" than may be a complete application including distributed computing and map-reduce operations to manage NoSQL queries can be composable with any other, if both are made with transient. This is a game changer. I'm absolutely sure.

This is a simple example of a web application that input your name, send it to the server, where it is displayed and return a message:

```haskell
main= simpleWebApp 8080 app

app= do
   local . render $ rawHtml $  p "In this example you enter your name and the server will salute you"
               
   name <- local . render $ inputString (Just "enter your name") `fire` OnKeyUp
             <++ br                                        -- new line

   r <- atServer $ lliftIO $ print (name ++ " calling") >> return ("Hi " ++ name)

   local . render . rawHtml $ do
                      p " returned"
                      h2 r
```
First, a message explaining the program is displayed in a paragrah.

Then, there are a input box, that send the content to the server each time that you release one key, so each time that you change the input, the server print your name in the server console and return a new message to the browser that is printed with H2 formatting.

It is a Cloud computation in the Cloud monad as always, but this time something is rendered in the browser. `render` is the primitive that display HTML DOM elements. The computation deletes the result of previous outputs and display the new ones automatically.

As ever, the good news is that this snippet, that executes code in the browser and the server, can be combined with any other. To see this and other two examples together,  look at the [webapp example](https://github.com/agocorona/transient-universe/blob/master/examples/webapp.hs).

To be continued.