#### 使用说明

1. 使用IDL定义定时任务服务
    ```
   namespace java com.isuwang.soa.time.service
    service TimeTaskService {
        void timerTask1(),
        void timerTask2()
    }
    ```
    方法不需要也不能添加参数

2. 使用dapeng-code-generator生成代码，跟其他soa服务一样

3. install api

4. 实现TimeTaskService
    ```java
    @ScheduledTask
    public class TimerTaskServiceImpl implements TimeTaskService {
    
        @Override
        @ScheduledTaskCron(cron = "0 0/1 * * * ?")
        public void timerTask1() throws SoaException {
            System.out.println("timerTask1 is being executed");
        }
    
        @Override
        public void timerTask2() throws SoaException {
        }
    }
    ```
    注意:
    1. 类上需要使用标签`@ScheduledTask`;
    2. 方法上需要使用标签`@ScheduledTaskCron(cron = "...")`, cron的值即调度时序，与Quartz Cron表达式一致。
    
5. 启动服务

6. 查看日志：
    ```
    08-26 11:02:00 000 DefaultQuartzScheduler_Worker-6 INFO - 定时任务(com.isuwang.soa.time.service.TimerTaskServiceImpl:timerTask1)开始执行
    timerTask1 is being executed
    08-26 11:02:00 000 DefaultQuartzScheduler_Worker-6 INFO - 定时任务(com.isuwang.soa.time.service.TimerTaskServiceImpl:timerTask1)执行完成
    ```
    
7. 已经测试过定时任务操作数据库和调用其它服务，没有异常。