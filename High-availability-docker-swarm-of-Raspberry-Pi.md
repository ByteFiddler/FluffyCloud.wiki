# Ideas
* Run kura in Docker containers on RPI
* Have a docker swarm of several RPI
* Shared storage with GlusterFS
* Failover: one instance of Kura should always be up on 1 RPI using the shared storage


# Demo effect
3 LEDs:
* red: connected to both RPI, to show that Kura is running
* green: connected to RPI-1, lit when Kura runs on RPI-1
* blue: like green but for RPI-2

See:
1. [https://eclipse.github.io/kura/devices/1-gpio-driver.html#drive-a-led-using-the-gpio-driver](https://eclipse.github.io/kura/devices/1-gpio-driver.html#drive-a-led-using-the-gpio-driver)
1. [https://eclipse.github.io/kura/wires/kura-wires-gpio.html](https://eclipse.github.io/kura/wires/kura-wires-gpio.html)