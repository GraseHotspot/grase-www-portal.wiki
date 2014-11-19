# Ubuntu Server Installation

Step by step instructions for installing Ubuntu Server ready to install the hotspot.

Ubuntu 12.04 (LTS) is tested and currently supported. Debian 6 is also currently supported

1.  Boot off the Ubuntu Server CD
2.  Select your language and then select Install Ubuntu Server
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0001-150x150.png "server_0001")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0001.png)
3.  Select your location and keyboard following the prompts
4.  Allow the installer to detect your hardware
5.  As you have 2 network cards installed, it should ask you which one is the primary one.

    1.  If you know, then select it, otherwise select the first one
    2.  It will then attempt DHCP to setup the network card. If it fails then you need to select "Go Back" and try with the next network card.
    3.  You need to ensure the network cable is plugged in and the router is working
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0002-150x150.png "server_0002")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0002.png)
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0003-150x150.png "server_0003")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0003.png)

6.  When it asks for a hostname, choose something descriptive to your location. This hostname is used to identify the system for remote support so something other than hotspot would be good.
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0004-150x150.png "server_0004")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0004.png)
7.  It will then attempt to setup the clock, if it gets the wrong timezone, just select the correct one.
8.  Soon it will ask you about partitioning the disk.

    1.  Choose the first option to use guided partitioning and use the entire disk.
    2.  The confirm the changes it prompts to write to disk and watch as it formats the drives ready for the new install

9.  It will then start installing the base system. On a slower computer, now is a good time to go have a coffee break or something.
10.  Enter your name when asked for the new user account. This will be your local account, not the remote assistance account
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0005-150x150.png "server_0005")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0005.png)
11.  Choose a username for yourself
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0006-150x150.png "server_0006")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0006.png)
12.  Choose a secure password
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0007-150x150.png "server_0007")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0007.png)

    1.  Re-enter your password again when prompted

13.  Choose not to encrypt your home directory
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0008-150x150.png "server_0008")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0008.png)
14.  It will now setup the APT sources etc
15.  Select to automatically install security updates
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0009-150x150.png "server_0009")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0009.png)
16.  When it asks what software you want to install, choose LAMP Server and OpenSSH Server
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0010-150x150.png "server_0010")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0010.png)
17.  At this stage it will probably ask you to set a password for the MySQL root user. Do this and if it's different from your normal password, remember it as you will need it later
18.  Install GRUB to the Master Boot Record
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0011-150x150.png "server_0011")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0011.png)
19.  The install is now finished, eject the CD and reboot
20.  You should be presented with a login screen similar to the following
[![](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0012-150x150.png "server_0012")](http://grasehotspot.org/wp/wp-content/uploads/2011/04/server_0012.png)