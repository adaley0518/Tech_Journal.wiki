* 8/26/19 Lab 1. The goal for this lab is to configure our own [[OpnSense]] [[firewall]] that separates my student local area network from the class and configures a single Windows 10 workstation to communicate with the internet. In this lab, we created our network through vSphere with OpnSense firewall (fw01-sys255-amber.daley) and a windows 10 server (wks01f-sys255-amber.daley). The firewall will connect the LAN (my network) and WAN (the class) networks to vShpere. After configuring Opnsense firewall, we need to connect windows 10 to the internet. First, connect the console to the LAN network. After loading up windows 10 console, we have to set up the network configuration in the Internet Protocol Version 4 (TCP.IPv4) Properties. Once that was complete, we used Opnsense Gui Configuration (in Opnsense) to connect the windows 10 server to the internet using the firewall.

[[Lab Configuration]]
***
Items to research!
* [[Internet Protocol Version 4]]
* [[Default Gateway]]
* [[Firewall]]