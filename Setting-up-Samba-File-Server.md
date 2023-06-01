````# Introduction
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

[data]
comment = Documentation Samba Server
path = /export
read only = yes
guest ok = yes
