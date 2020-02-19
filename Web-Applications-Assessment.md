VM Setup
***
* centOS 7 minimal machines, 10 GB, single file
* Network Adapter: Bridged
* clone VM if needed
* Name 1: Web Server
* Name 2: CA

Apache and HTTPD
***
Web Server
* dhclient
* ip addr
* yum -y install httpd
* firewall-cmd --permanent --add-port=80/tcp
* firewall-cmd --reload
* firewall-cmd --query-port=80/tcp
* systemctl start httpd
* verify apache works http://IP

HTML Page Creation
***
Web Server
* cd /var/www/html
* vi index.html
* html code
~~~
<html>
<head><strong> Amber's Webpage </strong>
<title> SEC260 Assesment </title>
</head>
<br />
<br />
<body> 
Assessment webpage, hopefully I pass! 
</body>
</html>
~~~
