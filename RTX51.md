1、时间轮转的任务切换 :TIMESHARING 不能为0 ，任务中需要使用os_wait 或者 os_switch_task代替任务超时切换以提高系统和任务响应。
   TIMESHARING 值是时间轮转需要使用的时钟滴答数。
2、协作式任务：TIMESHARING 为0，任务中必须有os_wai 或者 os_switch_task来进行任务切换
3、时钟滴答计算公式：
12MHz为例
10ms =0.01s =100Hz = 12MHz/12/n(写入代码中的值)；
33M  INT_CLOCK = 29167 ---》10ms  ----2917 1ms
24M  INT_CLOCK = 20000 ---》10ms  ----2000 1ms