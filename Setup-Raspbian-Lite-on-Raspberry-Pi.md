# Setup Raspbian Lite on Raspberry Pi
1. Get the latest Raspbian Lite image from: [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)
1. Write the image to the SDcard
1. Create an empty file named 'ssh' on the first partition of the SDcard
1. Put the SDcard into the RPI, connect RPI with a router and power on the RPI
1. Get the IP of the RPI from the router
1. ssh to running RPI with:
``ssh pi@<ip-of-RPI>``
1. Enter 'raspberry' as password
1. Update the RPI with:
``sudo apt-get update && sudo apt-get dist-upgrade``
1. Configure the RPI with:
``sudo raspi-config``
1. Make sure to change password and expand file-system in the menu