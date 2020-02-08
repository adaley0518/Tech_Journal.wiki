Lab 2: CentOS 8. This lab is to help us get an understanding that there will be new OS's and is beneficial to learn about them. In our career, there are going to be constantly new technology we will have to use and understand. This one is about CentOS 8.

Network Configuration
* use nmtui to set up network configuration
    * IP: 10.0.5.123/24
    * Gateway: 10.0.5.2
    * DNS: 10.0.5.5
    * Domain: amber.local
    * Hostname: test-amber
* restart system
    * systemctl restart NetworkManager.service
*ip addr to check if IP changed, if not reboot

Changing IP Addresses with nmcli
* 
