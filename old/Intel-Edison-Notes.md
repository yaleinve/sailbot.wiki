<img src="https://cdn.sparkfun.com//assets/parts/1/0/0/1/0/13024-04.jpg" width="256">

# Overview
**Intel Edison Specs**: http://download.intel.com/support/edison/sb/edison_pb_331179001.pdf

**Benchmarking against BBB**: http://www.davidhunt.ie/raspberry-pi-beaglebone-black-intel-edison-benchmarked/

## Important details
* Computing
  * 500 MHz dual core Atom CPU
  * 1 GB RAM
  * 4GB eMMC (non-volatile)
  * 1 SD Card interface
* Bare electrical interfacing
  * WiFi
  * 1 USB (technically OTG, may or may not be problematic)
  * 1 UART
  * 1 I2C
  * 1 SPI (2 CS)
  * 20 GPIO incl. 4 PWM
  * 6 ADC 

**Note that we must buy/design separate blocks in order to expose all that electrical interfacing functionality!!**

We are using the Edison Arduino Breakout Kit for starters: https://www.sparkfun.com/products/13097

### PROS
* Excellent form factor
* Better computing specs than BBB -- see benchmarking [here](http://www.davidhunt.ie/raspberry-pi-beaglebone-black-intel-edison-benchmarked/)
  * Especially important is the RAM boost, since ROS is a memory hog

### CONS
* Terrible community support -- at the mercy of bad / occasionally sparse documentation
  * We're pioneers!

# Installation Guide
1. Install Debian Ubilinux: https://learn.sparkfun.com/tutorials/loading-debian-ubilinux-on-the-edison
1. Install ROS: http://wiki.ros.org/wiki/edison