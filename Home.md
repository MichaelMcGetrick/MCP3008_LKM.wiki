# **DATA SAMPLING USING THE MCP3008 ADC - ASSESSING THE EFFICIENCY OF A CUSTOM LINUX KERNEL MODULE ON RASPBERRY PI**

## **1. Introduction**
The object of this project is to assess the efficiency of a custom written Linux Kernel Module (device driver) running on a Raspberry Pi Linux system, and compare its data sampling capability with that of a common Microcontroller unit (MCU) - the Atmega328p - found on the Arduino Uno platform. The performance of the device driver is also compared with the use of the Broadcom library module BCM2835 for accessing the Raspberry Pi SPI controller from Linux user-space.

Although, in recent years, Linux has become increasingly used as a viable operating system for embedded devices, many still regard it as an inferior platform compared to real-time operating systems (RTOS) such as QNX and VxWorks (or, indeed, bare-metal solutions on MCUs) for mission-critical applications. However, this situation is changing rapidly; the continual trend towards faster electronic components makes Linux increasingly attractive as an alternative operating system in an expanding embedded commercial space where many day-to-day applications do not require strict 'mission-critical' responsiveness. Also, the fact that the Linux platform can be customised by developers to the needs of the application by selecting the OS components they wish to build into the platform with tools such as Yocto. Addtionally, Linux provides a plethora of interface solutions for standard peripheral hardware, making it an increasingly attractive alternative. 

There is also the increasing popularity of the Android platform, underpinned by Linux, as an alternative embedded platform. Later projects will investigate the same hardware on the Android platform. According to some circles, there are challenging issues in this regard. One issue is that of the failure of device drivers to operate correctly under Android even though the underlying Linux space is identical. However, the object of this study is to see how well a relatively inexpensive hardware platform such as the Raspberry Pi running on Linux can process a fast flow of data from standard peripheral hardware components - in this case the MCP3008 Analog to Digital Converter (ADC).   

        
## **2. Data Analysis**
TBD
### **2.1 Overview of hardware setup**

Placeholder video here:



[![IMAGE ALT TEXT HERE](http://www.uttersense.net/github_images/mcp3008.png)](http://www.youtube.com/watch?v=k_bvzkWF0oI)

**Video 1: Overview of hardware setup**






### **2.1 Comparison with alternative realisations**


TBD



![Sampling Image](http://www.uttersense.net/github_images/timer_integrity.png)


![Sampling Image](http://www.uttersense.net/github_images/sampling_spi_clk_1_37.png)

![Sampling Image](http://www.uttersense.net/github_images/sampling_spi_fastloop.png)


## **3. Conclusions**
TBD





 
