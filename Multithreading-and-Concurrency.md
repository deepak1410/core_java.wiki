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

## Tricky Questions on Thread
* **Will the program be terminated if main thread execution finished but child thread(s) is/are still executing?**
   - Yes, if the child thread is a daemon thread. No, if the child thread is not daemon thread. 
   - To make a child daemon thread, use setDaemon(true)

* **Is it mandatory to define start() and run() methods in the user defined thread class?**
  - If the thread class is extending Thread class then not mandatory but it is good to implement run() method.
  - If the thread class is implementing Runnable interface then it is mandatory to implement run() method.