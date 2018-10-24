1. 饿汉模式(singleton_0)
    立即加载方式==饿汉模式,	此版本代码的缺点是不能有其它实例变量,因为getInstance()方法没有同步，所以有可能出现非线程安全问题
2. 失败的饿汉模式(singleton_1)
    延迟加载方式==饿汉模式。
    如果在多线程的环境下，就会取出多个实例的情况，与单例模式是不符的。(singleton_2)
3. 使用synchronized饿汉模式，效率低下
- synchronized方法饿汉模式(singleton_2_1)
- synchronized(class)饿汉模式,非线程安全(singleton_2_2)(singleton_3)
- 使用DCL双检查锁机制。线程安全(singleton_5)
4. 使用静态内部类实现单例模式,线程安全(singleton_7)
5. 序列化与反序列化的单例模式，需要重写readResolve()才是线程安全的。(singleton_7_1)
6. 使用static代码块实现单例模式(singleton_8)
7. 使用enum枚举数据类型实现单例模式。(singleton_9)(singleton_10)
 
**从分析来看静态代码块时间最简单而且安全。**