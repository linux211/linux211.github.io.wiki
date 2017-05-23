正则表达式匹配ip：`((2[0-4]\d|25[0-5]|[01]?\d\d?)\.){3}(2[0-4]\d|25[0-5]|[01]?\d\d?)`  
`((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)`

`ip a show eth0|egrep -o '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)/' `

```
obtain_ip=`ip a show eth0|egrep -o '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)/' `
ip_addr=${obtain_ip%/*}
echo $ip_addr
```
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
#!/binsh
ip="192.168.12.23"
echo "ip is $ip"
mask="255.255.0.0"
echo "mask is $mask"
aa()
{
    local cc=""
    for i in 1 2 3 4
    do
        let "aa = $(echo $1 | cut -d '.' -f $i) & $(echo $2 | cut -d '.' -f $i)"
        if [ -n "$cc" ]
        then
            cc="$cc.$aa"
        else
            cc="$aa"
        fi
    done
    echo "$cc"
}
dd=$(aa $ip $mask)
echo "dd $dd"
```