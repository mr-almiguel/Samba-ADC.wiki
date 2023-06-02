Welcome to the Samba wiki by **Adilson Miguel**.

This guide helps you to compile a particular [Samba](https://www.samba.org/) version from source which includes smbclient. This may be necessary if the provided version of your OS can not connect to a file server, in particular to older non Microsoft file servers serving SMB only with NT1.

The guide has been tested, is at it is and comes without any warranty.

## **Brief Introduction about Samba.**
Samba is the standard Windows interoperability suite of programs for Linux and Unix.

Samba is [Free Software](https://www.gnu.org/philosophy/free-sw.html) licensed under the [GNU General Public License](https://www.samba.org/samba/docs/GPL.html), the Samba project is a member of the [Software Freedom Conservancy](https://www.sfconservancy.org/).

[Samba](https://www.samba.org/) is an [Open Source](http://www.opensource.org/) / [Free Software](https://www.gnu.org/philosophy/free-sw.html) suite that has, [since 1992](https://www.samba.org/samba/docs/10years.html), provided file and print services to all manner of SMB/CIFS clients, including the numerous versions of Microsoft Windows operating systems. Samba is freely available under the [GNU General Public License](https://www.samba.org/samba/docs/GPL.html).



Prerequisites








Since [1992](https://www.samba.org/samba/docs/10years.html), Samba has provided secure, stable and fast file and print services for all clients using the SMB/CIFS protocol, such as all versions of DOS and Windows, OS/2, Linux and many others.

Samba is an important component to seamlessly integrate Linux/Unix Servers and Desktops into Active Directory environments. It can function both as a domain controller or as a regular domain member.


Here I explain how to set up samba to act as:
1. - Samba AD
1. - Samba File Server
1. - Samba Domain Member




