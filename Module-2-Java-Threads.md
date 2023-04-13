# Threads in Java
A thread is an independent path of execution within a program. It allows a program to perform multiple tasks simultaneously, by dividing the program into multiple threads of execution. This is known as multithreading.

To create a thread in Java, you can either extend the Thread class or implement the Runnable interface. Here's an example using the Runnable interface:

```java
public class MyThread implements Runnable {
   public void run() {
      // code to be executed in this thread
   }
}
```

To start the thread, you can create an instance of the MyThread class and pass it to a new Thread object, then call the start() method on the thread object:

```java
MyThread myThread = new MyThread();
Thread thread = new Thread(myThread);
thread.start();
```

The start() method creates a new thread of execution and calls the run() method of the MyThread class.

We can also create an anonymous inner class that implements the Runnable interface, like this:
```java
Thread thread = new Thread(new Runnable() {
   public void run() {
      // code to be executed in this thread
   }
});
thread.start();
```

Once the thread is started, it will run concurrently with the main thread of execution, allowing your program to perform multiple tasks simultaneously.

## Thread States

Threads can be in several different states depending on what they are doing at a given moment. Here are the different thread states in Java:

* **NEW:** When a thread is created but not yet started, it is in the NEW state.
* **RUNNABLE:** When a thread is started, it enters the RUNNABLE state. In this state, the thread is eligible to be scheduled by the operating system's thread scheduler to run on a CPU.
* **BLOCKED:** If a thread is waiting for a monitor lock to be released, it enters the BLOCKED state. This can occur when the thread is waiting to enter a synchronized block or method, and another thread holds the lock.
* **WAITING:** When a thread is waiting for another thread to perform a particular action before it can continue, it enters the WAITING state. For example, a thread might wait for a certain amount of time to pass, or for another thread to signal that it has finished a particular task.
* **TIMED_WAITING:** This state is similar to WAITING, but the thread is waiting for a specific amount of time to pass. For example, a thread might sleep for a certain amount of time or wait for I/O to complete.
* **TERMINATED:** When a thread finishes executing its run() method or is terminated abruptly, it enters the TERMINATED state.

Understanding the different states of threads is important for debugging and analyzing the behavior of concurrent programs in Java.

## Sleep,notify,yield,notifyAll,join methods

* **sleep():** This method is used to pause the execution of the current thread for a specified period of time. The syntax is as follows:

```java
 public static void sleep(long millis) throws InterruptedException
```
 Here, millis is the number of milliseconds that the thread should sleep for. This method may throw an InterruptedException if the thread is interrupted while sleeping.

* **notify():** This method is used to wake up a single thread that is waiting on the object on which this method is called. The syntax is as follows:
```java
 public final void notify()
```
This method wakes up one of the threads that are waiting on the object. If no threads are waiting, nothing happens.

* **yield():** This method is used to give up the CPU to other threads. The syntax is as follows:
```java
 public static void yield() 
```
This method causes the currently executing thread to pause temporarily and allow other threads to execute.

* **notifyAll():** This method is used to wake up all threads that are waiting on the object on which this method is called. The syntax is as follows:
```java
 public final void notifyAll() 
```
This method wakes up all threads that are waiting on the object. If no threads are waiting, nothing happens.

* **join():** This method is used to wait for a thread to finish its execution. The syntax is as follows:
```java
 public final void join() throws InterruptedException
```
This method waits for the thread on which it is called to terminate. If the thread is already terminated, this method returns immediately. If the thread is interrupted while waiting, an InterruptedException is thrown.


## Synchronization

Synchronization is a way to control access to shared resources (such as variables or objects) by multiple threads. It ensures that only one thread can access a shared resource at a time, which prevents concurrent access and modification of the resource, and avoids data inconsistency or race conditions.

Synchronization can be achieved in Java using two mechanisms:

**synchronized keyword:** This keyword is used to mark a method or a block of code as synchronized. When a thread enters a synchronized block, it acquires the lock on the object that the block is synchronized on, and no other thread can access that block until the first thread releases the lock.

**Example of synchronized method:**

```java
public synchronized void incrementCount() {
   count++;
}
```

**ReentrantLock class:** This class provides a more flexible way of synchronization than synchronized keyword. It allows a thread to acquire and release the lock multiple times, and supports fairness, timeout, and interruptible lock acquisition.

**Example of using ReentrantLock:**

```java
ReentrantLock lock = new ReentrantLock();
...
lock.lock();
try {
   // synchronized code block
} finally {
   lock.unlock();
}
```
It's important to note that excessive use of synchronization can lead to performance issues, as it can cause threads to block and wait for access to shared resources. Therefore, synchronization should be used only when necessary, and the critical sections of code should be kept as small as possible.

## Locks

A lock is a mechanism used to manage concurrent access to shared resources by multiple threads. A lock provides mutual exclusion, which means that only one thread at a time can hold the lock and access the shared resource. Locks are used to prevent race conditions and ensure thread-safety in multi-threaded applications.

Java provides two main types of locks:

**ReentrantLock:** This is a class that implements the Lock interface and provides a more flexible way of synchronization than the synchronized keyword. ReentrantLock allows a thread to acquire and release the lock multiple times, and supports fairness, timeout, and interruptible lock acquisition.

Example usage of ReentrantLock:

```java
ReentrantLock lock = new ReentrantLock();
...
lock.lock();
try {
   // critical section
} finally {
   lock.unlock();
}
```
**ReadWriteLock:** This is a class that provides separate locks for reading and writing operations. Multiple threads can hold the read lock at the same time, but only one thread can hold the write lock, and no other thread can hold the read lock while the write lock is held.
Example usage of ReadWriteLock:

```java
ReadWriteLock lock = new ReentrantReadWriteLock();
...
lock.readLock().lock();
try {
   // read operation
} finally {
   lock.readLock().unlock();
}

lock.writeLock().lock();
try {
   // write operation
} finally {
   lock.writeLock().unlock();
}
```

## Threads interaction

Thread interaction in Java refers to the way in which multiple threads in a program coordinate with each other to achieve a particular task. In Java, thread interaction can be achieved using various mechanisms, such as synchronization, wait-notify, and locks.



