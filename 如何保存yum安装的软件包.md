## 安装过程中缓存的路径 
```
/var/cache/yum/x86_64/7/base/packages/
```
## 开启默认保存缓存，需要将keepcache设置为1
[root@wifi ~]# vim /etc/yum.conf 
```
[main]
cachedir=/var/cache/yum/$basearch/$releasever
```
_**keepcache=0**_
```
debuglevel=2
logfile=/var/log/yum.log
exactarch=1
obsoletes=1
gpgcheck=1
plugins=1
installonly_limit=5
bugtracker_url=http://bugs.centos.org/set_project.php?project_id=23&ref=http://bugs.centos.org/bug_report_page.php?category=yum
distroverpkg=centos-release
```