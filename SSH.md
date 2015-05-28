# Setting up SSH

If you are using Windows, download [putty](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe) to connect to the robot using SSH.

![putty](http://diddy.boot-land.net/ssh/files/img/putty1.jpg)

Enter the robot's IP in the host name field of the putty configuration window. The port should be set to 22 and the connection type SSH. Click open to open the connection.

If you want to view the GUI remotely over SSH you can use [Xming](http://sourceforge.net/projects/xming/). A good setup guide is [here](http://www.geo.mtu.edu/geoschem/docs/putty_install.html). Install Xming, then configure putty for X11 forwarding as the guide describes.