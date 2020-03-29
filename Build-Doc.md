Master Server
* _apt-get install lizardfs-master_
* _cd /usr/share/doc/lizardfs-master/examples_
* _ls_ (check for config files)
* _cp mfsmaster.cfg /etc/lizardfs/mfsmaster.cfg_
* _cp mfsexports.cfg /etc/lizardfs/mfsexports.cfg_
    * add the following
 ![mfsexports config](https://user-images.githubusercontent.com/54746777/77838261-4ce2d080-7140-11ea-8a65-3763e2feabab.PNG)
* _cp /var/lib/lizardfs/metadata.mfs.empty /var/lib/lizardfs/metadata.mfs_
* _systemctl enable lizardfs=master_
* _service lizardfs-master start_
***
Client Server


