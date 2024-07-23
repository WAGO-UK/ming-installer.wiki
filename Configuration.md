Step by step configuration of how to setup initial setup of a controller using WBM and SSH client.

# Prepare controller for Docker installation

1. Obtain IP address of a controller by either:
    * Connecting using USB-C cable (fixed IP: 192.168.42.42)
    * Temporary resetting IP address using reset button (refer to manual)
    * Setting up IP address using WAGO Ethernet Settings (refer to manual) and connecting using ethernet cable

2. Type IP address into web browser with trailing '/wbm' (example: 'https://192.168.0.1/wbm')
3. Log in using:
    * **login: admin**
    * **password: wago**
    > Please note, if controller has been used before, your login details may differ.
4. Navigate to **Configuration / Networking / Routing** and enable _IP Forwarding through multiple interfaces_
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/15371059-1a91-4899-8842-21306560c891)

5. Attach an SD card (PLC has to be switched off!) and navigate to **Configuration / Mass Storage** to format the card.<br>
Select Filesystem type: _Ext4_ and choose a name the card directory.
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/141802f6-903e-412f-a9e7-25fa90b31b0b)

6. Enable Docker from **Configuration / Docker**<br>
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/8eb011b5-1734-4c74-a9f2-5974e16d2d39)

That concludes setup using Web-based Management page.

# Move Docker to SD card

> This step requires some form of SSH Client. We recommend PuTTY, [downloadable here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

1. Open PuTTY SSH Client and type in IP address of your controller.
2. Terminal will open and if not given previously, user will be prompted for login and password. Please use:
    * **login: root**
    * **password: wago**
3. Once logged in, type below command to stop running Docker Daemon.<br>
`/etc/init.d/dockerd stop`<br><br>
4. Copy actual docker data root folder to SD card directory<br>
`cp -r /home/docker /media/sd/`<br><br>
5. Edit daemon.json and change docker "data-root" entry<br>
`nano /etc/docker/daemon.json`<br>
![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/b0e4d76c-56da-47b5-be6b-f1e40af1f062)<br><br>
6. Start docker daemon<br>
`/etc/init.d/dockerd start`<br><br>
7. Check docker functionality<br>
`docker info`<br>
`docker ps -a` - to see all running containers<br>
`docker images -a` - to see all installed images

# Enable IPV4 forwarding

Even though IPV4 forwarding has been already enabled from WBM, some customers report that only modifying configuration file enables it correctly.
If that is the case, when connected using SSH Client, enter below command and modify the file:<br>
`nano /etc/sysctl.conf` <br>

![image](https://github.com/WAGO-UK/cc100-flows/assets/131300470/f8ed9b60-f0c0-4db1-afff-6ab1331c6edf)

Look for line "net.ipv4.ip_forward" and set it to `net.ipv4.ip_forward = 1`
Press `Ctrl + S` to save and `Ctrl + X` to exit.


