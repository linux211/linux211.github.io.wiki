作为一个喜欢刨根问底儿的IT狗，我还是要知道怎么设置才能达到不在图形界面下设置就全机上网，经过我的仔细观察，发现，基本上百度搜到的文章只提到了`http_proxy,ftp_proxy`。而且对很多人来讲，这个设置不能达到效果，所以我研究了一下在图形界面上设置网络代理都干嘛了！功夫不负苦心人，下面我贴出设置的环境变量，大家一眼就能看明白。
```
export http_proxy=http://192.168.1.1:3128/  
export FTP_PROXY=http://192.168.1.1:3128/  
export ftp_proxy=http://192.168.1.1:3128/  
export all_proxy=socks://192.168.1.1:3128/  
export ALL_PROXY=socks://192.168.1.1:3128/  
export HTTPS_PROXY=http://192.168.1.1:3128/  
export https_proxy=http://192.168.1.1:3128/  
export HTTP_PROXY=http://192.168.1.1:3128/  
export no_proxy=localhost,127.0.0.1,192.168.0.0  
```
如果不想每次都敲这么多`export`， 直接在`/etc/profile`或者是`~/.bash_profile`文件末尾加上上述一堆`export`即可。

当然，如果你的代理服务器要求认证，只需要将`192.168.1.1:3128`改为如下格式：
```
username:password@proxy_ip:port  
```