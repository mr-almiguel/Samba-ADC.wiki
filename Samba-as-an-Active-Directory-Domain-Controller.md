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


 2- ########################Installing Samba#####################
      Now you have to make a decision whether you want to install samba from package or you want to compile yourself.
      In this example we are going to build samba from source 


      2a) - Package Dependencies Required to Build Samba - Debian / Ubuntu
      To build samba from source we need to install to following dependencies on our Debian 11 system:
        
      Let's first update our repository by issuing the following command
        # sudo apt update

     Package Dependencies Required to Build Samba
 
      ################################Debian / Ubuntu##############################################
        
         # sudo apt-get install acl attr autoconf bind9utils bison build-essential \
          debhelper dnsutils docbook-xml docbook-xsl flex gdb libjansson-dev krb5-user \
          libacl1-dev libaio-dev libarchive-dev libattr1-dev libblkid-dev libbsd-dev \
          libcap-dev libcups2-dev libgnutls28-dev libgpgme-dev libjson-perl python3-iso8601 \
          libldap2-dev libncurses5-dev libpam0g-dev libparse-yapp-perl python3-dbus \
          libpopt-dev libreadline-dev nettle-dev perl perl-modules-5.32 pkg-config \
          python3-all-dev python3-cryptography python3-dbg python-dev-is-python3 \
          python3-dnspython python3-gpg python3-gpg python3-markdown libtasn1-bin \
          python3-dev xsltproc zlib1g-dev liblmdb-dev lmdb-utils  libdbus-1-dev python3-pyasn1 -y

    
     ###########################Red Hat Enterprise Linux 8 / CentOS 8 / Rocky Linux 8####################################

      # yum install docbook-style-xsl gcc gdb gnutls-devel gpgme-devel jansson-devel \
      keyutils-libs-devel krb5-workstation libacl-devel libaio-devel \
      libarchive-devel libattr-devel libblkid-devel libtasn1 libtasn1-tools \
      libxml2-devel libxslt lmdb-devel openldap-devel pam-devel perl \
      perl-ExtUtils-MakeMaker perl-Parse-Yapp popt-devel python3-cryptography \
      python3-dns python3-gpg python36-devel readline-devel rpcgen systemd-devel \
      tar zlib-devel flex bison dbus-devel python3-pyasn1 python3-markdown json-devel perl-JSON 

       NB: To install all required packages, you must enable the following repositories:
          Red Hat Enterprise Linux 8: 
          1. Base
          2. AppStream
          3. CodeReady Linux Builder
          4. EPEL

           CentOS 8:
           1. Base
           2. AppStream
           3. PowerTools
           4. EPEL
          

          NB: Additional steps for Red Hat based Distros: Enabling PowerTools Repository on Rocky Linux 8
          Step 1: Enable PowerTools repository
          $ sudo dnf install dnf-plugins-core

          Step 2: Enable EPEL repository
          $ sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

          You can confirm that EPEL is installed by running the command:
          rpm -qi epel-release

          Step 3: Enable PowerTools repository
          $ sudo dnf config-manager --set-enabled powertools

          To verify that PowerTools has been enabled, check the list of enabled repositories.
          $ sudo dnf repolist
          
          sudo dnf repolist | grep -i powertools


          ############################Optional - My own preference on Debian/Ubuntu##################################
          apt install bind9 bind9utils vim locate firewalld dnsutils net-tools wget curl ntp isc-dhcp-server ntpdate bzip2 -y

          2b ) - Now download your preferred version of samba - in this case we are going to download the latest version 4.15.1
          # wget https://download.samba.org/pub/samba/stable/samba-4.17.0.tar.gz

          After the download is finished extract the content by enter the following command:
          # tar xzfv samba-4.17.0.tar.gz

          Browse into the folder by entering the following command:
          # cd samba-4.17.0

          # Now execute the following command 
          ./configure --enable-debug --enable-selftest --with-ads --with-systemd --with-winbind --enable-fhs --enable-cups --sbindir=/sbin/ --sysconfdir=/etc/ --mandir=/usr/share/man/ --localstatedir=/var --prefix=/usr

          If there is no error is you should get the following message:
           'configure' finished successfully (1m15.961s)

          If so you may proceed with the following command:

          # make

          if the make command finishes successfully, the message similar to the below will be displayed:
          Waf: Leaving directory `/home/downloads/samba-4.15.1/bin/default'
          'build' finished successfully (18m48.818s)


           If so please proceed with the following command
          # make install 

          2c ) - The AD provisioning requires root permissions to create files and set permissions.

          If no error is displayed, you may proceed with the following command:
          # samba-tool domain provision --use-rfc2307 --interactive

          # when prompt provide the required information