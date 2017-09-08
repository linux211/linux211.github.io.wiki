正则表达式匹配ip：`((2[0-4]\d|25[0-5]|[01]?\d\d?)\.){3}(2[0-4]\d|25[0-5]|[01]?\d\d?)`  
`((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)`

`ip a show eth0|egrep -o '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)/' `

```
obtain_ip=`ip a show eth0|egrep -o '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)/' `
ip_addr=${obtain_ip%/*}
echo $ip_addr
```
### 获取网卡和IP对应关系（centos）
`ifconfig|sed -rn '/^[^ ]/{s#^([^ ]*): .*#\1#g;h;: top;n;/^$/b;s#^.*inet (((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)).*#\1#g;T top;H;x;s/\n/|/g;p}'`
### 获取网卡和IP与掩码对应关系（centos）
`ifconfig|sed -rn '/^[^ ]/{s#^([^ ]*): .*#\1#g;h;: top;n;/^$/b;s#^.*inet (((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)).*netmask (((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)) .*#\1,\5#g;T top;H;x;s/\n/,/g;p}'`
### 获取网卡和IP与掩码对应关系（suse）
`ifconfig|sed -rn '/^[^ ]/{s#^([^ ]*) .*#\1#g;h;: top;n;/^$/b;s#^.*inet addr:(((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)) {2}.* {2}Mask:(((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)).*#\1,\5#g;T top;H;x;s/\n/,/g;p}'`
### 获取网卡和IP与掩码对应关系（centos and suse）
`ifconfig|sed -rn '/^[^ ]/{s#^([^ ]*)[: ]\s.*#\1#g;h;: top;n;/^$/b;s#^.*inet( addr)?[: ](((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)).*[Mm]ask[: ](((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)).*#\2,\6#g;T top;H;x;s/\n/,/g;p}'`
### 获取所有网卡设备名
`ip a|awk -F'[: ]' '$1~/[0-9]+/&&$3!~/lo/{print $3}'`
### 获取除环回口外的第一个IP
```
obtain_ip=`ip a |egrep -vw 'lo' |egrep -o '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)/' `
ip_addr=${obtain_ip%%/*}
echo $ip_addr
```
### 获取除环回口外的最后一个IP
```
obtain_ip=`ip a |egrep -vw 'lo' |egrep -o '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)/' `
ip_addr=`echo $obtain_ip|awk -F "[/ ]" '{print $(NF-1)}'`
echo $ip_addr
```
### 获取浮动IP
```
ip_addr=`ip a |egrep -vw 'lo'|awk -F"[ /]+" '$NF~/:1$/{print$3}'`
echo $ip_addr
```

### 获取除回环口之外的网卡信息
`ifconfig |awk '{RS=""}$1!~/lo/{print $0}'`

### IP和子网掩码的运算
```
#!/bin/bash
pod_gw='100.125.1.4'
interface=$(ip a|awk -F'[: ]' '$1~/[0-9]+/&&$3!~/lo/{print $3}')
for if_name in $interface
do
ip=`ifconfig $if_name|awk -F"[: ]+" '$2=="inet"{if($3=="addr"){print $4 }else if($4=="netmask"){print $3}}'`
mask=`ifconfig $if_name|awk -F"[: ]+" '$2=="inet"{if($3=="addr"){print $NF }else if($4=="netmask"){print $5}}'`
if [ -z $ip -o -z $mask ];then
    exit
fi
get_segment()
{
   echo $1 $2 |awk -F '[ .]+' 'BEGIN{OFS="."} END{print and($1,$5),and($2,$6),and($3,$7),and($4,$8)}'
}

segment=$(get_segment $ip $mask)
echo $segment
gw_segment=$(get_segment $pod_gw $mask)
if [ $segment == $gw_segment ];then
    echo $if_name
fi
done
```
### 判断同网段IP并输出网卡名称
```
#!/bin/bash
pod_gw='100.125.1.4'
interface=$(ip a|awk -F'[: ]' '$1~/[0-9]+/&&$3!~/lo/{print $3}')
for if_name in $interface
do
ip=`ifconfig $if_name|awk '$1=="inet"&&$3=="netmask"{print $2}'`
mask=`ifconfig $if_name|awk '$1=="inet"&&$3=="netmask"{print $4}'`
if [ -z $ip -o -z $mask ];then
    exit
fi
get_segment()
{
    local segment=""
    for i in `seq 4`
    do
        let "seg_part = $(echo $1 | cut -d '.' -f $i) & $(echo $2 | cut -d '.' -f $i)"
        if [ $i == 1 ]
        then
            segment="$seg_part"
        else
            segment="$segment.$seg_part"
        fi
    done
    echo "$segment"
}

dd=$(get_segment $ip $mask)
ff=$(get_segment $pod_gw $mask)
if [ $dd == $ff ];then
    echo $if_name
fi
done

```
### suse获取某网卡IP所在网段
`ifconfig eth0|grep Mask|awk -F '[ :]+' '{print $4,$8}'|awk -F '[ .]+' 'BEGIN{OFS="."} END{print and($1,$5),and($2,$6),and($3,$7),and($4,$8)}'`
### 计算IP地址所在的网段
```
#!/bin/bash
get_segment()  
{
for i in $1 $2
do
    local ip_judge=`echo $i|egrep -o '^((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)$'`
    if [ -z $ip_judge ];then
        echo "$i is an illegal ip address"
        exit 3
    fi
done
   echo $1 $2 |awk -F '[ .]+' 'BEGIN{OFS="."} END{print and($1,$5),and($2,$6),and($3,$7),and($4,$8)}'
}
get_segment $1 $2

```
### 获取eth0网卡的子网掩码（适用于SESE和CentOS）
`ifconfig eth0|awk -F"[: ]+" '$2=="inet"{if($3=="addr"){print $NF }else if($4=="netmask"){print $5}}'`
### 获取eth0网卡的IP地址（适用于SESE和CentOS）
`ifconfig eth0|awk -F"[: ]+" '$2=="inet"{if($3=="addr"){print $4 }else if($4=="netmask"){print $3}}'`