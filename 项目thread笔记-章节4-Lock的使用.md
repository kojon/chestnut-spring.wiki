在Java多线程中，可以使用synchronized关键字来实现线程之间同步互斥，但在JDK1.5中新增加了ReentrantLock类也能达到同样的效果，并且在扩展功能上也更加强大，比如具有嗅探锁定、多路分支通知等功能，而且在使用上也比synchronized更加的灵活。
1. ReentrantLock：调用ReentrantLock对象的lock()方法获取锁,调用unlock()方法释放锁。（ReentrantLockTest）
2. 使用ReentrantLock实现同步。(ConditionTestMoreMethod)
3. 使用Condition实现等待/通知。
- condition.await()和调用前如果lock不是lock状态，会抛出java.lang.IllegalMonitorStateException(UseConditionWaitNotifyError)
- condition.await()后可以通过其他线程调用condition.signal()唤醒。本线程已经等待中不能执行后面的代码，所以也不能唤醒自己。(UseConditionWaitNotifyOK)
- 唤醒多个await的线程。(siginalAll)
- 为不同线程设置不同监视器,可以指定唤醒的线程。(siginalTheOne)
- condition.awaitUninterruptibly() 等待中不会被停止的监视条件。(awaitUninterruptiblyTest_1,awaitUninterruptiblyTest_2)
- awaitUntil(Date deadline) 指定时间等待期，可以被其他线程提前唤醒。(awaitUntilTest)
- Condition多线程按序执行(condition123)
4. 实现生产者消费者模式，如果使用signal会导致假死。出现连续相同类型的打印是因为signalAll()唤醒了多个相同类型的生产者或消费者。(producer_consumers)
5. 公平与非公平锁:  new ReentrantLock(isFair) 默认采用非公平锁
公平锁表示线程获取锁的顺序是按照线程加锁的顺序来分配的，即先来先得的FIFO先进先出顺序。  
非公平锁就是一种获取锁的抢占机制，是随机获得锁的，和公平锁不一样的就是先来的不一-定先得到锁，这个方式可能造成某些线程一 直拿不到锁，结果也就是不公平的了。(Fair_noFair_test)
6. ReentrantLock排它锁，线程安全但是效率低下。(lockMethods)
- lock.getHoldCount() 查询当前线程保持锁定的个数，也就是调用lock()的次数。(lockMethods/getHoldCount)
- lock.getQueueLength() 返回正在等待获取此锁定的线程估计数。(lockMethods/getQueueLength)
- lock.getWaitQueueLength() 返回等待与此锁定相关的给定条件Condition的线程估计数。 (lockMethods/getWaitQueueLength)
- lock.hasQueuedThread(threadA) 查询指定线程是否在等待中。(lockMethods/hasQueuedThread)
- lock.hasQueuedThreads() 查询是否有线程正在等待获取此锁定。(lockMethods/hasQueuedThread)
- lock.hasWaiters(newCondition)  查询是否有线程正在等待与此锁定有关的condition条件。 (lockMethods/hasWaiters)
- lock.isFair() 判断是不是公平锁。 (lockMethods/isFair)
- lock.isHeldByCurrentThread()查询当前线程是否保持此锁定。(lockMethods/isHeldByCurrentThread)
- lock.isLocked() 查询此锁定是否有任意线程保持。(lockMethods/isLocked)
- lock.lockInterruptibly() 如果当前线程未被interrupt中断，则获取锁定，如果已经被中断则出现异常。(lockMethods/lockInterruptibly1)(lockMethods/lockInterruptiblyTest2)
- lock.tryLock() 仅在调用时锁定未被另一个线程保持的情况下，才获取锁定。(lockMethods/tryLock)
- tryLock(long timeout, TimeUnit unit) 如果锁定在给定等待时间内没有被另一个线程保持，且当前线程未被中断，则获取该锁定。(tryLock_param)
7. ReentrantReadWriteLock
读写锁表示也有两个锁，一个是读操作相关的锁，也称为共享锁;另一个是写操作相关的锁，也叫排他锁。也就是多个读锁之间不互斥，读锁与写锁互斥，写锁与写锁互斥。在没有线程Thread进行写入操作时，进行读取操作的多个Thread都可以获取读锁，而进行写人操作的Thread只有在获取写锁后才能进行写人操作。即多个Thread可以同时进行读取操作，但是同一时刻只允许一个Thread进行写人操作。
- 读读不互斥。(ReadWriteLockBegin1)
- 写写互斥。(ReadWriteLockBegin2)
- 读写互斥。(ReadWriteLockBegin3)
- 写读互斥。(ReadWriteLockBegin4)

