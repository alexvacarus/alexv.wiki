Threads can be created by using two mechanisms :
1. Extending the Thread class
2. Implementing the Runnable Interface

**Thread creation by extending the Thread class**
* We create a class that extends the java.lang.Thread class. 
* This class overrides the run() method available in the Thread class. 
* A thread begins its life inside run() method. 
* We create an object of our new class and call start() method to start the execution of a thread. 
* Start() invokes the run() method on the Thread object.
``` java
// Java code for thread creation by extending 
// the Thread class 
class MultithreadingDemo extends Thread 
{ 
    public void run() 
    { 
        try
        { 
            // Displaying the thread that is running 
            System.out.println ("Thread " + 
                  Thread.currentThread().getId() + 
                  " is running"); 
  
        } 
        catch (Exception e) 
        { 
            // Throwing an exception 
            System.out.println ("Exception is caught"); 
        } 
    } 
} 
  
// Main Class 
public class Multithread 
{ 
    public static void main(String[] args) 
    { 
        int n = 8; // Number of threads 
        for (int i=0; i<8; i++) 
        { 
            MultithreadingDemo object = new MultithreadingDemo(); 
            object.start(); 
        } 
    } 
}
```

**Thread creation by implementing the Runnable Interface**
* We create a new class which implements java.lang.Runnable interface and override run() method. 
* Then we instantiate a Thread object and call start() method on this object.
``` Java
// Java code for thread creation by implementing 
// the Runnable Interface 
class MultithreadingDemo implements Runnable 
{ 
    public void run() 
    { 
        try
        { 
            // Displaying the thread that is running 
            System.out.println ("Thread " + 
                                Thread.currentThread().getId() + 
                                " is running"); 
  
        } 
        catch (Exception e) 
        { 
            // Throwing an exception 
            System.out.println ("Exception is caught"); 
        } 
    } 
} 
  
// Main Class 
class Multithread 
{ 
    public static void main(String[] args) 
    { 
        int n = 8; // Number of threads 
        for (int i=0; i<8; i++) 
        { 
            Thread object = new Thread(new MultithreadingDemo()); 
            object.start(); 
        } 
    } 
} 
```

## Thread Class vs Runnable Interface

1. If we extend the Thread class, our class cannot extend any other class because Java doesn’t support multiple inheritance. But, if we implement the Runnable interface, our class can still extend other base classes.

2. We can achieve basic functionality of a thread by extending Thread class because it provides some inbuilt methods like yield(), interrupt() etc. that are not available in Runnable interface.


## Lambda
Runnable runnable = () -> {....};

## THREAD POOL
A logical pool with a fixed number of threads. When a thread finishes, a new thread will be created in its place, however at any point in time, the application will have a fixed number of threads.
- reduces per task invocation overhead
manages resources efficiently - used with connectionPooling where every thread maintains a conenction to the Database. You do not end up creating too many DB Connections.
- degrade applications gracefully - even if requests come in at a higher pace, the pool makes sure that the system can handle it.

## Java Executor Framework
Allows to create many types of ThreadPools.

Runnable - run(): no parameters, no return values.
Callable - call(): returns a generic value <V>. Return value is captured in a Future Object.

Executor -> ExecutorService -> ScheduledExecutorService

## EXECUTOR
Object that executes submitted tasks with a single method execute().
``` Java
new Thread(new Runnable()).start;
Executor executor = Executors.newSingleThreadExecutor();
executor.execute(new Runnable));


public class UserProcessor implements Callable<Integer> {
    @Override
    public Integer call() throws Exception {...}
    Executor executor = Executors.newSingleThreadExecutor();
    Future<integer> future = service.submit(new UserProcessor()); // untill all Futures are get it will not resume main thread.
    service.shutdown();  //no new tasks are accepted; all previously submittet tasks are executed.
    service.shutdownNow(); // shuts down immediately
    service.awaitTermination(); //blocks until all tasks are completed after the shutdown request/time elapses/ the current thread is interrupted.
}
```

**INVOKE ANY** - submits tasks and returns the output of one successful execution
**INVOKE ALL** - submits all tasks and returns their output.

## SCHEDULED EXECUTOR SERVICE 
``` Java
service.schedule(new Runnable(), 5, TimeUnit.SECONDS)
service.scheduleWithFixedDelay(runnable, initialDelay, delay, timeunit) //delay = interval between the termination of the last task and the commencement of the next. Takes into consideration the time it takes the runnable to execute.
service.scheduleAtFixedRate(runnable, initialDelay, period, timeunit)
```

## THREAD FACTORY
Has default value if not specified
- manufacture threads
- insert them into the pool
- the threads are going to be reused

``` Java
public class CustomThreadFactory implements ThreadFactory {
   @Override
   public Thread new Thread(Runnable r) {
      Thread thread = new Thread(r);
      thread.setName("Custom Thread...");
      return thread;
   }
}
}
```
