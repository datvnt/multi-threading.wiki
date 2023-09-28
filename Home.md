Welcome to the multi-threading wiki!
## Create Thread in Java
1. Extending the Thread Class
* Create a thread by creating a class that extends the Thread class and overrides the run() method. The run() method contains the code that will be executed by the thread.

2. Implementing the Runnable Interface
* Another way to create a thread is by implementing the Runnable interface. You create a class that implements Runnable and overrides the run() method.
> Using the Runnable interface is often preferred because it allows for more flexibility. For example, you can implement multiple interfaces in your class, but you can only extend one class in Java.
## Thread Pools
1. What is thread pools
* A thread pool reuses previously created threads to execute current tasks and offers a solution to the problem of thread cycle overhead and resource thrashing. Since the thread is already existing when the request arrives, the delay introduced by thread creation is eliminated, making the application more responsive.

> Java provides the Executor framework which is centered around the Executor interface, its sub-interface –ExecutorService and the class-ThreadPoolExecutor, which implements both of these interfaces. By using the executor, one only has to implement the Runnable objects and send them to the executor to execute.

> They allow you to take advantage of threading, but focus on the tasks that you want the thread to perform, instead of thread mechanics.

> To use thread pools, we first create a object of ExecutorService and pass a set of tasks to it. ThreadPoolExecutor class allows to set the core and maximum pool size.The runnables that are run by a particular thread are executed sequentially.

2. Why Use Thread Pools?
* One of the main advantages of using this approach is when you want to process 100 requests at a time, but do not want to create 100 Threads for the same, so as to reduce JVM overload. You can use this approach to create a ThreadPool of 10 Threads and you can submit 100 requests to this ThreadPool. 

* ThreadPool will create maximum of 10 threads to process 10 requests at a time.  After process completion of any single Thread, 
ThreadPool will internally allocate the 11th request to this Thread 
and will keep on doing the same to all the remaining requests.
3. Components in the Thread Pool
* ExecutorService
* Blocking Queue
* Worker Threads
* Task
4. How a Thread Pool Works
* ![](https://jenkov.com/images/java-concurrency/thread-pools-1.png)

5. Executor Thread Pool Methods
* newFixedThreadPool(int)
* newCachedThreadPool()
* newSingleThreadExecutor()
* newScheduledThreadPool(int corePoolSize)
* newSingleThreadScheduledExecutor()
> In case of a fixed thread pool, if all threads are being currently run by the executor then the pending tasks are placed in a queue and are executed when a thread becomes idle.
6. Steps to be followed
* Create a task to execute
* Create Executor Pool using Executors
* Pass tasks to Executor Pool
* Shutdown the Executor Pool
8. Risks in using Thread Pools
* [Deadlock](https://www.geeksforgeeks.org/deadlock-in-java-multithreading/) : While deadlock can occur in any multi-threaded program, thread pools introduce another case of deadlock, one in which all the executing threads are waiting for the results from the blocked threads waiting in the queue due to the unavailability of threads for execution.
* Thread Leakage :Thread Leakage occurs if a thread is removed from the pool to execute a task but not returned to it when the task completed. As an example, if the thread throws an exception and pool class does not catch this exception, then the thread will simply exit, reducing the size of the thread pool by one. If this repeats many times, then the pool would eventually become empty and no threads would be available to execute other requests.
* Resource Thrashing :If the thread pool size is very large then time is wasted in context switching between threads. Having more threads than the optimal number may cause starvation problem leading to resource thrashing as explained.

## Thread Priorities
1. [Priorities in threads](https://www.geeksforgeeks.org/java-thread-priority-multithreading/) is a concept where each thread is having a priority which in layman’s language one can say every object is having priority here which is represented by numbers ranging from 1 to 10.
* The default priority is set to 5 as excepted.
* Minimum priority is set to 1.
* Maximum priority is set to 10.
2. How to get and set priority of a thread.
* public final int getPriority()
* public final void setPriority(int newPriority)

## Callable and Future in Java
1. The need for Callable
* There are two ways of creating threads – one by extending the Thread class and other by creating a thread with a Runnable
* However, one feature lacking in  Runnable is that we cannot make a thread return result when it terminates, i.e. when run() completes. For supporting this feature, the Callable interface is present in Java.
2. Callable vs Runnable
* For implementing Runnable, the run() method needs to be implemented which does not return anything, while for a Callable, the call() method needs to be implemented which returns a result on completion.
* Note that a thread can’t be created with a Callable, it can only be created with a Runnable.
* Another difference is that the call() method can throw an exception whereas run() cannot.
3. Future
* When the call() method completes, answer must be stored in an object known to the main thread, so that the main thread can know about the result that the thread returned
* Observe that Callable and Future do two different things – Callable is similar to Runnable, in that it encapsulates a task that is meant to run on another thread, whereas a Future is used to store a result obtained from a different thread
* To create the thread, a Runnable is required. To obtain the result, a Future is required.
* The Java library has the concrete type FutureTask, which implements Runnable and Future, combining both functionality conveniently.


## Synchronized


