# Welcome to the linux211.github.io wiki!
## shell 输入密码不回显


  #！/bin/bash
  passwd=""
  echo -n "please input password:"
  stty -echo 
  read passwd
  echo 
  stty echo
  echo "The password is $passwd"

 shell 中的read的-s选项可以直接实现输入内容不回显。
  #!/bin/bash
  passwd=""
  echo -n "please input password:"
  read -s passwd
  echo 
  echo "The password is $passwd"