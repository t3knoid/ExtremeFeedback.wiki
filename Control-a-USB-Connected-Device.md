# Introduction
This project despite its name is not quite simple. It has several advanced topics. However, it is not necessarily for non-advanced engineers. This topic is a good starting point for some advanced engineers, especially for seasoned software engineers that wants to learn about device control.

# Hardware
For this project a USB cable will be connected to a device that will control the LED. We will use the [Adafruit FT232H ](https://www.adafruit.com/products/2264) general purpose I/o board. This board allows us to control LEDs directly from the computer's USB port. 

* [FTDI FT232H Product Information Page](http://www.ftdichip.com/Products/ICs/FT232H.htm)
* [Device Driver Downloads](http://www.ftdichip.com/Drivers/VCP.htm)
* [Driver Installation Guides](http://www.ftdichip.com/Support/Documents/InstallGuides.htm)
* [FTDI's D2XX C# Sample Code](http://www.ftdichip.com/Support/SoftwareExamples/CodeExamples/CSharp.htm)

# Software
A simple C# application using SharpUSBLib will be used to control the device.

# References
* https://www.adafruit.com/products/2264
* http://www.icsharpcode.net/OpenSource/SharpUSBLib/
* http://www.hobbytronics.co.uk/usb-connector-pinout
