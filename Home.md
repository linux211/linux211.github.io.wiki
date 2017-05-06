
# [markdown语法手册](http://blog.csdn.net/witnessai1/article/details/52551362)
## [linux命令速查手册](http://linux.51yip.com/)
## [books](http://manual.51yip.com/)
## [linux系统、命令](http://www.runoob.com/linux/linux-tutorial.html)

## shell 输入密码不回显

```
#！/bin/bash
passwd=""
echo -n "please input password:"
stty -echo 
read passwd
echo 
stty echo
echo "The password is $passwd"
```


 shell 中的read的-s选项可以直接实现输入内容不回显。
```
#!/bin/bash
passwd=""
echo -n "please input password:"
read -s passwd
echo 
echo "The password is $passwd"
```
***

***

***
