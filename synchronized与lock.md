





# synchronized底层原理

由于多个线程访问的资源（对象，变量，文件等）是共享、可变的，所以需要采用同步机制来协同对对象可变状态的访问。保证资源访问时的**有序性、原子性、可见性**。

### Java线程模型（JMM）

**每个线程都有一个自己的工作内存，执行请求时会把主内存中的共享变量复制到线程自己的工作内存中，然后在自己的工作内存中执行操作，操作完后后再把变量复制到主内存中。**

如有30个线程同时访问，那就有30个工作内存，每个线程的工作内存都会从主内存（如主内存有stock = 5,）复制一份，等自己的工作内存工作完了（stock = 5-1 = 4），再把 stock = 4 复制到主内存。

这样，因为没机制可以保证有序性，可见性，原子性，就会出现并发安全问题。

- 原子性：确保线程能够互斥的访问同步代码
- 可见性：保证共享变量的修改能够对其他线程及时可见，**对一个变量unlock操作之前，必须要同步到主内存中；如果对一个变量进行lock操作，则将会清空工作内存中此变量的值，在执行引擎使用此变量前，需要重新从主内存中load操作或assign操作初始化变量值**；
- 有序性：有效解决重排序问题，即一个unlock操作先行发生（happen-before）于后面对同一个锁的lock操作

### 基本使用

**synchronized可以把任何一个非null对象作为锁，在HotSpot JVM实现中，锁有个专门的名词：对象监视器（Object Monitor）**

**synchronized的三种用法：**

- 同步实例方法： synchronized作用在实例方法时，监视器（monitor）便是对象的实例（this）
- 同步类方法： synchronized作用在静态方法时，监视器（monitor）便是对象的class实例，因为class数据存在于永久代，因此静态方法锁相当于该类的一个全局锁
- 同步代码快： synchronized作用在某一个对象实例时，监视器（monitor）便是括号括起来的对象实例

**PS:** synchronized内置锁是一种对象锁（锁的是对象而非引用变量），**作用粒度是对象，可从来实现对临界资源的同步互斥访问，是可重入的。其可重入的最大作用是避免死锁，**如：

```pro
子类同步方法调用了父类同步方法，如没有可重入的特性，则会发生死锁。
```

### 同步原理

每 new 一个对象，就会匹配生成一个Monitor。

**synchronized 编译生成两个指令：monitorenter 和 monitorexit。** 需要执行的逻辑代码就在这两个指令中间。

首先 Object 进入 Monitor 来获取锁，如果线程没有进入Monitor 就会被阻塞在 SynchronizedQueue 队列中。

```properties
Monitor.Enter --> Object进入监视器Monitor --enter成功--> 同步对象Object --> Monitor.Exit释放锁
    ^										 |
    |									--enter失败--
    Monitor.Exit后							|		
    |										 |
    |<-- 进入同步队列SynchronizedQueue <--
```

Java：

```java
public class SynchronizedDemo {
    public void method() {
        synchronized (this) {
            System.out.println("Method 1 start");
        }
    }
}
```

进行反编译：

```c++
public void method();
	Code:
		……
        3: monitorenter
        4: getstatic
        7: ldc
        9: invokevirtual
       12: aload_1
       13: monitoreixt
        ……           
         
```

**monitorenter：**

- 如果monitor的进入数为0，则该线程进入monitor，然后将进入数设置为1，该线程即为monitor的所有者；
- 如果线程已经占有该monitor，只是重新进入，则进入monitor的进入数加1；
- 如果其他线程已经占用了monitor，则该线程进入阻塞状态，直到monitor的进入数为0，再重新尝试获取monitor的所有权；

**monitorexit：**

执行monitorexit的线程必须是object所对应的monitor的所有者。指令执行时，monitor的进入数减1，如果减1后进入数为0，那线程退出monitor，不再是这个monitor的所有者。其他被这个monitor阻塞的线程可以尝试去获取这个 monitor 的所有权。

