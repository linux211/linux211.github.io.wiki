```
#!/bin/bash
cp  hosts common_hosts
com_inventory=common_hosts
ip_list=$(egrep -wo '((2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)\.){3}(2[0-4][0-9]|25[0-5]|[01]?[0-9][0-9]?)'  $com_inventory|sort -u)

for i in $ip_list
do
    if [ `egrep -c $i $com_inventory` -gt 1 ];then
	for j in `sed  -n "/$i\>[[:space:]]/="  $com_inventory|sed '$d'`
        do
	    sed -i "${j}s/^/#/" $com_inventory
	done
    fi
done

```
