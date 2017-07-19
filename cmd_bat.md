## cmd批量创建文件
```
@echo off
set b="dkfj dkf"
for %%a in (I-APIGW-ASGARD01.xsh  I-APIGW-DB01.xsh  I-APIGW-KFK01.xsh  I-APIGW-KFK03.xsh  I-APIGW-LB02.xsh  I-APIGW-LB04.xsh   I-APIGW-MEM02.xsh   I-APIGW-NGXS02.xsh  I-APIGW-SB02.xsh  I-APIGW-SB04.xsh I-APIGW-ASGARD02.xsh  I-APIGW-DB02.xsh  I-APIGW-KFK02.xsh  I-APIGW-LB01.xsh   I-APIGW-LB03.xsh  I-APIGW-MEM01.xsh  I-APIGW-NGXS01.xsh  I-APIGW-SB01.xsh    I-APIGW-SB03.xsh ) do (
cd . > %%a
)
```


## 添加永久路由
`route add -p 172.30.65.47  mask 255.255.255.255       10.65.76.1 `