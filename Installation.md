### Installing Ansible
* sudo apt install ansible sshpass python3-paramiko
* annsible --version (will check if installed)

### Preparing Automation
* navigate to /etc/sudoers.d and copy the following

![image](https://user-images.githubusercontent.com/70924561/111553122-18559380-875a-11eb-83a1-6ac2df6e95bc.png)

* You should create the user "deployer" on all systems
* All the systems you will be deploying will need to be added to the key share
