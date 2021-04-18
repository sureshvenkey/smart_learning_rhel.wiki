* Config Internet Proxy (subscription-manager config)  
* Check Subscription Status (subscription-manager status; subscription-manager list)  
* Register System (subscription-manager register)  
* List and Attach to the Subscription by mentioning the pool id (subscription-manager list --available; subscription-manager attach --pool=<POOLID>) 
* List and enable the repo for update (subscription-manager repo --list; subscription-manager repo --enable=<REPONAME>) 

## 1. Configuring internet proxy details (proxy_hostname=10.10.11.127, proxy_port=8080)  
```
[root@ip-172-31-34-220 ~]# subscription-manager config  
[root@ip-172-31-34-220 ~]# subscription-manager config --server.proxy_hostname=10.10.11.127--server.proxy_port=8080  
[root@ip-172-31-34-220 ~]# subscription-manager config  
```
## 2. To see the status of the subscription. If already subscribed it will show as **"Subscribed"** or **"Unknown"** 

**Subscribed System will look like below**
```
[root@ip-172-31-34-220 ~]# subscription-manager list
+-------------------------------------------+
    Installed Product Status
+-------------------------------------------+
Product Name:   Red Hat Enterprise Linux for x86_64
Product ID:     479
Version:        8.3
Arch:           x86_64
Status:         Subscribed
Status Details:
Starts:         04/18/2021
Ends:           04/18/2022
[root@ip-172-31-34-220 ~]# subscription-manager status
+-------------------------------------------+
   System Status Details
+-------------------------------------------+
Overall Status: Current

System Purpose Status: Matched
```
**Unsubscribed System will look like**
```
[root@ip-172-31-34-220 ~]# subscription-manager status
+-------------------------------------------+
   System Status Details
+-------------------------------------------+
Overall Status: Unknown

System Purpose Status: Unknown

[root@ip-172-31-34-220 ~]# subscription-manager list
+-------------------------------------------+
    Installed Product Status
+-------------------------------------------+
Product Name:   Red Hat Enterprise Linux for x86_64
Product ID:     479
Version:        8.3
Arch:           x86_64
Status:         Unknown
Status Details:
Starts:
Ends:

[root@ip-172-31-34-220 ~]#
```
**To Register use below command**
```
[root@ip-172-31-34-220 yum.repos.d]# subscription-manager register --username=sureshvenkey --password=xxxxxxxxx  
Registering to: subscription.rhsm.redhat.com:443/subscription  
The system has been registered with ID: 3bc00519-9c2c-4a3a-bd25-d643f6818167  
The registered system name is: ip-172-31-34-220.ap-south-1.compute.internal  
[root@ip-172-31-34-220 yum.repos.d]# 
```
## Optional Step:  To view the types of service-level available for our subscriptions. If we don't have any subscriptions we can see only "Self-Support" in **"subscription-manager service-level --list"** command
```
[root@ip-172-31-34-220 ~]# subscription-manager service-level --list
subscription-manager service-level --list
+-------------------------------------------+
          Available Service Levels
+-------------------------------------------+
Standard
None
Premium
Self-Support
[root@ip-172-31-34-220 ~]#
```

If you still don't have any subscription purchased you can use still use RHEL for personal use by setting the service-level to **Self-Support** and use the **Red Hat Developer Subscription for Individuals** subscription

