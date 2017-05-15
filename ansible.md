```
9.变量优先级
* extra vars(命令中-e)最优先
* inventory 主机清单中连接变量(ansible_ssh_user 等) * play 中 vars、vars_files 等
* 剩余的在 inventory 中定义的变量
* 系统的 facts 变量
* 角色定义的默认变量(roles/rolesname/defaults/main.yml)
注释：子组会覆盖父组，主机总是覆盖组定义的变量
```
## [条件测试](http://www.jianshu.com/p/ae74f5f39828)