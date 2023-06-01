# Introduction
This topic describes how to set up a Samba standalone server providing:
* **Guest access** - a share that is accessible anonymously (_**Access without password**_).
* **Private Access** - a share that requires authentication against a local user database on the Samba host (**_Access with password_**).




### Latest Releases
As I'm writing this article, the current Stable Release is: Samba 4.18.3 ([Release Notes](https://www.samba.org/samba/history/samba-4.18.3.html)) 




Samba Local File-Sharing with Samba

Prerequisites




### Setting up an Anonymous Read-Only Samba Server
[global]  
workgroup = DOCS  
netbios name = DOCS_SRV  
security = user  
guest account = nobody # default value  
map to guest = Bad user  
log file = /var/log/samba/%m  
log level = 1  
server role = standalone server


_This share allows anonymous (guest) access without authentication! _   
[guest]  
comment = Documentation Samba Server  
path = /srv/samba/guest/  
read only = no  
guest ok = yes
guest only = yes  

Another example:  
[share]  
comment = Ubuntu File Server Share  
path = /srv/samba/share  
browsable = yes  
guest ok = yes  
read only = no  
create mask = 0755  


Creating a Basic authenticated access 
[private]  
path = /srv/samba/private/  
read only = no  
inherit permissions = yes  
valid users = @demoGroup  
unix password sync = yes  


        
