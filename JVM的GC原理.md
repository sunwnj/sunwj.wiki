## 什么是GC

GC是垃圾收集的意思，Java提供的GC功能可以自动监测对象是否超过作用域从而达到自动回收内存的目的，Java语言没有提供释放已分配内存的显示操作方法。Java程序员不用担心内存管理，因为垃圾收集器会自动进行管理。要请求垃圾收集，可以调用下面的方法之一:System.gc() 或Runtime.getRuntime().gc()。

## 哪些内存需要回收

不可能在被任何途径使用的对象，如何找到这些对象：

**引用计数法**

​	这种算法不能解决对象之间的相互引用情况

**可达性分析法**

​	这个算法的基本思想是通过一系列称为"GC Roots"的对象作为起始点，从这些节点向下搜索，搜索所走过的路径称为引用链，当一个GC Roots没有任何引用链（即GC Roots的对象不可达时）则证明此对象是不可用的。

​	**如何选取GC Roots对象**

  		1. 虚拟机栈（栈帧中的局部变量区，也叫做局部变量表）中引用的对象
		2. 方法区中的类静态属性引用的对象
		3. 方法区中常量引用的对象
		4. 本地方法栈中JNI(Native方法)引用的对象

## 四种引用以及基于可达性分析的内存回收原理

#### 对象引用分类：

1. **强引用：**不进行垃圾回收，如Object obj = new Object();
2. **软引用：**有用非必需对象，在内存溢出前进行回收，SoftReference;
3. **弱引用：**非必须对象，只能生存到下次垃圾收集时，WeakReference;
4. **虚引用：**无用对象，垃圾收集时会受到系统通知，PlantomReference.

#### 若要宣判一个对象死亡，至少需要经过两次标记阶段：

1. 如果对象在进行可达性分析后发现没有与GC Roots相连的引用链，则该对象被第一次标记并进行一次筛选。筛选条件为是否有必要执行该对象的finalize方法：

   1. 若对象没有覆盖finalize方法或者改finalize方法已经被虚拟机执行过了，则被视作不必要执行该对象的finalize方法，即该对象将会被回收；
   2. 若对象覆盖了finalize方法且finalize方法没有被虚拟机执行过，则该对象会被放入F-Queue的队列中，之后会由虚拟机自动建立一个优先级低的线程去执行。

2. 对F-Queue中对象进行二次标记，如果对象在finalize方法中拯救了自己，即关联上了GC Roots引用链**（如把this关键字赋值给其他）。**那么在第二次标记的时候，该对象将从即将回收的集合中移除，如果对象还是没有拯救自己，那就会被回收。

   ```java
   /**
    *由结果可知，该对象拯救了自己一次，第二次没有拯救成功，因为对象的finalize方法最多被虚拟机调用一次。 
    *此外，从结果我们可以得知，一个堆对象的this（放在局部变量表中的第一项）引用会永远存在，在方法体内可
    *以将this引用赋值给其他变量，这样堆中对象就可以被其他变量所引用，即不会被回收。
    *
    *运行结果：
    * finalize method executed!
    * yes, i am still alive :)
    * no, i am dead : (
    *
    */
   public class GC { 
       
        public static GC SAVE_HOOK; 
       
        public static void main(String[] args) throws InterruptedException {
            // 新建对象，因为SAVE_HOOK指向这个对象，对象此时的状态是(reachable,unfinalized)
            SAVE_HOOK = new GC(); 
            //将SAVE_HOOK设置成null，此时刚才创建的对象就不可达了，因为没有句柄再指向它了，对象此时状态是(unreachable，unfinalized)
            SAVE_HOOK = null; 
            //强制系统执行垃圾回收，系统发现刚才创建的对象处于unreachable状态，并检测到这个对象的类覆盖了finalize方法，因此把这个对象放入F-Queue队列，由低优先级线程执行它的finalize方法，此时对象的状态变成(unreachable, finalizable)或者是(finalizer-reachable,finalizable)
            System.gc(); 
            // sleep，目的是给低优先级线程从F-Queue队列取出对象并执行其finalize方法提供机会。在执行完对象的finalize方法中的super.finalize()时，对象的状态变成(unreachable,finalized)状态，但接下来在finalize方法中又执行了SAVE_HOOK = this;这句话，又有句柄指向这个对象了，对象又可达了。因此对象的状态又变成了(reachable, finalized)状态。
            Thread.sleep(500);
            // 这里楼主说对象处于(reachable,finalized)状态应该是合理的。对象的finalized方法被执行了，因此是finalized状态。又因为在finalize方法是执行了SAVE_HOOK=this这句话，本来是unreachable的对象，又变成reachable了。
            if (null != SAVE_HOOK) { //此时对象应该处于(reachable, finalized)状态 
                // 这句话会输出，注意对象由unreachable，经过finalize复活了。
                System.out.println("Yes , I am still alive"); 
            } else { 
                System.out.println("No , I am dead"); 
            } 
            // 再一次将SAVE_HOOK放空，此时刚才复活的对象，状态变成(unreachable,finalized)
            SAVE_HOOK = null; 
            // 再一次强制系统回收垃圾，此时系统发现对象不可达，虽然覆盖了finalize方法，但已经执行过了，因此直接回收。
            System.gc(); 
            // 为系统回收垃圾提供机会
            Thread.sleep(500); 
            if (null != SAVE_HOOK) { 
                // 这句话不会输出，因为对象已经彻底消失了。
                System.out.println("Yes , I am still alive"); 
            } else { 
                System.out.println("No , I am dead"); 
            } 
        } 
       
        @Override 
        protected void finalize() throws Throwable { 
            super.finalize(); 
            System.out.println("execute method finalize()"); 
           // 这句话让对象的状态由unreachable变成reachable，就是对象复活
            SAVE_HOOK = this; 
        } 
    }  
   ```

   

