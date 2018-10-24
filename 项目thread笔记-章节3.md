## 等待通知机制
1. 不使用等待通知机制实现线程间通信(TwoThreadTransData)    
线程之间通过监听变量来实现，监听会消耗cpu资源。
2. wait使线程停止运行(wait)
3. notify使停止的线程继续运行(notify)    
调用wait和notify的对象都需要在同步方法或方法块中被调用，否则抛出IllegalMonitorStateException.
4. 线程的运行状态  
    4.1 新创建一个新的线程对象后，再调用它的start() 方法，系统会为此线程分配CPU资源，使其处于Runnable (可运行)状态，这是一个准备运行的阶段。如果线程抢占到CPU资源，此线程就处于Running (运行)状态。  
    4.2 Runnable状态和Running状态可相互切换，因为有可能线程运行一段时间后， 有其他高优先级的线程抢占了CPU资源，这时此线程就从Running状态变成Runnable状态。  
线程进人Runnable状态大体分为如下5种情况:  
    - 调用sleep()方法后经过的时间超过了指定的休眠时间。
    - 线程调用的阻塞IO已经返回，阻塞方法执行完毕。
    - 线程成功地获得了试图同步的监视器。
    - 线程正在等待某个通知，其他线程发出了通知。
    - 处于挂起状态的线程调用了resume 恢复方法。
    
    4.3 Blocked 是阻塞的意思，例如遇到了一个I0操作，此时CPU处于空闲状态，可能会转而把CPU时间片分配给其他线程，这时也可以称为“暂停”状态。Blocked 状态结束后，进入Runnable状态，等待系统重新分配资源。  
出现阻塞的情况大体分为如下5种:  
    - 线程调用sleep方法，主动放弃占用的处理器资源。
    - 线程调用了阻塞式10方法，在该方法返回前，该线程被阻塞。
    - 线程试图获得-一个同步监视器，但该同步监视器正被其他线程所持有。
    - 线程等待某个通知。
    - 程序调用了suspend 方法将该线程挂起。此方法容易导致死锁，尽量避免使用该方法。  
    
    4.4  run方法运行结束后进人销毁阶段，整个线程执行完毕。
5. 当方法wait()被执行后，锁会自动释放，notify()方法需要在synchronized代码块后才释放锁。
6. 当线程在wait状态时，调用线程对象的interrupt方法会出现InterruptedException异常。
7. notifuAll方法会唤醒全部线程。IllegalMonitorStateException
8. wait(long)等待指定时间内是否有线程对锁进行唤醒，如果超过这个时间则自动唤醒。(waitHasParamMethod)
9. 提前notify对于wait的线程是没有作用的。（firstNotify）
10. wait等待条件发生变化，也容易造成程序逻辑混乱。（waitOld）
11. 生产者-消费者模式实现操作值 (producer_consumer)
12. 多生产多消费模式下的假死的状态。notify()可能唤醒的是同类模型的对象导致判断条件通过进入wait状态，运行的时间长了之后可能出现全部都出于wait状态。（producer_consumer_allWait）
    解决假死的方法：将notify()换成notifyAll()
13. 单生产者单消费者模式操作栈。(p_c_stack)
14. 单生产者多消费者模式操作栈。(p_c_stack2)
    解决假死的方法：将消费者中notify()换成notifyAll()。 (p_c_stack3)
15. 多生产者单消费者模式操作栈。（p_c_stack4）
16. 多生产者多消费者模式操作栈。（p_c_stack5）
17. 通过管道进行线程间通信
- 字节流：PipedInputStream和PipedOutputStream(pipeInputOutput)
- 字符流：PipedReader和PipedWrite(pipeReaderWriter)
流之间建立连接使用connect，例如outputStream.connect(inputStream);对象放在左右没有关系，但是只能连接一次。
19. 实战：等待 通知之交叉备份（wait_notify_insert_test）
20. 方法join的使用
当主线程想在子线程结束后再结束,使用sleep不确定休眠时间，但是使用while来监听子线程的状态(joinTest1)  
join的作用是调用join的线程对象正常运行，而是当前线程就行无期限的阻塞，等待调用join线程销毁后再继续执行。（joinTest2）
join与synchronized的区别：join在内部使用wait()方法进行等待，而synchronized使用的是对象监视器原理做同步。
join因为使用的是wait机制，所以也具有wait的特性，调用线程对象的interrupt方法会出现InterruptedException异常（joinException）
21. join(long)在内部使用的是wait(long)实现的，所以也具有释放锁的特点。sleep(long)不会释放锁。（join_sleep_1）
22. join(long)的陷阱，提前运行了join后的代码。(joinMoreTest)
23. ThreadLocal:使用ThreadLocal包装的变量，可以让每一个线程都有自己共享变量。（ThreadLocal）(ThreadLocalTest) (ThreadLocal33)
24. ThreadLocal设置默认值重写initialValue方法，解决get()返回null问题。(ThreadLocal22)
25. InheritableThreadLocal：使用InheritableThreadLocal可以在子线程中取得父线程继承下来的值。需要注意并发时可能取的值还是旧值。(InheritableThreadLocal1)