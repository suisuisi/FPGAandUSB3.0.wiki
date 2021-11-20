# USB3.0介绍


## 总线、接口和协议

这里首先提几个概念，大家应该常见到：


![](https://files.mdnice.com/user/17442/d076ec7d-bf48-4764-86dc-71f4717fded2.png)


- USB3.0协议
- USB3.0接口
- USB3.0总线

是不是很懵逼？

![](https://img.soogif.com/HJQORpiWVWX9cJM1IGimbYeJvTCieHmx.gif?imageMogr2/thumbnail/!88.17867250597689p&scope=mdnice)

其实理解了这几个概念，对于USB的具体协议就可以有得放矢，不需要看整个复杂又冗长的协议，针对自己的岗位去选择。

总线是一组传输通道，是各种逻辑器件构成的传输数据的通道，一般由由数据线、地址线、控制线等构成。接口是一种连接标准，又常常被称之为物理接口。协议就是传输数据的规则。

我们通常说的USB，既可以是USB信号，也可以是USB接口、USB总线，还可以是USB协议。之所以这么复杂，主要原因就是每个人对概念认知的差异。举个简单的例子，USB总线说的是一组传输通道，而USB接口是一种连接标准，两者之间的关系就是USB接口的设备都要通过USB总线来进行通信，而USB总线上走的设备并不全是USB接口的，像集成USB声卡，走的就是USB总线，但是没有走USB接口。在这里USB总线提供了一种通道，这个通道上可以有不同的符合这种通道要求的接口设备或信号（USB信号或Audio信号）。


![](https://files.mdnice.com/user/17442/3945ac1a-7a94-4608-a132-7dc656443af0.png)

<center>USB外置声卡</center>



![](https://files.mdnice.com/user/17442/c1eb2f4a-1b8f-480f-a7bd-56f4cc9555e9.jpg)

<center>USB板载声卡</center>

对于USB声卡，外置声卡时走的就是USB接口，板载声卡时时走的USB总线而不包含USB接口（物理层满足要求即可）。

所以总结一下：

协议即总体框架，定义接口设备、器件及信号、总线及通道之间需要满足的关系，即要实现信号的传输，所有这些组成成员必须通力合作，各自满足协议要求的各种必要条件。

对于USB，下图可以说明这三者关系：


![](https://files.mdnice.com/user/17442/dec925ec-d001-479e-b59c-b77530945525.png)

通过上面的分析，后面会在简单介绍USB3.0中规定的几个重要方面。

## USB3.0的分层机制

大家都知道PCIe具有三层结构（事务层（Transaction Layer），数据链路层（Data Link Layer）和物理层（Physical Layer）），TCP/IP五层结构（物理层、数据链路层、网络层、传输层、应用层），为什么复杂协议都具有分层结构呢？

这个由来主要来源于OSI五层参考模型（）。

![](https://files.mdnice.com/user/17442/3055993b-c802-4bc1-bd0c-ab1a98eda8a8.png)

即使简单的RS232也是遵守上面的分层结构，只不过RS232只规定了物理层，所以现实中很少有人用分层结构进行分析。

USB3.0的分层机制其实和PCIe类似（协议层（Protocol Layer），链路层（Link Layer）和物理层（Physical Layer）），从某种意义上看，可以把USB3.0看做是PCIe变形版本。下图是分层的通讯结构：


![](https://files.mdnice.com/user/17442/d2d5c05b-ec07-4302-b36f-342b3ff1cfc0.jpg)



这种分层结构即方便标准化，又方便扩展，所以现今大部分协议都遵循OSI参考模型，希望大家可以理解一下这个模型（推荐的文章中有很多形象的解释）。

以上部分解释包含了个人理解，为了通俗易懂，有些表述不是很准确，希望大家留言交流，下面就很俗套的简单讲解官方的文档了。

## USB3.0 与USB2.0的特性比较


![](https://files.mdnice.com/user/17442/8ead81e2-7837-4ec8-9ab8-d4610eb0e976.jpg)

## 硬件接口


![](https://files.mdnice.com/user/17442/6321bc60-c4c0-4ea1-bde0-f00c9660fbe3.png)


![](https://files.mdnice.com/user/17442/385a94f8-4d6e-481d-8f3d-17c666245675.png)


## 物理层

高亮显示部分：


![](https://files.mdnice.com/user/17442/26b407a1-ce6c-4c7b-89c8-30ea1e266043.png)

本层主要定义了高速组件之间互操作性所需的电气层参数。

![](https://files.mdnice.com/user/17442/6415daaa-2b4d-499c-afe0-20c2c25be773.png)

<center>物理层Tx框图</center>


![](https://files.mdnice.com/user/17442/6c578c5e-1134-46aa-bac6-ae3dc8618b53.png)

<center>物理层Rx框图</center>


![](https://files.mdnice.com/user/17442/14bc939f-6f5c-4130-971e-3f1469a59906.png)

<center>不带电缆（顶部）和带电缆（底部）的通道示意图</center>

USB3.0使用8b/10b传输代码。该传输代码的定义与ANSI X3.230-1994（也称为ANSI INCITS 230-1994）第11条中规定的定义相同。

![](https://files.mdnice.com/user/17442/53ef86f9-8c1e-4c6c-afdf-20e7e3962e74.png)

加扰功能使用线性反馈移位寄存器（LFSR）实现。在发送端，加扰应用于8b/10b编码之前的字符。在接收端，对8b/10b解码后的字符应用解扰。无论何时发送或接收COM符号，LFSR都会重置。

![](https://files.mdnice.com/user/17442/83cdcd74-2264-4cf4-8f44-1795d0e2cda8.png)

以上就是物理层大致的规定，详情请见《USB3.0协议规范(英文完整版)（第六节）》。

## Link Layer链路层

高亮显示部分：

![](https://files.mdnice.com/user/17442/60e274c6-e673-45ea-95c5-e209f118f930.png)

Link Layer链路层主要包括：

•数据包帧

•链路命令

•链路管理和流量控制

•链路错误规则/恢复

•重置

•链路状态机描述


![](https://files.mdnice.com/user/17442/cb699398-97ae-4f05-8b7a-5c63a75a02df.png)

<center>具有帧符号、CRC-16和链路控制字的分组报头</center>



![](https://files.mdnice.com/user/17442/48e7e5da-ffe0-413d-8477-cb246e38c5a4.png)

<center>链接控制字</center>


![](https://files.mdnice.com/user/17442/a723e502-cbe8-42f5-9300-a5741b41c758.png)

<center>链接命令结构</center>


![](https://files.mdnice.com/user/17442/4a0f8204-a788-47ad-b285-043dcdcd2e1e.png)

<center>链接命令字结构</center>


![](https://files.mdnice.com/user/17442/f24a3686-de36-4f30-8bab-95247b66c5ef.png)

<center>链路训练和状态机的状态图</center>

## 协议层

高亮显示部分：

![](https://files.mdnice.com/user/17442/25b769b6-dd3a-44dd-82f1-e7f3d1253575.png)

协议层主要包括：

•数据包类型

•数据包的格式

•对主机和设备发送的数据包的预期响应

•描述了四种USB 3.0事务类型

•支持批量传输类型的流式传输支持

•设备/主机可能接收/发送的各种响应和数据包的定时参数


整个协议层非常复杂，数据包就差不多十几种类型，所以这里就不过多介绍了。

下面的导图可以有助于大家去阅读：

![](https://files.mdnice.com/user/17442/1dbb280f-0a80-4c0f-983c-c4c8ff8f8386.png)


## 文档资料

和彩云永久链接

链接:https://caiyun.139.com/m/i?1B5C6LLUwJJhx
提取码:oJwK

小程序查看

![](https://files.mdnice.com/user/17442/087ffe37-6f6a-4424-b024-e9ff142dcf79.jpg)


## PS


大家可以思考几个常见的概念：UART、RS232、RS485及I2C、SMBUS、MDIO、IPMB之间的区别和联系，最好结合实际使用情况去理解。

最后，很多人问我怎么实现一个USB IP，这里我只说下我自己的建议，第一USB协议很复杂，实现起来难度很大，2.0是有开源IP的，3.0的目前还没发现。第二商业IP很贵，个人不建议购买。第三USB PHY的价格及应用还是很诱人的，你只需要一个状态机读取FIFO就可以简单和上位机实现通信。以上几点总结起来就是接下来我们会介绍USB PHY而不会过多纠结于协议相关的知识。