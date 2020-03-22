I thought I would write up the steps on how to shutdown a Netgear ReadyNAS as they are quite involved.  For completeness I include how to perform start up too, although that is very trivial.

The solution to remotely shutting down a Netgear ReadyNAS is to use *ssh* to connect to the NAS using a trusted session encrypted using public / private key pair.  As explained on the [ssh-keygen](https://www.ssh.com/ssh/keygen) web page, the SSH protocol uses public key cryptography for authenticating hosts and users. The authentication keys, called SSH keys, are created using the [ssh-keygen](https://www.ssh.com/ssh/keygen) program.  

The steps to set up remote shutdown are as follows:

Step 1.
Start a root bash session inside the docker container which hosts home assistant. If you do not know the name of the docker container, use 
``
docker ps* 
``
to find it.

``
docker exec -it homeassistant sudo bash
``

Step 2.
Generate a new public / private key pair WITHOUT a passphrase using 
``
ssh-keygen
``  
You should see messages such as 

``
Your identification has been saved in /root/.ssh/id_rsa.
``

``
Your public key has been saved in /root/.ssh/id_rsa.pub.
``

Copy the public key somewhere accessible for the next step

Step 3.
Connect to your ReadyNas admin page from your HA machine.  
6.	On the System tab, select Settings.  
7.	On the Accounts tab, click on the admin user and you should see a Settings drop-down.  Click settings.  On the ssh 
8.	
Imported id_rsa.pub into admin user profile on ReadyNas and turned off RSync Only
ssh root@192.168.0.11 rnutil rn_shutdown

wake_on_lan:
shell_command:
  nas710_shutdown: ssh root@192.168.0.11 rnutil rn_shutdown

wake_on_lan_nas710:
  alias: 'Wake on LAN: NAS710'
  sequence:
  - data:
      mac: B0:7F:B9:44:FF:DA
    service: wake_on_lan.send_magic_packet
shutdown_nas710:
  alias: 'Shutdown: NAS710'
  sequence:
  - service: shell_command.nas710_shutdown

