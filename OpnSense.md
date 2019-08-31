[OpnSense](https://opnsense.org/) is an open-source firewall. The Configuration steps include:
* Step 1: assign interfaces so they are in order as they appear on the vSphere configuration. The goal is to get WAN as the first interface and LAN as the second.
    * Select 1 (allows to reassign interfaces)
    * Do NOT configure VLANs now
    * WAN interface change to em0
    * LAN interface change to em1
    * When prompted for an optional interface, enter
    * The interfaces should have successfully changed
* Step 2: set interface IP address
    * Select 2 (set interface IP address)
        * select 2 again for WAN interface
        * NO DHCP to configure WAN IPv4 address
        * enter address of 10.0.17.x, (x was assigned /24 octet)
        * 24 bit submask
        * WAN upstream gateway is 10.0.17.2
        * use gateway as IPv4 name server
        * NO IPv6, NO DHCP
        * Press <ENTER> to pass IPv6 configuration
        * NO to HTTP for the GUI
    