```properties
Synchronized的语义底层是通过一个monitor的对象来完成，其实wait/notify等方法也依赖于monitor对象，这就是为什么只有在同步的块或者方法中才能调用wait/notify等方法，否则会抛出java.lang.IllegalMonitorStateException的异常的原因。
```

**PS:**  监视器锁的实现是JVM通过调用操作系统的Mutex Lock（互斥锁）来完成的，被阻塞的线程会被挂起、等待重新调度，会导致CPU的**用户态和内核态**之间的来回切换，对性能有较大的影响，是个重量级锁。

### 优化升级

**JDK1.6 之后对synchronized的实现进行了各种优化，实现了锁的几种状态：**

**无锁 -- 偏向锁 -- 轻量级锁 -- 重量级锁**

```properties
默认是开启偏向锁的
开启偏向锁：-XX:+UseBiasedLocking -XX:BiasedLockingStartupDelay=0
关闭偏向锁：-XX:-UseBiasedLocking
```

#### Java 的对象布局

- 对象头
- 实例数据
- 对齐填充

**对象头：** 

synchronized用的锁就是存在对象头里的，HotSpot虚拟机的对象头主要包含两部分：

- Mark Word：用于存储对象自身的运行时数据，它是实现轻量级锁和偏向锁的关键；
- Class Pointer：是对象指向它的类元数据的指针，虚拟机通过这个指针来确定这个对象是哪个类的实例

![](E:\Git\gitRspostory\sunwj.wiki\对象布局.png)

# synchronized与lock的区别

### 区别对比

| 类别     | synchronized                                                 | lock                                                         |
| :------- | :----------------------------------------------------------- | ------------------------------------------------------------ |
| 存在层次 | Java 的一个关键字，是JVM层面的                               | 是api层面，一个接口                                          |
| 锁的释放 | 1. 已获取锁的线程执行完同步代码，释放锁；2. 线程执行发生异常，jvm让线程释放锁 | 必须在finally{} 中释放锁，否则会造成死锁                     |
| 锁的获取 | **假设A线程获取锁，B线程等待。如果A线程阻塞，B线程会一直等待** | 分情况而定，lock有多个锁获取的方式，线程可以不用等待也可以一直等待 |
| 锁的状态 | 无法判断                                                     | 可以判断 -- **tryLock()**                                    |
| 锁的类型 | 可重入，不可中断，非公平，悲观                               | 可重入，可中断，可公平，乐观                                 |
| 性能     | 少量同步性能较优                                             | 大量同步性能较优                                             |

**其他**

- 对于ReentrantLock可以通过构造函数指定是否为公平锁，默认是非公平锁。非公平锁的优点在于吞吐量比公平锁大
- ReentrantLock对象可以绑定多个条件（多个Condition对象），只需要多次调用newCondition()方法即可；synchronized对象的wait/notify可以实现一个隐含的条件，如果要关联多个条件时，就需要额外的添加锁。
- synchronized的优势在于它是jvm层实现的，这意味着不但可以通过一些监控工具监控synchronized的锁定，而且在代码执行出现异常时，jvm会自动释放锁定；Lock时通过代码实现的，要保证锁被释放就必须将unLock()方法放入finally{}中。

**应用场景：**

在资源竞争不是很激烈的情况下，synchronized的性能要优于ReentrantLock；

在资源竞争很激烈的情况下，synchronized的性能会下降几十倍，但是ReentrantLock的性能可以维持正常。

### Lock 详解

```java
public interface Lock {
   /**
    * Acquires the lock.
    * 如果获取锁立即返回，否则线程休眠直到获取锁
    */
   void lock();
 
   /**
    * Acquires the lock unless the current thread is
    * {@linkplain Thread#interrupt interrupted}.
    * 如果获取锁立即返回，否线程休眠直到获取锁或者当前线程被别的线程中断
    */
   void lockInterruptibly() throws InterruptedException;
 
   /**
    * Acquires the lock only if it is free at the time of invocation.
    * 如果获取锁立即返回true，否则返回false
    */
   boolean tryLock();
 
   /**
    * Acquires the lock if it is free within the given waiting time and the
    * current thread has not been {@linkplain Thread#interrupt interrupted}.
    * 如果获取锁立即返回true，否则等待time时间，期间如果获取锁立即返回true，否则返回false
    */
   boolean tryLock(long time, TimeUnit unit) throws InterruptedException;
 
   /**
    * Releases the lock.
    * 释放锁
    */
   void unlock();
 
}
```

