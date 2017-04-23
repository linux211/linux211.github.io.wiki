
获取系统磁盘名称：
` parted -l 2>/dev/null |egrep -o  '/dev/[a-z]{3,4}\b'`

获取磁盘分区：
`parted /dev/sdd print 2>/dev/null|egrep '^[[:space:]]?[1-9][0-9]?'`
