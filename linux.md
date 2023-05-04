#删除环境变量
set ENV=

##
time 
[lhd@localhost ~]$ time cat
^C
real 1m38.390s
user 0m0.000s
sys 0m0.001s

real显示的值就是程序运行的时间，大于等于user+sys的值。 
说明： real 所使用的真实的时间
user 执行此命令时CPU处于用户态的时间
sys 执行此命令时CPU处于核心态的时间
真实时间多于用户态时间加上核心态时间，为什么会这样？
是因为cpu同时还在执行其他的任务