**实现案例：**

```java
/**
 * lock()
 */
public class LockTest {
    private Lock lock = new ReentrantLock();

    private void method(Thread thread) {
        lock.lock();
        try {
            System.out.println(thread.getName() + " has gotten the lock!");
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            System.out.println(thread.getName() + " has unlocked the lock!");
            lock.unlock();
        }
    }

    public static void main(String[] args) {
        final LockTest test = new LockTest();

        Thread t1 = new Thread(new Runnable() {
            @Override
            public void run() {
                test.method(Thread.currentThread());
            }
        }, "t1");
        Thread t2 = new Thread(new Runnable() {
            @Override
            public void run() {
                test.method(Thread.currentThread());
            }
        }, "t2");
        t1.start();
        t2.start();
    }

}
// 运行结果
t1 has gotten the lock!
t1 has unlocked the lock!
t2 has gotten the lock!
t2 has unlocked the lock!
```

```java
/**
 * tryLock()
 */
public class LockTest {
    private Lock lock = new ReentrantLock();

    private void method(Thread thread) {
        /*lock.lock();
        try {
            System.out.println(thread.getName() + " has gotten the lock!");
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            System.out.println(thread.getName() + " has unlocked the lock!");
            lock.unlock();
        }*/
        if (lock.tryLock()) {
            lock.lock();
            try {
                System.out.println(thread.getName() + " has gotten the lock!");
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                System.out.println(thread.getName() + " has unlocked the lock!");
                lock.unlock();
            }
        } else {
            System.out.println("I'm "+thread.getName()+". Someone has gotten the lock!");
        }
    }

    public static void main(String[] args) {
        LockTest test = new LockTest();

        Thread t1 = new Thread(() -> test.method(Thread.currentThread()), "t1");
        Thread t2 = new Thread(new Runnable() {
            @Override
            public void run() {
                test.method(Thread.currentThread());
            }
        }, "t2");
        t1.start();
        t2.start();
    }
}
// 运行结果
t1 has gotten the lock!
t1 has unlocked the lock!
I'm t2. Someone has gotten the lock!
```

**ReentrantLock关于公平锁的定义：**

```java
/**
 * Sync object for non-fair locks
 */
static final class NonfairSync extends Sync {
    private static final long serialVersionUID = 7316153563782823691L;
    /**
     * Performs lock.  Try immediate barge, backing up to normal
     * acquire on failure.
     */
    final void lock() {
        if (compareAndSetState(0, 1))
            setExclusiveOwnerThread(Thread.currentThread());
        else
            acquire(1);
    }

    protected final boolean tryAcquire(int acquires) {
        return nonfairTryAcquire(acquires);
    }
}

/**
 * Sync object for fair locks
 */
static final class FairSync extends Sync {
    private static final long serialVersionUID = -3000897897090466540L;

    final void lock() {
        acquire(1);
    }

    /**
     * Fair version of tryAcquire.  Don't grant access unless
     * recursive call or no waiters or is first.
     */
    protected final boolean tryAcquire(int acquires) {
        final Thread current = Thread.currentThread();
        int c = getState();
        if (c == 0) {
            if (!hasQueuedPredecessors() &&
                compareAndSetState(0, acquires)) {
                setExclusiveOwnerThread(current);
                return true;
            }
        }
        else if (current == getExclusiveOwnerThread()) {
            int nextc = c + acquires;
            if (nextc < 0)
                throw new Error("Maximum lock count exceeded");
            setState(nextc);
            return true;
        }
        return false;
    }
}
```