## 方法区的垃圾回收

#### 方法区的垃圾回收主要是两部分内容：

1. **废弃常量：**

   ​	以字面量回收为例，如果一个字符串”abc“已经进入常量池，但是当前系统没有任何一个String对象引用了叫做"abc"的字面量。那么，如果发生垃圾回收并且有必要时，"abc"就会被系统移除常量池。**常量池中的其他类（接口）、方法、字段的符号引用也与此类似**。

2. **无用的类：**

   - 该类的所有实例都已经被回收，即java堆中不存在该类的任何实例
   - 加载该类的ClassLoader已经被回收
   - 该类对应的jav.lang.Class对象没有在任何地方被引用，无法在任何地方通过反射访问该类的方法

## 垃圾收集算法 - 垃圾回收器都是基于这些算法来实现的

#### 标记-清除（Mark-Sweep）算法：

这是最基础的算法，标记-清除算法就如同它的名字样，分为“标记”和“清除”两个阶段：首先标记出所有需要回收的对象，标记完成后统一回收所有被标记的对象。这种算法的不足主要体现在效率和空间，从效率的角度讲，**标记和清除两个过程的效率都不高**；从空间的角度讲，**标记清除后会产生大量不连续的内存碎片**， 内存碎片太多可能会导致以后程序运行过程中在需要分配较大对象时，无法找到足够的连续内存而不得不提前触发一次垃圾收集动作。

#### 复制（Copying）算法：

复制算法是为了解决效率问题而出现的，它将可用的内存分为两块，每次只用其中一块，**当这一块内存用完了，就将还存活着的对象复制到另外一块上面，然后再把已经使用过的内存空间一次性清理掉**。这样每次只需要对整个半区进行内存回收，内存分配时也不需要考虑内存碎片等复杂情况，只需要移动指针，按照顺序分配即可。

不过这种算法有个缺点，内存缩小为了原来的一半，这样代价太高了。现在的商用虚拟机都采用这种算法来回收新生代，不过研究表明1:1的比例非常不科学，因此**新生代的内存被划分为一块较大的Eden空间和两块较小的Survivor空间，每次使用Eden和其中一块Survivor**。每次回收时，将Eden和Survivor中还存活着的对象一次性复制到另外一块Survivor空间上，最后清理掉Eden和刚才用过的Survivor空间。**HotSpot虚拟机默认Eden区和Survivor区的比例为8:1**，意思是每次新生代中可用内存空间为整个新生代容量的90%。当然，我们没有办法保证每次回收都只有不多于10%的对象存活，**当Survivor空间不够用时，需要依赖老年代进行分配担保**（Handle Promotion）。

#### 标记-整理（Mark-Compact）算法：

复制算法在对象存活率较高的场景下要进行大量的复制操作，效率很低。万一对象100%存活，那么需要有额外的空间进行分配担保。老年代都是不易被回收的对象，对象存活率高，因此一般不能直接选用复制算法。根据老年代的特点，有人提出了另外一种**标记-整理算法，过程与标记-清除算法一样，不过不是直接对可回收对象进行清理，而是让所有存活对象都向一端移动，然后直接清理掉边界以外的内存**

## 垃圾收集器

不同虚拟机所提供的垃圾收集器可能会有很大差别，HotSpot所包含的收集器：

**Young generation:**  Serial , ParNew , ParallelScavenge

**Tenured generation:**  CMS , Serial Old(MSC) , Parallel Old

#### 查看JVM默认使用的垃圾收集器 

cmd执行命令：

java -XX:+PrintCommandLineFlags -version

