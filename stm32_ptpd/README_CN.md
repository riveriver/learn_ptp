针对ST NUCLEO-F429ZI开发板的PTPD v2项目

This code improves upon my previous PTPD example libraries for STM32 devices in the following ways:

 - Provides an example of a PTPD master and slave
 - Projects for ST NUCLEO-F429ZI dev board which is more widely available
 - Ported PTPD v2 code has been improved and has better comments
 - Supports the STM32 F4 HAL library rather than the older standard library
 - Project files for Keil uVision and Linux friendly Makefile
 - Improved telnet and serial shell for testing
 - Easier network configuration in main.c

此代码在以下方面改进了我之前为STM32设备编写的PTPD示例库：
提供了一个PTPD（时间戳协议）主设备和从设备的示例
针对ST NUCLEO-F429ZI开发板的项目，该开发板更为普及
移植的PTPD v2代码已经过改进，注释也更加完善
支持STM32 F4 HAL库，而非旧版标准库
适用于Keil uVision和Linux的友好型Makefile的项目文件
改进了用于测试的telnet和串行shell
在main.c中网络配置更简单。

## PTP Slave
/projects/nucleo_ptpd_slave

Using the slave example is fairly simple. Modify the network configuration at the
bottom of the main.c file, compile and flash to a NUCLEO-F429ZI development board.
Then plug the board into a network with a functioning PTPD master configured.
Power can then be applied and the system shell accessed via the virtual serial port
over the debug USB connection or via telnet to the board IP address.

Once in the shell, the 'dmesg' command should give you the following output
after a few minutes indicating the PTPD slave is configured and synchronized
with the PTPD master on the network.

使用从属示例相当简单。只需修改网络配置即可
将main.c文件的底部内容编译并烧录到NUCLEO-F429ZI开发板上。
然后将该板卡插入已配置正常运行的PTPD主设备的网络中。
然后可以接通电源，并通过虚拟串行端口访问系统外壳
通过调试USB连接或通过telnet连接到板卡IP地址。
一旦进入shell界面，使用“dmesg”命令应该会输出以下内容
几分钟后，表明PTPD从站已配置并同步
网络上的PTPD主设备。



The 'ptpd' command will give the current status of the PTPD synchronization.

    > ptpd
    master id: 000db9fffe0cde34
    state: slave
    mode: end to end
    path delay: 104969 nsec
    offset: -4866 nsec
    drift: -3.620 ppm
    >

“ptpd”命令将显示PTPD同步的当前状态。


## PTPD Master

/projects/nucleo_ptpd_master

Note the PTPD master example synchronizes off the GPS pulse-per-second signal from
a Venus638FLPx GPS Receiver which was readily available in the past, but may be
harder to find these days. I would welcome enhancements that support a wider
variety of GPS devices.

With the master project, the precision timer on the STM32F4 MCU is intended to
be synchronized with the GPS pulse-per-second signal and any slaves on the network
are then synchronized against the precision timer.

The master code is not very well tested and your mileage may vary.

注意，PTPD主示例是同步于GPS的每秒脉冲信号的
a Venus638FLPx GPS接收器，该接收器在过去很容易获得，但可能
如今越来越难找到这样的产品了。我欢迎那些支持更广泛应用的改进
各种GPS设备。
在主项目中，STM32F4微控制器上的精确计时器旨在
与GPS的每秒脉冲信号以及网络上的所有从设备同步
然后与精密计时器进行同步。
主代码的测试并不十分完善，实际效果可能因人而异。