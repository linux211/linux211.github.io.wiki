#############################################################
#  该配置文件用于初始化安装数据，包括ha配置信息
#############################################################

##用户信息
serviceUser=onframework
serviceGroup=onframework

##数据库信息
dbRole=onframework
dbName=console
```
##ha配置信息
deployMode=1
haMode=2
nodeName={{ansible_hostname}}
localIP={{ansible_default_ipv4.address}}
localMask={{ansible_default_ipv4.netmask}}
localGateWay={{ansible_default_ipv4.gateway}}
floatIP={{silvan_lb_float_ip}}
remoteNodeName={% if hostvars[play_hosts.0].inventory_hostname  == inventory_hostname %}{{hostvars[play_hosts.1].ansible_hostname}}{% else %}{{hostvars[play_hosts.0].ansible_hostname}}{% endif %} 
remoteIp={% if hostvars[play_hosts.0].inventory_hostname  == inventory_hostname %}{{hostvars[play_hosts.1].ansible_default_ipv4.address}}{% else %}{{hostvars[play_hosts.0].ansible_default_ipv4.address}}{% endif %} 
haArbitrationIP={{ansible_default_ipv4.gateway}}
itfName={{ansible_default_ipv4.interface}}
```



```
HAMode 
double 

NodeName                                 HostName                                 HAVersion                StartTime                HAActive             HAAllResOK           HARunPhase          
I-APIGW-NGXS02                           I-APIGW-NGXS02                           V100R001C01              2017-10-13 17:43:07      standby              abnormal             Deactived           
I-APIGW-NGXS01                           I-APIGW-NGXS01                           V100R001C01              2017-10-13 17:45:38      active               normal               Actived             

NodeName                                 ResName                                  ResStatus                ResHAStatus              ResType             
I-APIGW-NGXS02                           exfloatip                                Stopping                 Normal                   Single_active       
I-APIGW-NGXS02                           nginx                                    Stopping                 Exception                Single_active       
I-APIGW-NGXS01                           exfloatip                                Normal                   Normal                   Single_active       
I-APIGW-NGXS01                           nginx                                    Normal                   Normal                   Single_active     
```


```
HAMode 
double 

NodeName                                 HostName                                 HAVersion                StartTime                HAActive             HAAllResOK           HARunPhase          
I-APIGW-NGXS01                           I-APIGW-NGXS01                           V100R001C01              2017-10-13 17:45:38      active               normal               Actived             
I-APIGW-NGXS02                           I-APIGW-NGXS02                           V100R001C01              2017-10-13 17:43:07      standby              abnormal             Deactived           

NodeName                                 ResName                                  ResStatus                ResHAStatus              ResType             
I-APIGW-NGXS01                           exfloatip                                Normal                   Normal                   Single_active       
I-APIGW-NGXS01                           nginx                                    Normal                   Normal                   Single_active       
I-APIGW-NGXS02                           exfloatip                                Abnormal                 Normal                   Single_active       
I-APIGW-NGXS02                           nginx                                    Abnormal                 Exception                Single_active   
```