```properties
查询出来的 -XX：UseParallelGC
UseParallelGC : 虚拟机运行在Server模式下的默认值，打开此开关后，使用ParallelScavenge + Serial Old(PS MarkSweep)的收集器组合进行内存回收
```

#### Serial收集器

是一个采用复制算法的单线程收集器，1. 单线程所以只会使用一个CPU，（一条线程完成垃圾收集工作）2. 进行垃圾收集时必须暂定其他线程的所有工作。

实际工作中，Serial收集器时虚拟机运行在Client模式下的默认新生代收集器（简单高效）。因为用户桌面应用场景中，分配给虚拟机管理的内存一般来说不会很大，收集几十兆甚至一两百兆的新生代停顿时间在几十毫秒最多一百毫秒，只要不是频繁发生，这点停顿时完全可以接受的。

#### ParNew收集器

ParNew收集器其实就是Serial收集器的多线程版本，**除了使用多条线程进行垃圾收集外，其余行为和Serial收集器完全一样，包括使用的也是复制算法**。

ParNew收集器除了多线程以外和Serial收集器并没有太多创新的地方，但是它却是Server模式下的虚拟机首选的新生代收集器，其中有一个很重要的和性能无关的原因是，**除了Serial收集器外，目前只有它能与CMS收集器配合工作**（看图）。CMS收集器是一款几乎可以认为有划时代意义的垃圾收集器，因为它第一次实现了让垃圾收集线程与用户线程基本上同时工作。ParNew收集器在单CPU的环境中绝对不会有比Serial收集器更好的效果，甚至由于线程交互的开销，该收集器在两个CPU的环境中都不能百分之百保证可以超越Serial收集器。当然，随着可用CPU数量的增加，它对于GC时系统资源的有效利用还是很有好处的。**它默认开启的收集线程数与CPU数量相同，在CPU数量非常多的情况下，可以使用-XX:ParallelGCThreads参数来限制垃圾收集的线程数**。

#### Parallel Scavenge收集器

Parallel  Scavenge收集器也是一个新生代收集器，也是用**复制算法**的收集器，也是**并行的多线程**收集器，但是它的特点是它的关注点和其他收集器不同。介绍这个收集器主要还是介绍吞吐量的概念。CMS等收集器的关注点是尽可能缩短垃圾收集时用户线程的停顿时间，而Parallel  Scavenge收集器的目标则是达到一个可控制的吞吐量。所谓吞吐量的意思就是CPU用于运行用户代码时间与CPU总消耗时间的比值，即**吞吐量=运行用户代码时间/（运行用户代码时间+垃圾收集时间）**，虚拟机总运行100分钟，垃圾收集1分钟，那吞吐量就是99%。另外，**Parallel Scavenge收集器是虚拟机运行在Server模式下的默认垃圾收集器。**

　　停顿时间短适合需要与用户交互的程序，良好的响应速度能提升用户体验；高吞吐量则可以高效率利用CPU时间，尽快完成运算任务，主要适合在后台运算而不需要太多交互的任务。

　　虚拟机提供了-XX:MaxGCPauseMillis和-XX:GCTimeRatio两个参数来精确控制最大垃圾收集停顿时间和吞吐量大小。不过不要以为前者越小越好，GC停顿时间的缩短是以牺牲吞吐量和新生代空间换取的。由于与吞吐量关系密切，Parallel Scavenge收集器也被称为“吞吐量优先收集器”。**Parallel  Scavenge收集器有一个-XX:+UseAdaptiveSizePolicy参数，这是一个开关参数，这个参数打开之后，就不需要手动指定新生代大小、Eden区和Survivor参数等细节参数了，虚拟机会根据当前系统的运行情况以及性能监控信息，动态调整这些参数以提供最合适的停顿时间或者最大的吞吐量**。如果对于垃圾收集器运作原理不太了解，以至于在优化比较困难的时候，使用Parallel Scavenge收集器配合自适应调节策略，把内存管理的调优任务交给虚拟机去完成将是一个不错的选择。

#### Serial Old收集器

Serial收集器的老年代版本，同样**是一个单线程收集器，使用“标记-整理算法”**，这个收集器的主要意义也是在于给Client模式下的虚拟机使用

#### Parallel Old收集器

Parallel Scavenge收集器的老年代版本，使用**多线程和“标记-整理”算法**。这个收集器在JDK  1.6之后的出现，“吞吐量优先收集器”终于有了比较名副其实的应用组合，**在注重吞吐量以及CPU资源敏感的场合，都可以优先考虑Parallel  Scavenge收集器+Parallel Old收集器的组合**。

#### CMS收集器

地址：https://www.cnblogs.com/baixianlong/p/10697554.html