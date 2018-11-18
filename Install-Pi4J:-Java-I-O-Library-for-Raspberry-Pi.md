Eclipse Kura on RPI uses the Pi4J library for I/O.

# Installation
1. Install JDK with:
``sudo apt-get install openjdk-8-jdk-headless``
1. (I have no idea how Debian handles dependencies, the JDK might be auto-pulled by pi4j)
1. Run:
``curl -s get.pi4j.com | sudo bash``
1. See [http://pi4j.com/install.html](http://pi4j.com/install.html) for reasons
1. Make sure you have the '1.2-SNAPSHOT' version of pi4j with:
``apt-cache policy pi4j``
or latest versions of RPI will not work. The Pi4J version in plain Raspbian is also very old.

# Optional: Blink LED with Pi4J
Follow [Blinking LED on Raspberry Pi using Java](https://www.admfactory.com/blinking-led-on-raspberry-pi-using-java/)