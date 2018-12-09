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

* **Why do we call start() method to execute run() method? Why can't we directly call run() method?**
  - If we directly execute run() method then It will execute like normal method call in a single threaded environment. It will not spawn new thread.
  - Why start() method is called before run() method is because start() method does many things before executing the run() method like whether this thread exists, whether this thread is ready to run, it registers on the register, add to threadPool and so on. All this thread is done by JVM so that we don't have to do these steps.

* **What is the thread priority range and what is the default priority of any thread?**
  - Thread priority ranges from 1-10 where 1 being the lowest priority and 10 being the highest priority.
  - For main thread the default priority is 5. For child threads the default priority is inherited from it's parent thread when it was created.
  - Trying to set a thread priority beyond the range throws IllegalArgumentException
