# 1.线程类型
&nbsp;&nbsp;&nbsp;&nbsp;在Java中有两类线程：用户线程(User Thread)、守护线程(Daemon Thread)。守护线程是在程序运行的时候再后台提供一种通用服务的线程，比如垃圾回收线程。当所有的非守护线程结束时，程序也就终止了，同时会杀死进程中所有的守护线程。    

&nbsp;&nbsp;&nbsp;&nbsp;将线程转换为守护线程可以通过调用Thread对象的setDaemon(true)方法来实现。在使用守护线程时需要注意一下几点：
+ thread.setDaemon(true)必须在thread.start()之前设置，否则会跑出一个IllegalThreadStateException异常。你不能把正在运行的常规线程设置为守护线程。 
+ 在Daemon线程中产生的新线程也是Daemon的。
+  守护线程应该永远不去访问固有资源，如文件、数据库，因为它会在任何时候甚至在一个操作的中间发生中断。




# 2.线程的生命周期  




# 3.一个线程占用多少内存？
https://dzone.com/articles/how-much-memory-does-a-java-thread-take


# 3.多线程安全问题


 Java线程状态

&nbsp;&nbsp;&nbsp;&nbsp;每个Java应用程序都会使用线程。当JVM启动时，它将为JVM的内部任务（垃圾收集、终结操作等）创建后台线程，并创建一个主线程来运行main。

+ 新建（NEW）状态：线程对象被创建后，就进入了新建状态。
> Thread thread = new Thread()。

+ 可运行（RUNNABLE）状态：线程对象创建后，其它线程（比如 main 线程）调用了该对象的 start() 方法，才表示线程开始执行。当线程执行时，处于 RUNNBALE 状态，表示线程所需的一切资源都已经准备好了。该状态的线程位于可运行线程池中，等待被线程调度选中，获取 cpu 的使用权。
> thread.start()

+ 阻塞（BLOCKED）状态：如果线程在执行过程终于到了 synchronized 同步块，就会进入 BLOCKED 阻塞状态，这时线程就会暂停执行，直到获得请求的锁。

+ 等待（WAITING）状态：当线程等待另一个线程通知调度器一个条件时，它自己进入等待状态。在调用Object.wait方法或Thread.join方法，或者是等待java.util.concurrent库中的Lock或Condition时，就会出现这种情况；

+ 计时等待（TIMED_WAITING）状态：Object.wait、Thread.join、Lock.tryLock和Condition.await 等方法有超时参数，还有 **Thread.sleep** 方法、LockSupport.parkNanos 方法和 LockSupport.parkUntil 方法，这些方法会导致线程进入计时等待状态，如果超时或者出现通知，都会切换会可运行状态；

+ 终止（TERMINATED）状态：当线程执行完毕，则进入该状态，表示结束。

![avatar](https://img-blog.csdn.net/20130513144515474)  
![avatar](https://upload-images.jianshu.io/upload_images/7896890-7b69db5925631d29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    

线程共包括以下5种状态。
1. 新建状态(New)         : 线程对象被创建后，就进入了新建状态。例如，Thread thread = new Thread()。
2. 就绪状态(Runnable): 也被称为“可执行状态”。线程对象被创建后，其它线程调用了该对象的start()方法，从而来启动该线程。例如，thread.start()。处于就绪状态的线程，随时可能被CPU调度执行。
3. 运行状态(Running) : 线程获取CPU权限进行执行。需要注意的是，线程只能从就绪状态进入到运行状态。
4. 阻塞状态(Blocked)  : 阻塞状态是线程因为某种原因放弃CPU使用权，暂时停止运行。直到线程进入就绪状态，才有机会转到运行状态。阻塞的情况分三种：
    (01) 等待阻塞 -- 通过调用线程的wait()方法，让线程等待某工作的完成。
    (02) 同步阻塞 -- 线程在获取synchronized同步锁失败(因为锁被其它线程所占用)，它会进入同步阻塞状态。
    (03) 其他阻塞 -- 通过调用线程的sleep()或join()或发出了I/O请求时，线程会进入到阻塞状态。当sleep()状态超时、join()等待线程终止或者超时、或者I/O处理完毕时，线程重新转入就绪状态。
5. 死亡状态(Dead)    : 线程执行完了或者因异常退出了run()方法，该线程结束生命周期。