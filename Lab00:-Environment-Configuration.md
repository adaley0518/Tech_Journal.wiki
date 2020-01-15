Lab00 01/13/2020: Routing and Windows, this lab is using information for my past class to build a simple network to be used in the future of the course. My teacher has provided the environments for us through vcenter. The environments consist of a firewall with a pfsense virtual router(fw01), windows 10 (wks01), server core (ad01), and Server 2019 with GUI (mgmt01).

Start with fw01 Configuration:

* before starting the environment make sure Network Adapter 1 is WAN network and Network Adapter 2 is LAN network
* have your own IP, in this case, mine is 10.0.17.13/24
* Now for the OS Configuration:
    * click 1 to assign interfaces to make em0 the WAN network and em1 the LAN network
    * click 2 to set the network interfaces, press 1 or 2 depending on the WAN or LAN
        * WAN interface will be your assigned IP
        * LAN interface will be set to 10.0.5.2/24
        * Your WAN upstream gateway address is 10.0.17.2
        * Not using IPv6 on WAN or LAN
        * Not using a firewall for DHCP on the LAN
        * Do not revert http
    * when done WAN should read: em0 --> 'assigned IP/24'
    * when done LAN should read: em1 --> '10.0.5.2/24'
