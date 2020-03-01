Lab 5: This lab is to introduce Automation with Linux using Ansible. It will consist of 4 environments. 1 Ubuntu (controller02-amber), 2 Centos 7 (ansible01-amber, ansible02-amber) and 1 Windows Server (mgmt01-amber). At the end of the lab, it will include Windows as well in our playbook. 
***
Step 1: Set up network for controller, ansible 1, and ansible 2
    * network adapter to LAN
    * controller IP: 10.0.5.90
        * use netplan and hostnamectl
~~~
network:
    ethernets:
        ens160:
            dhcp4: no
            addresses: {10.0.5.90/24]
            gateway4: 10.0.5.2
            nameservers:
                addresses: [10.0.5.5]
                search:
                - amber.local
    version: 2
~~~
        * [Lab 3](https://github.com/adaley0518/Tech_Journal/wiki/Lab-3%3A-Docker) for Ubuntu configuration if needed
    * ansible01 IP: 10.0.5.91/24
    * ansible02 IP: 10.0.5.92/24
        * use nmtui for network configuration
    * create sudo user for _you_ and _deployer_
    * on mgmt01 add DNS A and PTR records
***
Step 2: Install Ansible on controller
    * sudo apt-add-repository ppa:ansible/ansible
    * sudo apt-get update
    * sudo apt-get install sshpass ansible -y
    * sudo apt-get install python-pip python-setuptools -y
    * sudo pip install wheel pywinrm pywinrm[kerberos]
* check for installation
    * ansible --version 
    * should show 2.9.4