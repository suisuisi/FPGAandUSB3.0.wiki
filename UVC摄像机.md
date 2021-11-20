本次演示用的是USB3.0芯片-CYPRESS CYUSB3014（下称 FX3），该芯片是标准的USB3.0 PHY，可以大大简化使用USB通信时FPGA的设计，主需要使用状态机进行FIFO的读写控制即可，同时该芯片还具有ARM核+I2S、I2C、SPI、UART等接口，大大增加了该芯片的使用范围。


![](https://files.mdnice.com/user/17442/9aa896b0-c077-443d-92b4-1f7869ec6db1.png)

FX3应用中后半部分测试已经完成暨FX3和PC之间的通信：

![](https://files.mdnice.com/user/17442/af1d9a0b-c4e0-450b-889b-0db1e62b0060.png)

接下来就是通过FX3这个“桥梁”实现FPGA与PC之间的通信。



![](https://files.mdnice.com/user/17442/b3c39a5c-9cf3-433d-b5e5-926a05a36612.png)

上面基本把各个通信都打通了，本节将从零开始一步一步搭建一个工业摄像头(入门版本)。

其实不需要FPGA，使用单独的FX3即可实现一个UVC摄像头，具体代码及教程（中英文都有）可以查看官方：

> AN75779 - How to Implement an Image Sensor Interface Using EZ-USB® FX3™ in a USB Video Class (UVC) Framework

官方的架构如下：



![](https://files.mdnice.com/user/17442/c046f204-38a4-416a-bb90-9d0676538c73.png)


但是这不符合我们的设计要求，考虑到ISP等处理，我们还是需要FPGA参与（还是需要参考官方历程的），所以下面就开始我们UVC的设计之路。

![](https://img.soogif.com/rsIk6fdzyAcTT8WbBdEe0nOXdRGxPEqx.gif?scope=mdnice)

# 方案设计


![](https://files.mdnice.com/user/17442/3a74ff18-20ff-48c8-9dca-e6255f5afbf5.png)

首先上电第一步需要通过SCCB（类I2C）接口对摄像头进行初始化操作，这里有两种方式：一种是使用FPGA以查找表方式逐个写入摄像头中；第二种方式就是通过软核（Xilinx MicroBlaze\Altera NISO II）对摄像头进行配置，这里厂商都是推荐软核进行配置，不仅灵活还节省资源。我们还是“头铁”的使用RTL进行配置，配置完成后摄像头将输出RAW数据，接下来FPGA将信号采集到内部进行接下来的操作。

在内部，视频数据先要经过一个FIFO，进行时钟域转换，接着RAW数据经过一个Xilinx的IP核（RAW转RGB），然后在转换成YUV（RGB转YUV），最后通过FIFO写入到DDR中，最后通过FIFO读出来的数据转换成可以传输进FX3的固定格式视频，PC端就可以通过一些UVC摄像头软件采集到摄像头（OV5640）数据。

PS：关于上面的一些术语，像RAW数据、RGB、YUV等可以查看《ISP（图像信号处理）算法概述、工作原理、架构、处理流程》。

上面方案以FPGA为核心的话，需要三个个部分：1、FPGA和FX3之间通信；2、FPGA和OV5640;3、FPGA和DDR。

其中最简单的是FPGA和DDR，使用官方IP核即可；

FPGA和FX3通信我们参考官方：

>AN75779 - How to Implement an Image Sensor Interface Using EZ-USB® FX3™ in a USB Video Class (UVC) Framework

文档即官方UVC摄像头应用，只不过把摄像头换成FPGA即可（后面会有详细框图）。

FPGA和OV5640通信也是比较简单的，网上很多配置寄存器的文件，参考一下即可。

重点就是FPGA和FX3通信。

# 数据流分析

很多人觉得上面的流程比较繁琐，直接RAW转RGB（常规的转换，RAW数据大部分都需要转换成RGB数据再进行后续的处理）进行传输就好了，何必还转换成YUV呢？

其实这种固定传输的接口数据流最好分析了，不论后续时SDI接口、CameraLink接口、HDMI接口，还是我们这次UVC传输的USB接口，这些接口都是非常标准的接口，需要输出的数据都是标准的，我们这次使用的UVC传输的USB接口，就是传输的YUV422非压缩颜色格式数据，所以我们最后传输的就是YUV422数据。

PS：这里需要的YUV数据格式如下：

亮度值 Y 是为所有像素采样的，而色度值 U 和 V 是仅针对偶像素进行采样的。也就是说，在解析端，每个像素都由独立的亮度值 Y，而每 2 个相邻像素需要共用 1 个色度值 U 和 V。例如，我们以数字代表第几个像素，那么头 6 个像素的数据采样值为：

```
Y0、U0、Y1、V0 （头两个像素）
Y2、U2、Y3、V2 （接下两个像素）
Y4、U4、Y5、V4 （接下两个像素）
```

整个数据流最开始就是RAW数据-->XXX-->YUV422，而摄像头输出也是RAW RGB数据，所以第一步是：RAW RGB--> RGB，第二步就是RGB--> YUV422.


![](https://files.mdnice.com/user/17442/074b4e96-a40b-41ff-ac4c-a6d511acb0dd.png)

<center>OV5640数据手册</center>


# FPGA和FX3通信

下面再把官网的应用摘抄下来：

![](https://files.mdnice.com/user/17442/c046f204-38a4-416a-bb90-9d0676538c73.png)

修改一下：


![](https://files.mdnice.com/user/17442/348b3f7f-098e-4fdc-8faf-74839bf6b01e.png)


![](https://files.mdnice.com/user/17442/d5eec063-db40-4102-9770-8bd0123b5f6a.png)

<center>毫无PS痕迹</center>


## FX3固件编译

> 固件参考 Cypress 的应用笔记 AN75779

### GPIF II接口设置

打开桌面应用程序

![](https://files.mdnice.com/user/17442/394558fe-f761-46ba-861d-95e2650b12be.png)

打开工程
![](https://files.mdnice.com/user/17442/7bd1d95e-a10d-4cd9-a9ed-0988c60dce07.png)

选择

> XXX\firmware\cyfxuvc_an75779\fx3_uvc.cydsn


![](https://files.mdnice.com/user/17442/dd7ad389-c3da-4433-a210-972e3b4f56da.png)

在官方的文件基础上去掉I2C(官方是直接接摄像头，需要通过I2C对摄像头进行配置)，我们的配置是通过FPGA进行配置的，所以就不需要I2C。其他都不变


![](https://files.mdnice.com/user/17442/bdc07b0a-1072-48aa-aec7-ccc65826c75b.png)

Build--> Build setting


![](https://files.mdnice.com/user/17442/949b833c-7005-4df7-bc9b-8dd96c456d5e.png)

就设置OutPut Location(理论任何位置都可以，方便分类我们放到工程文件夹下)：


![](https://files.mdnice.com/user/17442/32142afe-14f7-4f78-95c8-4f35aefb0f9f.png)

Build--> Build Project

![](https://files.mdnice.com/user/17442/c88ae992-2608-4529-a046-f02919bd2468.png)

会在OutPut窗口提示编译成功：


![](https://files.mdnice.com/user/17442/36b27d0d-9aa8-45ce-ac91-6d978bad32f2.png)

会在设置的文件下产生我们需要的配置头文件


![](https://files.mdnice.com/user/17442/ffce1089-28ce-461d-abfe-5463c799a315.png)

将上面的文件拷贝到《AN75779》SDK工程文件夹下，替换原来的文件。


![](https://files.mdnice.com/user/17442/1077766e-60e4-496f-a3d6-71af8126c5c4.png)

### 产生所需要的FX3固件

打开SDK

![](https://files.mdnice.com/user/17442/05809327-fb2f-46ee-85df-2039cb48ece1.png)

右击--Import ，导入工程

![](https://files.mdnice.com/user/17442/8adda944-e979-488b-96a9-f38b5035db81.png)

按照下图设置，点击【Next】

![](https://files.mdnice.com/user/17442/f42bf398-45d3-4d86-aef8-3cdaa4e987bb.png)

点击【Browse】选择刚刚复制配置头文件的工程文件夹。

![](https://files.mdnice.com/user/17442/607d469c-0584-42df-97d4-e4e88f0ba1a8.png)

会识别到工程，然后勾选选择，点击【FINISH】


![](https://files.mdnice.com/user/17442/a5340f12-d739-41c4-865e-9cac2d1555d8.png)

选中工程，Project-> Build All


![](https://files.mdnice.com/user/17442/def824f1-abe4-4bd2-a2d1-9ffd8cdbd8bf.png)


等待编译完成，会输出下列打印信息。


![](https://files.mdnice.com/user/17442/a1b977f4-c863-4eee-af5b-90fc859d9b3c.png)

会在Debug文件下产生我们所需要的固件。

![](https://files.mdnice.com/user/17442/0b93dbd5-1e0a-4d49-a890-58a6f52790b3.png)






## 下载固件

选择FX3启动模式从【USB启动 】，插入PC的USB3.0接口：

设备管理器的信息。

![](https://files.mdnice.com/user/17442/71ee9a56-3b28-40c3-b114-47ed90c3b83c.png)

启动Control Center

![](https://files.mdnice.com/user/17442/1eeb64f2-48f3-43c2-8322-8af46311af9f.png)

选中需要下载的设备，Program-->FX3-->SPI Flash

![](https://files.mdnice.com/user/17442/41a312d8-cf35-4e36-8dfb-1eb6b08032a2.png)

选择刚刚生成的固件


![](https://files.mdnice.com/user/17442/8ccc9c61-4314-456b-a976-470d0081bd82.png)

查看进度：


![](https://files.mdnice.com/user/17442/7580bf1c-8305-4afa-bd6e-e580154ef570.png)

看到下图的提示，表示下载成功。


![](https://files.mdnice.com/user/17442/f6c337ad-c541-488e-9c72-ee94d38cdf31.png)

断电重启，设备管理器里就可以看到摄像头设备：


![](https://files.mdnice.com/user/17442/7f61a957-1c1e-4acb-9c6b-de530396d70a.png)

关于SDK中的一些修改及配置，请参考Cypress官方AN75779 - UVC图像采集应用笔记。

内有中文版详细说明，篇幅有限请自行查看。

![](https://img.soogif.com/noMg1a7L5iyvnCAsp90wdqmuLGuCk9Kv.png?scope=mdnice)

## FPGA端RTL设计

这部分主要参考《FPGA和USB3.0通信-联合测试（一）》中的同步时序，这里贴一下：

![](https://files.mdnice.com/user/17442/01b7d643-bec7-48fb-a7ed-dd41992d4618.png)



![](https://files.mdnice.com/user/17442/3aacf38e-74ee-44cc-a5c3-d663b8a31350.png)


对于这次应用主要使用写应用，写应用的时序如下：

- 1.FIFO地址稳定且SLCS#信号被激活。
- 2.外部主设备/外设将数据输出到数据总线上。
- 3.SLWR#被激活。
- 4.当SLWR#被激活时，数据将被写入到FIFO内，并且，FIFO指针将在PCLK的上升沿上递增。
- 5.从时钟的上升沿起，经过tCFLG的延迟后，FIFO标志将被更新。

突发写入时将发生相同的事件序列。

注意：在突发模式下，SLWR#和SLCS#在整个突发写入过程中保持激活状态。在突发写入模式下，SLWR#被激活
后，每当PCLK的上升沿到来时，都会将数据总线上的值写入到FIFO内。此外，FIFO指针也在PCLK的每个上升沿
上得到更新。

短数据包：通过PKTEND#信号可将某个短数据包发送到USB主机。需要设计外部器件/处理器，使之在传输最后数据
字时同时激活与该字相应的SLWR#脉冲和PKTEND#。PKTEND#激活期间，FIFOADDR需要保持不变。同时激活
PKTEND#和SLWR#时，GPIFII状态机会将数据包视为短数据包，并将其发送到USB接口。如果协议不要求传输任
何短数据包，则PKTEND#信号可被置高。

请注意，执行读操作时，没有任何具体信号表示已从USB获取了短数据包。空标志必须由外部主设备监控，以确定读
取完所有数据的时间。

零长度数据包：外部器件/处理器可仅通过激活PKTEND#，而没有激活SLWR#来传输一个零长度数据包（ZLP）。
必须驱动SLCS#和地址，如图5所示。

![](https://files.mdnice.com/user/17442/6a9793c6-a837-4e61-8696-448fdc349aea.png)

标志使用情况：外部处理器监控标志信号来控制流量。标志信号由EZ-USBFX3器件输出。通过配置各标志，可显示
专用线程或当前寻址线程的空/满/局部状态。

上面是针对写FIFO时序进行说明，针对UVC使用时还需要注意视频帧格式传输，我们上面分析了FX3 UVC是属于YUV422格式，格式的具体分析上面也有了。


![](https://files.mdnice.com/user/17442/41184d7f-136c-49f3-8029-6a5c0b22d22b.png)

通过上面图片我们知道这次应用FPGA和FX3的引脚关系，具体说明如下：

| 信号名    |           功能描述           | FX3 引脚 |
| :-------- | :--------------------------: | -------: |
| FV        | 帧有效（表示帧的开始和结束） | GPIO[29] |
| LV        | 行有效（表示行的开始和结束） | GPIO[28] |
| PCLK      | 像素时钟（即同步接口的时钟） | GPIO[16] |
| Data[7:0] |      8bit位宽的图像数据      |  DQ[7:0] |

具体时序如下：


![](https://files.mdnice.com/user/17442/e19c3649-1a26-4460-a394-690f16ad9175.png)

PS：大家记住FV LV等信号定义，这在视频处理领域是非常常见的。

# FPGA和摄像头通信

### 摄像头配置

上电第一步就是配置摄像头，这次设计使用寄存器进行配置，配置参数参考《CrazyBingo》曾经的OV5640寄存器配置：


![](https://files.mdnice.com/user/17442/3ac90793-a4f6-4e10-b976-3f1fb83261ba.png)

这部分整体思路就是通过查找表上电后将寄存器通过SCCB接口一个一个写入OV5640中，其他的摄像头网上也有配置好的寄存器文件，自行查找替换即可。

### 读取摄像头数据

配置完成摄像头就需要读取摄像头数据，我们只需要按照下面的时序写进FIFO即可。


![](https://files.mdnice.com/user/17442/e71788b2-2089-4cbf-955f-9c6ba15edc79.png)


# FPGA主要RTL模块说明

RGB 转 YUV 说明

这部分在之前分享的《视频技术手册》中有详细说明，这里截图一下：


![](https://files.mdnice.com/user/17442/c8a21f4e-1f3e-421f-b37d-31ae5d0ae9a6.png)

如果R'B'G'数据的取值范围为0~255（计算机体系中是这样），公式需要在后面+128，经过一些测试及更改，目前的公式变成：


![](https://files.mdnice.com/user/17442/f218d0ce-3cf3-4736-89a7-548e1855319f.png)

FPGA实现时，无法对小数进行操作，所以要对计算进行放大，然后计算结果再缩小即可：


![](https://files.mdnice.com/user/17442/db2245e3-fd9a-48f7-bb1c-61c9ef4f3c9c.png)

# 工程使用说明

连接相应的硬件，下载程序到FPGA中，通过VIO选择相应的输出源（1：输出16阶灰色；0：摄像头输出。为了对比方便看摄像头输出）。


![](https://files.mdnice.com/user/17442/0c677081-453a-48a1-929b-bd13e9ba3e05.png)


PC端打开AMCap（收费，好用）， VirtualDUB（开源，地址：http://virtualdub.sourceforge.net/）：

AMCap：

只需要在Devices-->FX3就可以显示我们输出到PC端视频了。

![](https://files.mdnice.com/user/17442/19703981-3a66-4755-b38d-17607f2d0366.png)

VirtualDUB：


![](https://files.mdnice.com/user/17442/01f9e906-12b6-4192-9d90-0e401bb68df8.png)

运行上图中的程序；

菜单 Fil --> Capture AVI…

![](https://files.mdnice.com/user/17442/054a81f3-0769-4f6a-b1b2-f01e0b4722d1.png)

菜单 Device-->FX3 (DirectShow)

![](https://files.mdnice.com/user/17442/c9514fbe-05d7-45df-b7e2-0b10c4f3f8f5.png)

视频效果：

VIO选择1：输出16阶灰色

![](https://files.mdnice.com/user/17442/fa3b864d-4944-4239-85d1-ad4fc902abf2.png)

VIO选择0：输出摄像头数据

![](https://files.mdnice.com/user/17442/66bec267-e151-41c8-97f6-2a96156885a2.png)

PS：如果上述两个软件选择不了FX3,请先检查设备管理器里有没有识别到FX3，如果没有请查看之前的文章把硬件测试做一下。


![](https://files.mdnice.com/user/17442/ae4c4dde-3377-4043-a531-7ae510d05c7a.png)


# 总结

最后在说明一下上面的操作其实是没必要的，摄像头是直接可以输出YUV422的（这种应用就是为什么摄像头可以直接和FX3对接的原因），我们是为了后续的视频处理才选择RGB（很多算法都是基于RGB颜色空间）。

![](https://files.mdnice.com/user/17442/7b048fd6-1682-4043-94c4-7a1402aa62b7.png)

这一些列文章就结束了，由于作者水平有限，不免有些错误，大家可以在后台或者加微信留言说明，谢谢大家支持。

所有的资料及工程都在下面的链接里：

> https://github.com/suisuisi/FPGAandUSB3.0

相应的系列文章都在WIKI里，如果对你有帮助，希望帮忙点个STAR，谢谢各位了。