```
[root@ip-172-31-34-220 ~]# subscription-manager service-level --list
+-------------------------------------------+
           Available Service Levels
+-------------------------------------------+
Self-Support
[root@ip-172-31-34-220 ~]# subscription-manager service-level --set=Self-Support
service_level_agreement set to "Self-Support".
[root@ip-172-31-34-220 ~]# subscription-manager service-level --show
Current service level: Self-Support
[root@ip-172-31-34-220 ~]# subscription-manager list --available
+-------------------------------------------+
    Available Subscriptions
+-------------------------------------------+
Subscription Name:   Red Hat Developer Subscription for Individuals
Provides:            dotNET on RHEL Beta (for RHEL Server)
                     Red Hat CodeReady Linux Builder for x86_64
                     Red Hat Enterprise Linux for SAP HANA for x86_64
                     Red Hat Ansible Engine
                     RHEL for SAP HANA - Update Services for SAP Solutions
                     Red Hat Enterprise Linux Scalable File System (for RHEL Server) - Extended Update Support
                     RHEL for SAP HANA - Extended Update Support
                     Red Hat Container Images Beta
                     Red Hat Ansible Automation Platform
                     Red Hat Enterprise Linux Atomic Host Beta
                     Red Hat Container Images
                     Red Hat Enterprise Linux Load Balancer (for RHEL Server)
                     Red Hat Container Development Kit
                     Red Hat Beta
                     Red Hat EUCJP Support (for RHEL Server) - Extended Update Support
                     RHEL for SAP (for IBM Power LE) - Update Services for SAP Solutions
                     Red Hat Enterprise Linux High Availability for x86_64
                     MRG Realtime
                     Red Hat Enterprise Linux Load Balancer (for RHEL Server) - Extended Update Support
                     dotNET on RHEL (for RHEL Server)
                     Red Hat CodeReady Linux Builder for x86_64 - Extended Update Support
                     Red Hat Enterprise Linux High Availability - Update Services for SAP Solutions
                     Red Hat Enterprise Linux Resilient Storage for x86_64 - Extended Update Support
                     Red Hat Enterprise Linux High Availability for x86_64 - Extended Update Support
                     Oracle Java (for RHEL Server)
                     Red Hat Enterprise Linux Resilient Storage for x86_64
                     Red Hat Enterprise Linux Server - Update Services for SAP Solutions
                     Red Hat Software Collections (for RHEL Server)
                     Red Hat Enterprise Linux for ARM 64
                     Red Hat Enterprise Linux High Performance Networking (for RHEL Server)
                     Red Hat Enterprise Linux Scalable File System (for RHEL Server)
                     Red Hat Enterprise Linux for Real Time
                     Red Hat Enterprise Linux High Performance Networking (for RHEL Server) - Extended Update Support
                     RHEL for SAP - Update Services for SAP Solutions
                     Oracle Java (for RHEL Server) - Extended Update Support
                     Red Hat Enterprise Linux Atomic Host
                     Red Hat CodeReady Linux Builder for ARM 64
                     Red Hat Developer Tools (for RHEL Server)
                     Red Hat Software Collections Beta (for RHEL Server)
                     Red Hat Enterprise Linux Server
                     Red Hat Enterprise Linux for SAP Applications for x86_64
                     Red Hat Developer Tools Beta (for RHEL Server)
                     Red Hat Enterprise Linux for x86_64
                     Red Hat Enterprise Linux for x86_64 - Extended Update Support
                     RHEL for SAP - Extended Update Support
                     Red Hat Developer Toolset (for RHEL Server)
                     Red Hat Enterprise Linux High Performance Networking (for RHEL Compute Node)
                     Red Hat S-JIS Support (for RHEL Server) - Extended Update Support
SKU:                 RH00798
Contract:
Pool ID:             8a85f99c78d767f10178e36f3c0b6aa2
Provides Management: No
Available:           16
Suggested:           1
Service Type:
Roles:
Service Level:       Self-Support
Usage:
Add-ons:
Subscription Type:   Standard
Starts:              04/18/2021
Ends:                04/18/2022
Entitlement Type:    Physical

[root@ip-172-31-34-220 ~]#
```

## 3. To see the list of subscriptions use, if we have multiple subscriptions multiple entries might be shown, each having uniq "**Pool ID**"
```
subscription-manager list --available
root@kerneltalks # subscription-manager list --available
+-------------------------------------------+
Available Subscriptions
+-------------------------------------------+
_**Subscription Name: Red Hat Enterprise Linux for Virtual Datacenters, Standard**_
Provides: Red Hat Beta
Red Hat Software Collections (for RHEL Server)
Red Hat Enterprise Linux Atomic Host Beta
Oracle Java (for RHEL Server)
Red Hat Enterprise Linux Server
dotNET on RHEL (for RHEL Server)
Red Hat Enterprise Linux Atomic Host
Red Hat Software Collections Beta (for RHEL Server)
Red Hat Developer Tools Beta (for RHEL Server)
Red Hat Developer Toolset (for RHEL Server)
Red Hat Developer Tools (for RHEL Server)
SKU: RH00050
Contract: xxxxxxxx
_**Pool ID: 8a85f98c6011059f0160110a2ae6000f**_
Provides Management: Yes
Available: Unlimited
Suggested: 0
_**Service Level: Standard**_
_**Service Type: L1-L3**_
Subscription Type: Stackable (Temporary)
Ends: 12/01/2018
System Type: Virtual
```
## 4. If you know the actual subscription name, then you can attach it to the subscription by mentioning the **Pool ID** or you may specify the **--auto** to automatically detect appropriate subscription.
```
# subscription-manager attach --pool=8a85f98c6011059f0160110a2ae6000f
Successfully attached a subscription for: Red Hat Enterprise Linux for Virtual Datacenters, Standard
# subscription-manager attach --auto
Installed Product Current Status:
Product Name: Red Hat Enterprise Linux Server
Status: Subscribed
```
## 5. list all repos available in the attached subscription and Enable the reqired repo
```
# subscription-manager repos --list
# subscription-manager repos --enable rhel-6-server-rhv-4-agent-beta-debug-rpms
Repository 'rhel-6-server-rhv-4-agent-beta-debug-rpms' is enabled for this system.
```

## Optional Important Step: To update to a particular release by mentioning the release
```
[root@ip-172-31-34-220 ~]# subscription-manager release --list
+-------------------------------------------+
          Available Releases
+-------------------------------------------+
8
8.0
8.1
8.2
8.3
[root@ip-172-31-34-220 ~]# subscription-manager release --set=8.3
[root@ip-172-31-34-220 ~]# subscription-manager release status                    (To view the current set release)
```
