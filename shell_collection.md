# shell妙用收集

### 获取一个目录的上级目录

   `echo "/var/log/audio" |sed 's@\(/.*/\)[^/]\{1,\}/\?@\1@'`
* * *
   `echo "/etc/rc.d/rc.sysinit" | sed -r 's@(/.*/)[^/]+/?@\1@'`
