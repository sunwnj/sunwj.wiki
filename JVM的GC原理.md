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

   ​

## 方法区的垃圾回收

#### 方法区的垃圾回收主要是两部分内容：

1. **废弃常量：**以字面量回收为例，如果一个字符串”abc“已经进入常量池，但是当前系统没有任何一个String对象引用了叫做"abc"的字面量。那么，如果发生垃圾回收并且有必要时，"abc"就会被系统移除常量池。**常量池中的其他类（接口）、方法、字段的符号引用也与此类似**。
2. **无用的类：**
   - 该类的所有实例都已经被回收，即java堆中不存在该类的任何实例
   - 加载该类的ClassLoader已经被回收
   - 该类对应的jav.lang.Class对象没有在任何地方被引用，无法在任何地方通过反射访问该类的方法

## 垃圾收集算法 - 垃圾回收器都是基于这些算法来实现的

