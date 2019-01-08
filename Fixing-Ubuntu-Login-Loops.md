### 1. Update aptitude 
1. From the Ubuntu login splash screen, press ``Ctrl`` + ``Alt`` + ``F3`` to open a command line
2. Login as "root" (usual admin password)
3. Run the following command: ``aptitude update ; aptitude upgrade -y``

### 2. Check NVidia drivers
1. ``cd /home/lab/Downloads/
ls -l``
2. If you do not see the *correct* NVidia drivers in the Downlaods folder, you will need to download them from the [NVidia website](https://www.nvidia.com/Download/index.aspx?lang=en-us). As of January 2019, all SCNI Ubuntu PCs are installed with NVidia GeForce GTX1080 cards and use **64-bit Linux driver version 384.98**.
3. After downloading the appropriate drivers, change permissions for the drivers:
``chmod 755 NVIDIA-Linux-x86_64-3XX.XX.run``
4. Run the driver installation by typing ``./NVIDIA-Linux-x86_64-3XX.XX.run``

### 3. Copy a working Xorg config file
``cd /etc/X11/
cp xorg.conf.nvidia-xconfig-original xorg.conf``

### 4. Remove files from Lab user directory
1. Change directory: ``cd /home/lab``
2. List all files in directory: ``ls -la``
3. If any of the following files exist, delete them: ``rm -rf .compiz/
rm -rf .ICEauthority .Xauthority .gnupg``
