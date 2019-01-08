### 1. Update aptitude and check NVIdia drivers
1. From the Ubuntu login splash screen, press ``Ctrl`` + ``Alt`` + ``F3`` to open a command line
2. Login as "root" (usual admin password)
3. Run the following command: ``aptitude update ; aptitude upgrade -y``
4. ``cd /home/lab/Downloads/
ls -l``
5. If you do not see the *correct* NVidia drivers in the Downlaods folder, you will need to download them from the [NVidia website](https://www.nvidia.com/Download/index.aspx?lang=en-us). As of January 2019, all SCNI Ubuntu PCs are installed with NVidia GeForce GTX1080 cards and use **64-bit Linux driver version 384.98**.
6. After downloading the appropriate drivers, change permissions for the drivers:
``chmod 755 NVIDIA-Linux-x86_64-3XX.XX``
7. 

### Copy a working Xorg config file
``cd /etc/X11/
cp xorg.conf.nvidia-xconfig-original xorg.conf

### Remove files from Lab user directory
``cd /hom/lab
rm -rf .compiz/
rm -rf .ICEauthority .Xauthority .gnupg``
