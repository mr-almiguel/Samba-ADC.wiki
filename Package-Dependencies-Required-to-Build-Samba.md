     Package Dependencies Required to Build Samba

2- ########################Installing Samba#####################
      Now you have to make a decision whether you want to install samba from package or you want to compile yourself.
      In this example we are going to build samba from source 


      2a) - Package Dependencies Required to Build Samba - Debian / Ubuntu
      To build samba from source we need to install to following dependencies on our Debian 11 system:
        
      Let's first update our repository by issuing the following command
        # sudo apt update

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

    
     ###########################Red Hat Enterprise Linux 8 / CentOS 8 / Rocky Linux 8/9####################################
Disclaimer: Most part of this document were adopted from the samba wiki and my personal experience, Test were performed on a Rocky Linux 8.6 and 9. Package requirement may change depending on the version you use, please refer to your distro documentation for additional information along with the samba wiki. 


      # yum install docbook-style-xsl gcc gdb gnutls-devel gpgme-devel jansson-devel \
      keyutils-libs-devel krb5-workstation libacl-devel libaio-devel \
      libarchive-devel libattr-devel libblkid-devel libtasn1 libtasn1-tools \
      libxml2-devel libxslt lmdb-devel openldap-devel pam-devel perl \
      perl-ExtUtils-MakeMaker perl-Parse-Yapp popt-devel python3-cryptography \
      python3-dns python3-gpg python3-devel readline-devel rpcgen systemd-devel \
      tar zlib-devel flex bison dbus-devel python3-pyasn1 python3-markdown json-devel \
      perl-JSON nfs4-acl-tools libtirpc-devel libtirpc e2fsprogs-devel python3-devel pkgconfig git glusterfs.x86_64 glusterfs-api.x86_64

       NB: To install all required packages, you must enable the following repositories:
          Red Hat Enterprise Linux 8: 
          1. Base
          2. AppStream
          3. CodeReady Linux Builder
          4. EPEL

           CentOS 8/ Rocky Linux 8:
           1. Base
           2. AppStream
           3. PowerTools - crb for Rocky Linux 9 and above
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
          # wget https://download.samba.org/pub/samba/stable/samba-4.19.0.tar.gz

          After the download is finished extract the content by enter the following command:
          # tar xzfv samba-4.19.0.tar.gz

          Browse into the folder by entering the following command:
          # cd samba-4.19.0

          # Now execute the following command 
          ./configure --enable-debug --enable-selftest --with-ads --with-systemd --with-winbind --enable-fhs --enable-cups --sbindir=/sbin/ --sysconfdir=/etc/ --mandir=/usr/share/man/ --localstatedir=/var --prefix=/usr

          If there is no error is you should get the following message:
           'configure' finished successfully (1m15.961s)

          If so you may proceed with the following command:

          # make

          if the make command finishes successfully, the message similar to the below will be displayed:
          Waf: Leaving directory `/home/downloads/samba-4.19.0/bin/default'
          'build' finished successfully (18m48.818s)


           If so please proceed with the following command
          # make install 

          2c ) - The AD provisioning requires root permissions to create files and set permissions.

          If no error is displayed, you may proceed with the following command:
          # samba-tool domain provision --use-rfc2307 --interactive

          # when prompt provide the required information