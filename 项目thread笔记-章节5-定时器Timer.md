1. schedule单次任务的使用(timerTest1)
- timer.schedule(TimerTask task, Date firstTime) 使用非守护线程的time，执行过去时间的定时任务，执行任务之后线程不会结束。（timerTest1/Run1）
- timer.schedule(TimerTask task, Date firstTime) 使用守护线程的time，执行过去时间的定时任务，执行任务之后线程会销毁。（timerTest1/Run1TimerIsDaemon）
- 同一个time多个定时任务的按序执行。（timerTest1/timerTest1）
- 同一个time多个定时任务的按序执行。如果之前的任务耗时较长，则后面的任务执行时间也会延迟执行。（timerTest1/Run2Later）
2. schedule循环任务的使用(timerTest2)
- timer.schedule(TimerTask task, Date firstTime, long period)指定的时间之后，按指定的间隔周期无限循环地执行任务。(timerTest2/Run)
- timer.schedule(TimerTask task, Date firstTime, long period)当前时间大于指定时间则立刻执行。(timerTest2/Run2_1)
- TimerTask的this.cancel()将自身从任务队列中清除。(timerTest2/Run2)
- Timer的cancel()将任务队列中的全部任务清空。(timerTest2/Run3)
- Timer的cancel()未抢到queue锁未能结束任务。(timerTest2/Run4)
3. schedule延迟任务的使用。
- timer.schedule(TimerTask task, long delay)延迟指定时间后执行一次任务。(timerTest3)
- timer.schedule(TimerTask task, long delay, long period)延迟指定时间后周期循环执行任务。(timerTest4)
4. schedule执行的时间点(timerTest5)  
    schedule：如果执行任务的时间没有被延迟，那么下次任务的执行时间参考的是上一次任务的开始时间来计算。  
    - 在不延时的情况下，如果执行任务的时间没有被延时，则下一次执行任务的时间是上一次任务的开始时间加上delay时间。(timerTest5/Run1)
    - 如果执行任务的时间被延时，那么下次任务的执行时间以上一次结束的时间为参考来开始。(timerTest5/Run2)
    - schedule方法不具有追赶执行性。(timerTest5/Run5)
    
    scheduleAtFixedRate：如果执行任务的时间没有被延时，那么下一次任务的执行时间参考的是上一次任务的“结束”时的时间来计算。
    - 如果执行任务的时间没有被延时，则下一次执行任务的时间是上一次任务的开始时间加.上delay时间。(timerTest5/Run3)(timerTest5/Run4)
    - scheduleAtFixedRate方法具有追赶执行性。(timerTest5/Run6)