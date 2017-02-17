Java new 出来的对象一般存放在 堆这块内存区域上，JVM 对于堆中不被使用的对象做清理，并且回收对象内存称作垃圾回收

# 如何判定对象是否被使用
## 通过引用计数器
每次有变量引用这个对象的时候，把对应的计数器+1，当变量引用超过其生命周期或者变量值被设为其他对象的引用-1。 当计数器为0的时候则表明对象没有被使用可以被垃圾回收
```java
    public void method1(){
        Person p = new Person();                 // counter = 1
        method2(p);                   
        System.out.println(p.getDisplayName());
    }                                            // counter = 0
    
    public void method2(Person person) {         // counter = 2
        person.setDisplayName("wei");
    }
```
* 优点：效率高
* 缺点：无法回收两个相互引用的无用对象
```java
    public void method1(){
        Teacher t = new Teacher();             // counter_t =1
        Student s = new Student();             // counter_s =1
        
        t.setStudent(s);                       // counter_s =2
        s.setTeacher(t);                       // counter_t =2
        s=null;                                // counter_s =1
        t=null;                                // counter_t =1  
    }                                          
```

## 通过根搜索算法
把JVM对象引用关系描绘成一个树状图，从树状图的根节点(GC Root)开始便利，在树的路径上的对象标记为有用对象其他则标记为可被清理对象.
![](http://ww1.sinaimg.cn/mw690/7178f37egw1etbmyb4jugj20ku0ajmy0.jpg?_=5522836)
### java中可作为GC Root的对象有

* 虚拟机栈中引用的对象
例1
```java
    public void method1(){
        Person p = new Person();                 // Person对象此时作为GCRoot 
        method2(p);                   
        System.out.println(p.getDisplayName());
    }                                             // 方法执行完毕 Person对象就不满足作为GCRoot的条件，也没有其他对象引用，此时可回收                      
    
    public void method2(Person person) {         
        person.setDisplayName("wei");
    }
```

例2
```java
    public void method1(){
        Teacher t = new Teacher();             // Teacher对象此时作为一个GCRoot
        Student s = new Student();             // Student对象此时作为一个GCRoot
        
        t.setStudent(s);                       // (CGRoot Teacher) --> Student
        s.setTeacher(t);                       // (CGRoot Student) --> Teacher
        s=null;                                // Student 对象此时不满足作为GCRoot的条件，但是还被(CGRoot Teacher)所引用，不能被回收
        t=null;                                // Teacher 对象此时不满足作为GCRoot的条件， 也没有其他对象在引用。Teacher可被回收，进而Student 也可以被回收。
    }                                          
```

* 方法区中静态属性引用的对象
```java
public class Test {

    public static Person person;
    
    public void method1(){
        person = new Person();                  // Person对象满足作为GCRoot的条件 
        person.setCar(new Car());               // (GC Root Person)--> Car
    }                                           // 方法执行完毕 静态引用的生命周期没有结束 所以Person对象还是被静态变量引用 Person Car 对象不会被回收

}
```

```java
public class Test {

    public static Person person;
    
    public void method1(){
        person = new Person();                  // Person对象满足作为GCRoot的条件 
        person.setCar(new Car());               // (GC Root Person)--> Car
        person = null;                          // Person对象不满足作为GCRoot的条件 所以 Person Car 对象此时可以被回收
    }                                       
}
```
* 方法区中常量引用的对象
```java
public class Test {
    public final Person person = new Person();   // Person对象满足作为GCRoot的条件 
    public void method1(){
        person.setCar(new Car());                // (GC Root Person)--> Car
    }                                            // 方法执行完毕 常量引用的生命周期没有结束 所以Person对象还是变量引用 Person Car 对象不会被回收
}
```
* 本地方法栈中引用的对象（Native对象）

# Java 堆的逻辑分区
一般JVM 会用分代垃圾回收机制来回收堆中的对象来提高垃圾回收效率，所以会把堆内存逻辑上分为新生代(new generation) 和老年代(old generation);

![](http://ww3.sinaimg.cn/mw690/7178f37egw1etbmycakylj20fn08kgmb.jpg?_=5522836)

* 新生代的垃圾回收称作**Minor GC**, GC代价比较小。 所以频率也会比较高。 
* 另一种GC **Full GC**， 会同时回收老年代 和新生代的对象。

## 新生代
* 大部分新生成的对象首先都是放在年轻代的。年轻代的目标就是尽可能快速的收集掉那些生命周期短的对象。

* 新生代内存会分为一个**Eden区**和两个**Survivor(from, to)区**。默认大小比例为8：1：1。大部分对象在Eden区中生成。回收时先将Eden区和From区存活对象和复制到一个To区，然后清空Eden区和From区。 From区和To区名字不是固定的，每次minorGC都会使之前的From 和To区对应的内存名字调换。

* 当To区不足以存放 Eden和From的存活对象时，就将存活对象直接存放到老年代。

## 老年代

* 在年轻代中经历了N次垃圾回收后仍然存活的对象，就会被放到年老代中。因此，可以认为年老代中存放的都是一些生命周期较长的对象。

* 内存比新生代也大很多(大概比例是1:2)，当老年代内存满时触发Major GC即Full GC

# 垃圾回收器
老年代和新生代会根据效率选择不同的垃圾回收器
* 新生代垃圾回收器 一般会选择用 **标记-复制**算法的垃圾回收器。因为内存空间比较小，并且一般存活的相对少一些。
* 老年代因为内存比较大，并且存活的对象比较多。所以采取复制算法会消耗大量时间和CPU。 所以一般会使用 **标记-清除** 算法
