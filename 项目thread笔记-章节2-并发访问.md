1. 方法内的变量不存在线程安全问题，因为方法内部的变量是私有的。
2. 在并发的情况下操作全局变量可能发生线程不安全问题。（globalVariable）
3. 多线程访问多个同类对象，每个线程创建一个锁。(twoObjectTwoLock)
4. synchronized声明的方法一定是排队运行的。只有共享资源的读写访问才需要同步化，否则没有必要。(synchronizedMethodLockObject)
    asynchronized异步
5. 多线程下调用同类对象(synchronizedMethodLockObject2)
-  线程已经持有对象的lock，不影响对象中的其他synchronized类型的方法。
-  线程已经持有对象的lock，其他synchronized类型的方法需要按顺序执行，也就是同步。
6. 脏读：在读取实例变量时，此值已经被其他线程更改过了。(dirtyRead)
7. 可重入锁:自己可以再次获取自己的内部锁。父子类继承关系时，子类可以通过可重入锁调用父类的同步方法。
比如有1条线程获得了某个对象的锁，此时这个对象锁还没有释放，当其再次想要获取这个对象的锁的时候还是可以获取的，如果不可锁重入的话，就会造成死锁。（synLockIn_1）
当存在父子类继承关系时，子类完全可以通过可重入锁调用父类的同步方法。（synLockIn_2）
8. 线程异常，锁自动释放。（throwExceptionNoLock）
9. 同步不具有继承性。子类不会继承父类方法的synchronized属性。（synNotExtends）
10. 不在synchronized块中就是异步执行，在synchronized块中就是同步执行。（syncBlock）
11. 当一个线程访问object的一个synchronized(this)同步代码块时，其他线程对同一个object中所有其他synchronized(this)同步代码块的访问将被阻塞，这说明synchronized使用的“对象监视器”是一个。（doubleSyncBlock）
12. synchronized(this)同步代码块锁定当前对象，synchronized方法也按序执行。（synchronizedThis）
13. synchronized(非this对象)同步代码块：对象监视器必须是同一个对象才会同步，否则异步。（synBlockString）      
    线程中的单例对象如果不是同步的，会产生脏读。（syncBlockList）
14. synchronized(非this对象)和synchronized方法是异步调用的。对于监视对象不同，所以运行结果就是异步的（synBlockString2）
15. 多线程调用同一个同步方法的执行顺序是随机的。（syn_Out_asyn）
16. class锁：synchronized static方法        
    class锁和对象锁特点上没有区别，但是是两个锁。两种锁之间是异步的。(synTwoLock)
17. 多个同步synchronized(class)代码块也是按顺序执行，也就是同步。（synMoreObjectStaticOneLock）
18. synchronized(string)需要注意string常量池问题，编译期生成的各种字面量和符号引用不适合作为锁对象。(StringAndSyn)
19. synchronized方法的无限等待。（twoStop）
    使用不同的对象锁,解决无限等待的方法，（twoNoStop）
20. 死锁：多线程中因为不同的线程都在等待根本不可能释放的锁，从而导致所有的任务都无法继续完成。（deadLock）
    检查死锁的命令：jstack -l pid
21. 内部类中同步对象和同步方法与普通的类的特点一样。（innerStaticClassSyn）
    synchronized(class)对class上锁后，其他线程只能以同步的方式调用class的静态同步方法。（innerStaticClassSyn2）
22. 运行过程中原本的锁对象变化成另一个锁对象时会导致异步。（setNewStringTwoLock）
23. 锁对象的属性变化不影响同步。（setNewPropertiesLockOne）
24. 线程间共享变量
- 线程执行顺序导致的死循环。（willNotStop）
- 实现Runnable的run方法，解决死循环。（willStop）
- 使用volatile修饰的变量，在多线程中共享变量，来控制循环是否继续执行。（willStop2）  
下面将关键字synchronized和volatile进行- -下比较:
1)关键字volatile是线程同步的轻量级实现，所以volatile性能肯定比synchronized要好，并且volatile只能修饰于变量，而synchronized可以修饰方法，以及代码块。  
随着JDK新版本的发布，synchronized 关键字在执行效率上得到很大提升，在开发中使用synchronized关键字的比率还是比较大的。  
2)多线程访问volatile 不会发生阻塞，而synchronized会出现阻塞。  
3)volatile能保证数据的可见性，但不能保证原子性;而synchronized可以保证原子性，也可以间接保证可见性，因为它会将私有内存和公共内存中的数据做同步。
4)关键字volatile解决的是变量在多个线程之间的可见性;而synchronized关键字解决的是多个线程之间访问资源的同步性。  
线程安全包含原子性和可见性两个方面，Java的同步机制都是围绕这两个方面来确保线程安全的。  
25. volatile不具备原子性。volatile原理之后详细探究(volatileThread)
26. 使用原子类进行i++操作。(AtomicInteger)
27. 原子类也并不安全(atomicIntergerNoSafe)
28. synchronized可以使多个线程访问同一个资源具有同步性，而且它还具有将线程工作内存中的私有变量与公共内存中的变量同步的功能。（synchronizedUpdateNewValue）
多线程并发着重“外练互斥，内修可见”，只是多线程并发的重要技术点。