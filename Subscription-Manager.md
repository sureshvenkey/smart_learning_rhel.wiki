1. Configuring internet proxy details (proxy_hostname=85.254.112.20, proxy_port=8080)  
```
subscription-manager config  
subscription-manager config --server.proxy_hostname=85.254.112.20 --server.proxy_port=8080  
subscription-manager config  
```
2. To see the status of subscription.  
```
subscription-manager list  
[root@ip-172-31-34-220 yum.repos.d]# subscription-manager register --username=sureshvenkey --password=xxxxxxxxx  
Registering to: subscription.rhsm.redhat.com:443/subscription  
The system has been registered with ID: 3bc00519-9c2c-4a3a-bd25-d643f6818167  
The registered system name is: ip-172-31-34-220.ap-south-1.compute.internal  
```
[root@ip-172-31-34-220 yum.repos.d]# 
3. To see the list of subscriptions use, if we have multiple subscriptions multiple entries might be shown, each having uniq "**Pool ID**"
subscription-manager list --available


