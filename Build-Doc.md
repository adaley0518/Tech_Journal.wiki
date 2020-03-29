Network build
* set gateway to 10.0.5.2, DNS to 10.0.5.5
* Will need 4 Ubuntu VM's, could use more depending on build
    * all connected to LAN 
    * each chunk has 2 disks
    * client will have web server
* Client Server: 10.0.5.90
* Master Server: 10.0.5.91
* Chunk 1 Server: 10.0.5.93
* Chuck 2 Server: 10.0.5.94
***
Master Server
* _apt-get install lizardfs-master_
* _cd /usr/share/doc/lizardfs-master/examples_
* _ls_ (check for config files)
* _cp mfsmaster.cfg /etc/lizardfs/mfsmaster.cfg_
* _cp mfsexports.cfg /etc/lizardfs/mfsexports.cfg_
* _cd ~_
* _cd /etc/lizardfs/_
    * add the following
 ![mfsexports config](https://user-images.githubusercontent.com/54746777/77838261-4ce2d080-7140-11ea-8a65-3763e2feabab.PNG)
* _cp /var/lib/lizardfs/metadata.mfs.empty /var/lib/lizardfs/metadata.mfs_
* _systemctl enable lizardfs=master_
* _service lizardfs-master start_
***
Client Server
* _apt-get install lizardfs-client_
* _vi /etc/hosts_
* _10.0.5.91 master-group14_
* _mkdir /mnt/lizardfs_
* _mfsmount /mnt/lizardfs_
* CGI installation
    * _apt-get install lizardfs-cgiserv_
    * _vi /etc/hosts_
    * _10.0.5.91 master-group14_
    * _systemctl enable lizardfs-cgiserv_
    * _service lizardfs-cgiserv start_
    * http://10.0.5.90:9425/mfs.cgi?masterhost=mfsmaster
***
Chunk Server
* _apt-get install lizardfs-chunkserver_
* _cd /usr/share/doc/lizardfs-chunkserver/examples_
* _ls_ (see cfg files)
* _cp mfshdd.cfg /etc/lizardfs/mfshhd.cfg_
* _cd ~_
* _cd /etc/lizardfs/_
* _vi mfshdd.cfg
![mfshhd file](https://user-images.githubusercontent.com/54746777/77838698-3b032c80-7144-11ea-8fd1-028f52377770.PNG)
* _vi mfschunkserver.cfg_ 

![chunkserver conf](https://user-images.githubusercontent.com/54746777/77838729-79005080-7144-11ea-8847-8de9b2fea334.PNG)
* _vi /etc/hosts/_
* _10.0.5.91 master-group14_
* _mkdir /mnt/disk1_
* _mkdir /mnt/disk2_
* _chown -R lizardfs:lizardfs /mnt/disk1_
* _chown -R lizardfs:lizardfs /mnt/disk2_
* _systemctl enable lizardfs-chunkserver_
* _service lizardfs-chunkserver start_