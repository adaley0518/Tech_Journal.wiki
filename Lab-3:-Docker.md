Lab 3: Docker. This lab was done with Ubuntu 18.04 cloud server. The following information will be about learning how to configure and use Ubuntu. Also, we will be learning different commands and ways to use docker. 

Network Configuration with Netplan
* First, figure out the name of the network interface to configure
    * ip a (in my case ens160)
* Next, find the file that you will need to use to configure, it can vary
    * ls /etc/netplan/ (the file I had is 50-cloud-init.yaml)
* Now open the configuration file and update the configuration
    * sudo vi /etc/netplan/50-cloud-init.yaml
    * the configurations follow:

network:
    Version: 2
    ethernets:
        ens160:
            dhcp4: false
            addressess:
                - 10.0.5.12/24
            gateway4: 10.0.5.2
            nameservers:
                addressess: [10.0.5.5]

    * save file and exit
* test configuration, accept changes
    * sudo netplan try
* apply configuration
    * sudo netplan apply
* Restart network service
    * sudo systemctl restart network-manager
    * sudo systemctl restart system-networkd
* Verify IP address
    * ip a

Change Host Name
* Change hostname using hostnamectl
    * sudo hostnamectl set-hostname docker01-amber
* Edit the  /etc/hosts file
    * sudo vi /etc/hosts
    * change hostname to new one (keep localhost)
* edit the cloud.cfg file
    * check if the package is installed
        * ls -l /etc/cloud/cloud.cfg
    * if installed will need to change info in the file
        * sudo vi /etc/cloud/cloud.cfg 
        * search for 'preserve_hostname' and change value to 'true'
* Verify the hostname has changed
    * hostnamectl 
        * static hostname: docker01-amber (the host name of your choosing)

Named Sudo User

* 

After all configurations, a reminder to add the system to DNS with A and PTR records. 
 
