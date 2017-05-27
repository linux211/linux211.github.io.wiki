# shell妙用收集

### 获取一个目录的上级目录

   `echo "/var/log/audio" |sed 's@\(/.*/\)[^/]\{1,\}/\?@\1@'`
* * *
   `echo "/etc/rc.d/rc.sysinit" | sed -r 's@(/.*/)[^/]+/?@\1@'`

|环境|DMZ区访问|POD区访问|

### 判断系统类型
`awk -F'[()]'  '{split($(NF-4),a," ");print a[1]}' /proc/version`
### 获取系统类型，并以大写显示
`awk -F'[()]'  '{split($(NF-4),a," ");print toupper(a[1])}' /proc/version`