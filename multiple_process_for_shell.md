## shell脚本多进程运行

shell 多进程  
例子  
解释  
执行效率

### 例子
```
#!/bin/bash
for ip in 172.30.51.{1..254}
do
  (
   ping $ip -c 2 &>/dev/null;
   if [ $? -eq 0 ]; then
     echo $ip is alive
     
   fi
  ) &
done
wait
```
程序运行结果是长这个样子的
```
172.30.51.231 is alive
172.30.51.226 is alive
172.30.51.232 is alive
172.30.51.229 is alive
172.30.51.234 is alive
172.30.51.228 is alive
172.30.51.11 is available
172.30.51.6 is available
172.30.51.12 is available
172.30.51.9 is available
172.30.51.7 is available
172.30.51.16 is available
172.30.51.17 is available
```

简化版  
`for ip in 172.30.51.{1..254}; do (ping $ip -c 2 &>/dev/null&&echo $ip is alive|| echo $ip is available;) & done`  
### 解释
重点是在于`()`和`&`，把`for`里面需要执行的命令当作一个`组合并在后台运行`。
`wait`等待所有后台子程序执行完毕

### 执行效率
使用time可以查看运行的时间。这个效率我就不用多说了吧。

```
time bash ip.sh
172.30.51.1 is alive
172.30.51.3 is alive
172.30.51.4 is alive
172.30.51.2 is alive

real	0m3.122s
user	0m0.227s
sys	0m0.398s
```