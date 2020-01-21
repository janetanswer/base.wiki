# 1. 介绍
+ java.util.concurrent这个包中很多并发工具类：ReentrantLock、CountDownLatch, CyclicBarrier, Semaphore等的实现都依赖AbstractQueuedSynchronizer。


# 2. 代码分析
## 2.1 内部类Node

## 2.2 实现原理
+ AQS的成员变量只有三个，分别是同步队列头结点引用，同步队列尾结点引用以及同步状态。
```
    /**
     * Head of the wait queue, lazily initialized.  Except for
     * initialization, it is modified only via method setHead.  Note:
     * If head exists, its waitStatus is guaranteed not to be
     * CANCELLED.
     */
    private transient volatile Node head;

    /**
     * Tail of the wait queue, lazily initialized.  Modified only via
     * method enq to add new wait node.
     */
    private transient volatile Node tail;

    /**
     * The synchronization state.
     */
    private volatile int state;
```
+ 同步状态其实就是一个int型的变量(state)，state具体的值就相当于密码控制着密码锁的开合。当然这个锁的密码是多少就由各个子类来规定了，例如在ReentrantLock中，state等于0表示锁是开的，state大于0表示锁是锁着的，而在Semaphore中，state大于0表示锁是开的，state等于0表示锁是锁着的。
