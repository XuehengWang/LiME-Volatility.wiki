# LiME + Volatility2 for Linux
### Prerequisites: 
> * Set up Python2 environment 
> * The target system (whose memory you want to analyze) could be 32/64-bit Linux kernels **2.6.11** to **5.5** (OpenSuSE, Ubuntu, Debian, CentOS, Fedora, Mandriva, etc)
>     * Note: This method is not suitable for later Linux versions, and please refer to the [official github repo](https://github.com/volatilityfoundation/volatility) for the usage on Windows and Mac
> * If the above conditions are satisfied, let's start!

***

### Description:
我们将介绍两个工具 -- LiME & Volatility；其中LiME作为内存提取工具，可以帮助我们获取目标机器的内存文件，而Volatility则用来分析获取到的内存文件。Volatility2提供了很多Linux内存分析的插件，比如查看系统进程、网络连接状态、加载的内核模块、Bash命令等等，可以帮助我们更有效率地进行内存取证。

Part 1: 在第一个使用场景中，我们将使用LiME抓取本机内存，然后使用Volatility直接在本地进行分析。此场景中我使用的试验内核是`Ubuntu_4_15_0-112-generic`，请参考分析本机内存的具体步骤依次安装和运行程序。

Part 2: 在第一个使用场景中，我们将使用LiME抓取本机内存，然后使用Volatility直接在本地进行分析。此场景中我使用的试验内核是`Ubuntu_4_15_0-112-generic`，请参考分析本机内存的具体步骤依次安装和运行程序。

Part 3: 这部分总结了一些在操作过程中可能遇到的问题，如果遇到类似的问题可以参考[对应的解决方案](#Trouble Shooting)。不过希望整个操作过程顺利流程，不遇到问题:)

<a name="Trouble Shooting"></a>
### Trouble Shooting: