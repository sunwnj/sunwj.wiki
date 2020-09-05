## JAVA JUC简介

**JUC : java.util.concurrent包**

在此包中增加了在并发编程很常用的实用工具类。

#### 1. volatile 关键字 内存可见性

```java
package com.sunwj.juctest;

/**
 * volatile 内存可见
 *      数据的运算是在缓存中运行的，所以在没有volatile时：
 *         线程1 把flag = false 拿到线程1的缓存中，然后flag = true,再把flag = true 放入主内存中；
 *         主线程读取数据时由于while(true)是底层运行，非常的快，所以在线程1还没有把flag = true放入主内  存中就已经把flag = false读取到主线程的缓存中了，所以while(true)永远进不去
 *
 * 内存可见性问题：当多个线程操作共享数据时，彼此不可见
 * volatile可以实时共享数据，保证多线程彼此可以看到数据的改动(线程每次用数据都会去主内存中读取)
 */
public class VolatileTest {
    public static void main(String[] args) {
        // 线程1
        ThreadDemo td = new ThreadDemo();
        new Thread(td).start();
        // 主线程
        while (true){
            if (td.isFlag()){
                System.out.println("---------------------");
                break;
            }
        }
    }
}

class ThreadDemo implements Runnable{
    private volatile boolean flag = false;

    @Override
    public void run() {
        try{
            Thread.sleep(200);
        }catch (InterruptedException e){

        }
        flag = true;

        System.out.println("flag = "+isFlag());
    }

    public boolean isFlag(){
        return flag;
    }
}
```

#### 2. 模拟CAS算法

```java
package com.sunwj.temptest;

/**
 * 模拟CAS算法 - COMPARE - AND - SWAP
 *      1. 内存值 V
 *      2. 预估值 A
 *      3. 更新值 B
 *      V = A ? V == B : RETURN(什么也不做)
 */
public class CompareAndSwapTest {
    public static void main(String[] args) {
        CompareAndSwap cas = new CompareAndSwap();
        for (int i=0;i<10;i++){
            new Thread(new Runnable() {
                @Override
                public void run() {
                    int expectedValue = cas.getValue();
                    boolean b = cas.compareAndSet(expectedValue, (int) (Math.random() * 101));
                    System.out.println(b);
                }
            }).start();
        }

    }


}

class CompareAndSwap{
    private int value;

    public synchronized int getValue() {
        return value;
    }
    public synchronized int compareAndSwap(int expectedVlaue,int newValue){
        int oldValue = this.value;
        if (oldValue == expectedVlaue){
            this.value = newValue;
        }
        return oldValue;
    }
    public synchronized boolean compareAndSet(int expetedValue,int newValue){
        return expetedValue == compareAndSwap(expetedValue,newValue);
    }
}

// 如 i++ 可以通过AtomicInteger类中getAndIncrement()来替代
/** 原子变量：jdk1.5 后 java.util.concurrent.atomic 包提供了常用的原子变量
 *      1. volatile 保证内存可见性
 *      2. CAS（Compare-And-Swap）算法保证数据的原子性
 */
class AtomicDemo implements Runnable{

//    private int serialNo = 0;
    private AtomicInteger serialNo = new AtomicInteger();

    @Override
    public void run() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println(Thread.currentThread().getName()+":"+getSerialNo());
    }
    public int getSerialNo(){
//        return serialNo++;
        return serialNo.getAndIncrement();
    }
}
```

#### 3.CopyOnWriteArrayList

```java
package com.sunwj.juctest;

import java.util.Iterator;
import java.util.concurrent.CopyOnWriteArrayList;

/**
 * CopyOnWriteArrayList
 *      添加操作多时，性能较差，因为需要复制，
 *      并发迭代操作多时，比较适合使用
 */
public class CopyOnWriteArrayListTest {
    public static void main(String[] args) {
        HelloThread ht = new HelloThread();
        for (int i=0;i<10;i++){
            new Thread(ht).start();
        }

    }
}

class HelloThread implements Runnable{
    // 不适用于在迭代的时候进行写操作
//    private static List<String> list = Collections.synchronizedList(new ArrayList<>());

    private  static CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();

    static {
        list.add("AA");
        list.add("BB");
        list.add("CC");
    }
    @Override
    public void run() {
        Iterator<String> it = list.iterator();
        while (it.hasNext()){
            // 边迭代
            System.out.println(it.next());
            // 边添加
            list.add("DD");
        }

    }
}

```

#### 4.CountDownLatch

CountDownLatch 一个同步辅助类，在完成一组正在其他线程中执行的操作 之前，它允许一个或多个线程一直等待。

闭锁可以延迟线程的进度直到其到达终止状态，闭锁可以用来确保某些活 动直到其他活动都完成才继续执行： 

- 确保某个计算在其需要的所有资源都被初始化之后才继续执行;

-  确保某个服务在其依赖的所有其他服务都已经启动之后才启动; 

- 等待直到某个操作所有参与者都准备就绪再继续执行

```java
package com.sunwj.juctest;

import java.util.concurrent.CountDownLatch;

/**
 * CountDownLatch： 闭锁，在完成某些运算时，只有其他所有线程的运算全部完成，当前运算才继续执行
 */
public class CountDownLatchTest {
    public static void main(String[] args) {
        final CountDownLatch latch = new CountDownLatch(10);
        LatchDemo ld = new LatchDemo(latch);
        long startTime = System.currentTimeMillis();
        for (int i=0;i<10;i++){
            new Thread(ld).start();
        }
        try {
            latch.await();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        long endTime = System.currentTimeMillis();
        System.out.println("耗时为："+(endTime-startTime));
    }
}
class LatchDemo implements Runnable{
    private CountDownLatch latch;
    public LatchDemo(CountDownLatch latch){
        this.latch = latch;
    }

    @Override
    public void run() {
        synchronized (this){
            try{
                for (int i=0;i<50000;i++){
                    if (i % 2 == 0){
                        System.out.println(i);
                    }
                }
            }finally {
                latch.countDown();
            }
        }



    }
}
```





