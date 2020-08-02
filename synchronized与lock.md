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

**synchronized 编译生成两个指令：monitorenter 和 monitorexit。**需要执行的逻辑代码就在这两个指令中间。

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

