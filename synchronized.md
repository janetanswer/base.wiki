# 1. synchronized定义
+ 内置锁是JVM提供的最便捷的线程同步工具，在代码块或方法声明上添加synchronized关键字即可使用内置锁。使用内置锁能够简化并发模型；随着JVM的升级，几乎不需要修改代码，就可以直接享受JVM在内置锁上的优化成果。
+ java代码层级：  
synchronize(o);  
+ 字节码层级：  
monitorenter;  
monitorexit; 



# 2. synchronized相关锁
## 2.1. CAS(Compare-and-Swap)(自旋/自旋锁)
## 定义 
+ cas(v,a,b) 判断内存中的变量v是否值为a，如果是，就将值替换为b，返回true；如果不是，返回false，继续自旋。
+ java并发包中许多Atomic类的底层都使用了CAS。
```diff
AtomicInteger atomicInteger = new AtomicInteger(5);
atomicInteger.compareAndSet(5, 10);
```
+ CAS一般搭配循环使用，通过volatile的可见性，取出内存地址中的值，作为期望值。适用于冲突较少的简单对象的操作，要不然一直循环会导致CPU开销过大。
```diff
//va1为对象，var2为地址值，var4是要增加的值，var5为当前地址中最新的值
public final int getAndAddInt(Object var1, long var2, int var4) {
        int var5;
        do {
            var5 = this.getIntVolatile(var1, var2);
        } while(!this.compareAndSwapInt(var1, var2, var5, var5 + var4));

        return var5;
    }
```
+ CAS涉及一个重要底层方法。第一个参数和第二个参数，用于确定待操作对象在内存中的具体位置的，然后取出值和第三个参数进行比较，如果相等，则将内存中的值更新为第四个参数的值，同时返回true，表明原子更新操作完毕。反之则不更新内存中的值，同时返回false，表明原子操作失败。
```
unsafe.compareAndSwapInt(this, stateOffset, expect, update);
```


+ CAS整个过程是原子的，但只能保证一个变量的原子性操作。最终汇编实现：**lock cmpxchg**
  + lock执行的时候，会在CPU北桥发一个锁信号，保证只有一个线程能对一个内存地址进行修改。
  + cmpxchg执行的时候，将内存中的内容拿到寄存器，修改后再放入内存

+ ABA问题：如果内存地址V初次读取的值是A，在CAS等待期间它的值曾经被改成了B，后来又被改回为A，那CAS操作就会误认为它从来没有被改变过。使用带版本号的原子引用AtomicStampedRefence<V>可以解决

# 3. synchronized锁升级过程  
JDK11：初始化就是偏向锁  
JDK8：初始化是无锁：无锁->偏向锁->轻量级锁（自旋锁->重量级锁
 
## 3.1. JVM层级锁升级代码过程
monitorenter调用后：
```
 if (UseBiasedLocking) {
    // Retry fast entry if bias is revoked to avoid unnecessary inflation
    ObjectSynchronizer::fast_enter(h_obj, elem->lock(), true, CHECK);
  } else {
    ObjectSynchronizer::slow_enter(h_obj, elem->lock(), CHECK);
  }
```
fast_enter:优先进入偏向锁  
slow_enter:否则进入轻量级锁(自适应自旋锁)
```
ObjectSynchronizer::inflate(THREAD, obj())->enter(THREAD);
```
inflate：如果轻量级锁失败，膨胀为重量级锁

## 3.2 内存加锁过程(markword)
markword第一个字节的最低三位用于表示锁状态，一位是偏向锁，两位是普通锁位，具体可参见:brightstar-java-thread::MemoryLayout.java



# 4. JVM相关配置
+ 偏向锁默认4s开启。JVM虚拟机在启动的时候，有一些syn代码是需要竞争的，偏向锁是适用于竞争较少的场景。
可以通过以下配置控制时延,只要开启这个参数配置，对象新建的时候就开启偏向锁
```
-XX:BiasedLockingStartupDelay=0
```



