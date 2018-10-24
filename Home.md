# 项目thread笔记
## 章节1
## 什么是线程？
进程是操作系统结构的基础；是一次程序的执行；是一个程序及其数据在处理机上顺序执行时所发生的活动；是程序在一个数据集合上运行的过程，他是系统进行资源分配和调度的一个单独单位。     
对于计算机来说没一个任务都是一个进程（Process），在每个进程内部至少有一个线程（Thread）是在运行中。 

## 实现的方式
1. 继承Thread    
2. 实现Runnable    

### Thread的api方法
getName()获取线程名称。    
getId()获取唯一标识。  
start()是异步的，方法通知线程规划器此线程已经准备就绪，等待调用线程对象的run()方法。    
thread.run()是同步的，有main主线程调用run方法，必须等run方法中的代码执行完才能执行后面的代码。    
执行start方法的顺序不代表线程启动的顺序。   
this:当前线程。    
currentThread()：表示承载当前线程的线程。
isAlive()判断当前线程是否处于活动状态。   
sleep()当前线程休眠。   
interrupt()给当前线程标记一个中断状态。不会中断线程。  
interrupted()判断当前线程是否含被标记中断。执行后讲标记状态清除。   
isInterrupted()判断当前线程是否被标记中断，但不清除状态标识。   
stop()立即停止线程。    
suspend()暂停线程。 
resume()恢复线程。  
yidld()放弃当前cup资源，将它让给其他任务去占用cpu执行时间。但是时间不确定。  
setPriority()设置线程的优先级。 1~10级，默认为5     
setDaemon(true):守护线程,当进程中不存在用户线程了，则守护线程自动销毁。守护线程创建的线程也是守护线程。  

#### 实现Runnable接口创建线程    
创建类A实现Runnable，重写run方法。     
申明类A对象，Thread thread=new Thread(类A对象);thread.run();

## 特点
在sleep中的线程被interrupt中断时，会抛出InterruptedException异常    
线程调用stop()时，隐式抛出ThreadDeath异常。使用stop（）可能给数据造成不一致的结果，是一个过期的方法。    
可以使用return结合interrupt使用来控制线程的停止。   
suspend和resume使用时会独占对象，使得其他线程无法访问公共同步对象。   
suspend()执行后会导致线程不同步，从而导致数据一致性问题。还会影响synchronized方法。   
优先级具有随机性。  



