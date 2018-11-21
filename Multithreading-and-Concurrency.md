## Multithreading
* Multithreading is a way to run multiple threads in parallel.

**Thread Life Cycle**

NEW, RUNNABLE, RUNNING, BLOCKED, TERMINATED

**Thread Priority**
1-10

### Thread Methods
* **join()** - Makes the main thread to wait until the executing thread(t1) completes it's job(if t1.join() is called).
* **isAlive()** - Checks if the thread is alive or dead.


## Concurrency
Executor is used to execute any task asynchronously i.e. in background.

**Ways to create Executor**
* Executors.NewSingleThreadExecutor()
* Executors.NewFixedThreadPool()
* Executors.NewScheduledThreadPool()
* Executors.NewcachedThreadExecutor()

**execute() vs submit() in Executor**
execute() accepts Runnable while submit can accepts Callable or Runnable to execute thread. Callable can be used to return the current status. Also, this can be used to cancel the execution.