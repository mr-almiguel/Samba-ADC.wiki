This section describes how to set up Samba as an Active Directory Domain Controller

---------------------------------Prerequisites--------------------------------------
1. An installed version of Debian (in this case we are going to install it on Debian 11)
2. root permission
3. Internet access to download the packages


----------------------------------Starting the process-------------------------------
Files we are going to edit: 
 1. /etc/hosts
 2. /etc/resolv.conf
 3.  /etc/hostname
 4. /etc/network/interfaces

1. ########################Preparing the host#####################
  Note: All the action we are going to perform in this step requires sudo privileges, so please make sure you have such privilege.

a) - With sudo privileges edit the /etc/hostname file and give a name for your AD DC, or open a command line and execute the following command # hostnamectl set-hostname "your AD DC"
    the hostname file should look like this:
    SambaDC1

 b) -  Use a static IP address on the DC, by editing the /etc/network/interfaces file
      The interfaces file should have the following content: 

      # This file describes the network interfaces available on your system
      # and how to activate them. For more information, see interfaces(5).

      source /etc/network/interfaces.d/*

      # The loopback network interface
      auto lo
      iface lo inet loopback

      # The primary network interface
      allow-hotplug enp0s3
      iface enp0s3 inet static

       address 192.168.1.200
       netmask 255.255.255.0
       gateway 192.168.1.1
       dns-domain example.com
       dns-search example.com
       dns-nameservers 1.1.1.1 8.8.8.8

  c) - Now edit the /etc/hosts file, and select a DNS domain for your AD forest. after this step the hosts file should look like this:

       127.0.0.1          localhost
       192.168.1.200      sambadc1.example.com      sambadc1

  d) - Execute the following command # unlink /etc/resolv.conf, then edit the /etc/resolv.conf, add the following content:
  
       nameserver 192.168.1.1
       domain example.com
       search example.com

    *save the file the and exit, now execute the following comamnd # chattr +i /etc/resolv.conf


  e) - lastly remove an existing /etc/krb5.conf file:
      # rm /etc/krb5.conf


 