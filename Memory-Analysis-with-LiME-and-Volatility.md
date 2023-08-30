# LiME + Volatility2 for Linux
### Prerequisites: 
> * Set up Python2 environment 
> * The target systems (whose memory we want to analyze) could be 32/64-bit Linux kernels **2.6.11** to **5.5** (OpenSuSE, Ubuntu, Debian, CentOS, Fedora, Mandriva, etc).
>     * NOTE: This method is not suitable for later Linux versions; And for the usage on Windows and Mac, please refer to [volatility's Github repo](https://github.com/volatilityfoundation/volatility).
> * If you're trying to analyze a memory file from external machine, you need to use a host machine having same architecture as the target machine.  
>     * NOTE: If the architectures are different, you will need additional steps to add arguments such as `ARCH=` `CROSS_COMPILE=` to the Makefile when compiling the target kernel with `$ make modules_prepare`. Please read [How to compile LiME for use on an Android device](https://github.com/504ensicsLabs/LiME/tree/master/doc) for more details.
> * If the above conditions are satisfied, let's start!

---

### Description:
我们将介绍两个工具 -- LiME & Volatility；其中LiME作为内存提取工具，可以帮助我们获取目标机器的内存文件，而Volatility则用来分析获取到的内存文件。Volatility2提供了很多Linux内存分析的插件，比如查看系统进程、网络连接状态、加载的内核模块、Bash命令等等，可以帮助我们更有效率地进行内存取证。

Part 1: 在第一个使用场景中，我们将使用LiME抓取本机内存，然后使用Volatility直接在本地进行分析。此场景中我使用的试验内核是`Ubuntu_4_15_0-112-generic`，请参考章节[Part 1: 分析本机内存的具体步骤](#Part1)依次安装和运行程序。

Part 2: 在第二个使用场景中，我们想要对外部测试机器进行内存取证。为了避免在测试机器上下载和编译额外的程序，或破坏测试机器的环境，我们将先在本机使用LiME编译一个内核模块（对应目标机器的内核版本），然后将编译好的内核模块放入测试机器上加载以抓取内存。之后，我们将获取的内存文件传回本机，使用Volatility进行分析。此场景中我使用的试验内核是`CentOS linux-4.18.0-80.11.2.el8_0`，请参考章节[Part 2: 分析外部目标机器内存的具体步骤](#Part2)依次安装和运行程序。

Part 3: 这部分会展示Volatility一些常用的插件和功能，无论分析本机内存的场景还是外部机器的场景，这些插件都可以帮助我们进行内存取证。完成安装后可以参考章节[Part 3: Volatility2的部分功能](#Examples)。

Part 4: 这部分总结了一些在操作过程中可能遇到的问题，如果遇到类似的问题可以参考章节[Part 4: Trouble Shooting](#TroubleShooting)。不过，更希望整个操作过程顺利流畅，不遇到坑和问题:)

[[Trouble Shooting|Trouble Shooting]]: 这页总结了一些在操作过程中可能遇到的问题，如果遇到类似的问题可以参考章节[Part 4: Trouble Shooting](#TroubleShooting)。不过，更希望整个操作过程顺利流畅，不遇到坑和问题:)

---
<a name="Part1"></a>
### Part 1: 分析本机内存的具体步骤
<a name="Step1"></a>
**1. Install Linux dependencies**
    
* Ubuntu/Debian可以使用apt安装：

        $ sudo apt-get install build-essential autoconf dwarfdump git subversion pcregrep libpcre++-dev python2-dev -y   
        $ sudo apt-get install automake libtool make gcc pkg-config -y

* 其他使用yum/dnf的系统，例如Fedora, CentOS, RHEL，可以安装对应的依赖包：

        $ sudo yum install kernel-headers kernel-devel elfutils-libelf-devel libdwarf-tools pcre-devel python2-devel python2-setuptools -y   
        $ sudo yum install automake libtool make gcc pkgconfig -y

<a name="Step2"></a>
**2. Install Python dependencies**

* pip for Python2

    If pip is not installed, We could first install it with Python2：

        $ wget https://bootstrap.pypa.io/pip/2.7/get-pip.py
        $ python2 get-pip.py

* Python setuptools

    Once having pip, we can then install setuptools using the command：

        $ python2 -m pip install setuptools  
 
* yara 
    
    (a) 直接pip安装

        $ python2 -m pip install yara-python

    (b) 如果使用过程中报错，找不到，尝试直接在系统上安装yara👇

        $ sudo apt-get install yara -y

    (c) 或者从<https://github.com/VirusTotal/yara/releases>下载，然后安装
        
        $ tar -zxf yara-4.3.2.tar.gz              
        $ cd yara-4.3.2            
        $ ./bootstrap.sh             
        $ ./configure                     
        $ make             
        $ sudo make install   

* pycrypto

    (a) Download source, unzip, and install

        $ wget https://ftp.dlitz.net/pub/dlitz/crypto/pycrypto/pycrypto-2.6.1.tar.gz   
        $ tar -xvzf pycrypto-2.6.1.tar.gz   
        $ cd pycrypto-2.6.1   
        $ python2 setup.py build   
        $ sudo python2 setup.py build install   

* distorm

    (a) 直接`$ python2 -m pip install distorm3` 或者 `$ pip2 install distorm3`

    (b) 或者从<https://github.com/gdabah/distorm/releases>下载，解压，然后安装:  
        
        $ python2 setup.py build     
        $ python2 setup.py build install   

**3. (分析本机内存) 使用LiME抓取内存**

> * _这一部分针对想要获取本机的内存，并原地进行分析的情况_  
> * _可以参考[官方文档](https://github.com/volatilityfoundation/volatility/wiki/Linux)_   
> * _如果想要获取其他目标机器的内存，并传到本地进行分析，请参考 [Part 2: 分析外部目标机器内存的具体步骤](#Part2)_

* 安装内核头文件
    
        $ sudo apt install linux-headers-$(uname -r)

* Download & Compile
    
        $ git clone https://github.com/504ensicsLabs/LiME   
        $ cd LiME/src/   
        $ make   
    * Here, a compiled LKM is created
 
        <img width="258" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/18f6faa3-8337-47f1-a324-fb89bb9683fb">

* Then use insmod to load it
    
        $ sudo insmod [name].ko "path=../dump.mem format=lime timeout=0"
    > * 这里重要的是设置`format=lime timeout=0`  
    > * 等待内存转储文件`dump.mem`生成，就完成了  
    > * `dump.mem`是原始数据格式，尝试下面的命令，看到第一行的Emil就 表示格式是lime   
            
    `$ hexdump -C ~/LiME/dump.mem | head`  

    <img width="500" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/c5b85544-9bbe-4d52-873b-e9f8b7106dc3">

**4. (分析本机内存) 安装Volatility + 配置对应的profile**
* Clone from Directory  

        $ git clone https://github.com/volatilityfoundation/volatility.git  
        $ cd volatility  
        $ sudo python2 setup.py build install  

* Create module.dwarf  

        $ cd /tools/linux  
        $ make  

* Make a profile：module.dwarf + System.map  

        $ sudo zip $(lsb_release -i -s)_$(uname -r)_profile.zip ./volatility/tools/linux/module.dwarf /boot/System.map-$(uname -r)  
    > NOTE: `module.dwarf`是我们上一步make生成的，加上`/boot`目录下的`System.map`，组成了我们需要的配置文件  

* Copy profile zip to the Volatility plugin path

        $ cp [name].zip ./volatility/volatility/plugins/overlays/linux   

* Test if installation is complete and profile is configured

        $ cd volatility  
        $ python2 vol.py --info | grep $(lsb_release -i -s)  

    * 这时候应该能识别到profile文件了👇

        <img width="600" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/01403f0d-9670-45ca-951b-3ae0c04a22e2">  
    * Volatility的一些具体功能请参考[Part 3: Volatility2的部分功能](#Examples), 可以跳过 _Part 2_

---
<a name="Part2"></a>
### Part 2: 分析外部目标机器内存的具体步骤  
> * _这部分的目的是在本机用LiME生成外部目标机器可用的内核模块，直接用目标机器加载模块获取内存，不需要在目标机器上下载和编译_
> * _可以参考文档 <https://github.com/504ensicsLabs/LiME/blob/master/doc/external_modules.md>_

**1. Install Linux dependencies**  
    
* 请参考[Part 1, Step 1](#Step1)

**2. Install Python dependencies**  
    
* 请参考[Part 1, Step 2](#Step2)

**3. (分析外部机器内存) 使用LiME抓取内存**  
* 下载LiME  
        
        $ git clone https://github.com/504ensicsLabs/LiME  

* 寻找并下载目标机器的kernel source
    * [参考文档](https://github.com/504ensicsLabs/LiME/blob/master/doc/external_modules.md)中介绍了获取Ubuntu内核源码的详细步骤，还有一些其他的资源，可以参考；我试验的内核是`CentOS linux-4.18.0-80.11.2.el8_0`，下文会有详细步骤
    
    (a) CentOS  
    * 从下面的链接中下载目标版本的rpm文件（将[version]替换为CentOS对应的版本），解压，找到对应的内核源码文件夹:  
    <https://vault.centos.org/[version]/BaseOS/Source/SPackages/>   


    > * 例如，我使用`$(uname -r)`查询目标机器对应的版本号为`4.18.0-80.11.2.el8_0.x86_64`  
    > * 我以<https://vault.centos.org/>作为根目录开始搜索，在如下地址找到了对应的rpm文件  

    > <img width="600" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/032e4a07-59bf-4918-84c5-664b81190526">
  
    * 解压rpm文件，找到`linux-[version]`文件夹： 

            $ mkdir test  
            $ mv kernel-4.18.0-80.11.2.el8_0.src.rpm ./test  
            $ cd test  
            $ rpm2cpio kernel-4.18.0-80.11.2.el8_0.src.rpm | cpio -idmv  
            $ tar -xf linux-4.18.0-80.11.2.el8_0.tar.xz  
            $ cd linux-4.18.0-80.11.2.el8_0   

    * 👆`linux-4.18.0-80.11.2.el8_0` 就是我们的内核源码文件夹了 

    (b) Ubuntu

        $ git clone http://kernel.ubuntu.com/git-repos/ubuntu/ubuntu-[release].git  
        $ git tag -l  
        $ git checkout [tag]   

* 调整内核配置文件  
    * 回到目标机器，先将目标机器的`/boot/config-[version]`文件拷贝到本机刚刚下载的kernel source文件夹内(文件夹根目录)，改名为`.config`  
    * 然后在文件夹内执行`$ make olddefconfig`
    
        <img width="500" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/24e28a5d-bda0-471e-bd6d-e9130f8a416f">

* 添加正确的kernel version
    * 使用`$ make kernelrelease`查看当前下载的内核源码所对应的版本，这时候应该是没有local version后缀的   


    > 比如目标机器`$(uname -r)`显示的版本是`4.18.0-80.11.2.el8_0.x86_64`，但此时`$ make kernelrelease`显示的只是`4.18.0`  

    > <img width="500" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/fdd9fc4a-d162-44f9-a5ad-521bcc8dc917">

    * 编辑`.config`文件，添加如下部分: 

        `CONFIG_LOCALVERSION="-80.11.2.el8_0.x86_64`  
        `CONFIG_LOCALVERSION_AUTO=n`

        <img width="500" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/8fea9a13-a8b8-4af4-be06-e92f452a6f35">


    * 再尝试`$ make kernelrelease`，显示的版本应该就全了  

        <img width="500" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/84f35379-ed79-4c6e-87ad-25de0c1a5935">

    * 最后执行`$ make modules_prepare`  

* 回到`LiME/src`文件夹进行编译  

        $ cd LiME/src/  
        $ make -C ~/Desktop/test1/linux-4.18.0-80.el8/ KVER=4.18.0-80.11.2.el8_0.x86_64 M=$(pwd)  

    * 这里`~/Desktop/test1/linux-4.18.0-80.el8/`是下载的kernel source的文件夹  
    * `KVER=`后面是kernel version  

* 生成了一个编译好的`lime.ko`，放到目标机器中加载  
    * 先将上一步生成的内核模块`lime.ko`拷贝到目标机器中，加载：

            $ sudo insmod lime.ko "path=./dump.mem format=lime timeout=0"   

    * 然后等待`dump.mem`在当前文件夹中生成  

**6. (分析外部机器内存) 安装Volatility + 配置对应的profile**  
> 这步的目的是把从目标机器上获取的内存文件传输到本机，用volatility进行分析，这些步骤不需要在目标机器上执行  

* Clone from Directory 

        $ git clone https://github.com/volatilityfoundation/volatility.git
        $ cd volatility
        $ sudo python setup.py build install

* Create module.dwarf

        $ cd /tools/linux  

    * 按照下图修改`Makefile`，指向我们之前下载并配置的内核源码文件目录(comment掉原来的Makefile内容，然后参照下图修改`drawf`部分)  

        <img width="500" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/a61e6ff7-76e5-486a-8753-20d410560bf9">  

    * 然后执行`$ make`

* Make a profile zip：module.dwarf + System.map       

    * 从目标机器中找到`/boot/System.map-[version]`文件，复制到本机  

            $ sudo zip [name]._profile.zip ./volatility/tools/linux/module.dwarf System.map  

    * 注：上面`System.map`使用的是目标机器的，`module.dwarf`是上一步使用make生成的  

* Copy profile zip to the Volatility plugin path  

        $ cp [name].zip ./volatility/volatility/plugins/overlays/linux  

* Test if installation is complete and profile is configured  

        $ cd volatility  
        $ python2 vol.py --info | grep Linux  

    * 这时候应该就可以识别到Profile文件了，可以开始分析内存文件，Volatility的一些具体功能请参考[Part 3: Volatility2的部分功能](#Examples)

---
<a name="Examples"></a>
### Part 3: Volatility2的部分功能

> * In this part, we will introduce some Linux plugins of volatility to analyze the memory file we extracted (either from our local machine or some external machines)  
> * Before this step, we need to make sure the profile we built matches the target system in **Linux distribution**, **exact kernel version**, and **CPU architecture** (32-bit, 64-bit, etc)  
> * 在使用volatility的任何插件时，python命令行都需要带上`--profile=`
> * 例如下图，我确认了生成的Profile与我获取内存的内核版本一致后，在使用任何插件时都应在命令行包含`--profile=LinuxUbuntu_4_15_0-112-generic_profilex64`  

> <img width="600" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/ebc8bb2a-d195-4b29-aa97-19cde48456e8">

* Linux支持的Plugins

        $ python2 vol.py --info  | grep linux

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/6f09257e-030f-4c5a-bc9f-6a3fb36fd965">
    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/4faf4e42-1517-436b-9109-661af1f5c8d9">


* linux_psaux: 查看系统运行的程序

        $ python2 vol.py -f ../LiME/dump.mem linux_psaux --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/706e6c1c-df42-4e7f-9888-ec36f20ec1db">
    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/943635e1-e94f-4025-a482-bbdbd6497550">


* linux_netstat: 查看网络连接状态

        $ python2 vol.py -f ../LiME/dump.mem linux_netstat --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/e2eead44-6dbc-43fa-89d5-118ab13a2660">


* linux_mount: which file system were mounted

        $ python2 vol.py -f ../LiME/dump.mem linux_mount --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/6a0ffa78-fa4b-450c-b143-b73459c2a664">

* linux_mount: what kernel modules were loaded

        $ python2 vol.py -f ../LiME/dump.mem linux_lsmod --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/98815975-43ee-4422-8eee-2b8e52fbb62f">


* linux_bash: 查看Bash command history

        $ python2 vol.py -f ../LiME/dump.mem linux_bash --profile=<Profile name>
    
    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/b76db0cf-032d-4a9f-b42a-b8ddcd6cd41b">


* linux_mount: what files were opened by which processes

        $ python2 vol.py -f ../LiME/dump.mem linux_lsof --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/4d505b28-357a-4b55-ac4e-c54a065235fc">


* Check the Linux plugins scripts

        $ ls volatility/plugins/linux/
	
* Open a shell within the memory dump

        $ python2 vol.py -f ../LiME/dump.mem linux_volshell --profile=<Profile name> -v

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/7e8e9519-0c8a-4aa4-b790-06c582ca14b4">

---

<a name="TroubleShooting"></a>
### Part 4: Trouble Shooting

> 一些可能遇到的问题和解决方案，Good luck!  

* 安装yara-python时遇到openssl报错：`openssl/x509.h: No such file or directory`   

**Solution:**  
1. Try commands like `$ sudo apt-get install libssl-dev` or `$ yum install -y openssl-devel`
2. 参考解决方案：<https://stackoverflow.com/questions/17915098/openssl-ssl-h-no-such-file-or-directory-during-installation-of-git>  

***

* /bin/sh: dwarfdump: command not found

**Solution:**  
1. First try to apt-get `dwarfdump` on Debian/Ubuntu or the `libdwarf-tools` package on other distributions.
2. If failed, try to build from the [source package](https://www.prevanders.net/dwarf.html), make sure to build `libdwarf` first and then `dwarfdump`
3. CentOS参考[这篇文章](https://blog.csdn.net/Edidaughter/article/details/113647414)解决了问题

***

* Volatility make的时候出现：

    CC [M] .../volatility/tools/linux/module.o`
    MODPOST .../volatility/tools/linux/Module.symvers
    ERROR: modpost: missing MODULE_LICENSE() in .../volatility/tools/linux/module.o
    make[1]: *** [scripts/Makefile.modpost:150: .../volatility/tools/linux/Module.symvers] Error 1

**Solution:**  
1. Add `MODULE_LICENSE("GPL");` as last line in file `volatility/tools/linux/module.c`

***

* linux-header-…头文件找不到（E: Unable to locate package linux-headers）

**Solution:**  
1. 添加软件源  

    Kali可以参考：  
    <https://blog.csdn.net/qq_21774161/article/details/68070594>   
    <https://zhuanlan.zhihu.com/p/440536192>

    Ubuntu可以参考：  
    <https://blog.csdn.net/dafeigehaha/article/details/113704911>

*** 

* libpcre++-dev找不到 (Unable to locate package libpcre++-dev) 

**Solution:**  
1. 将`libpcre++-dev`改为`libpcre3-dev`

***

* 在编译内核`$ make modules_prepare`时，遇到`multiple definition of 'yylloc' error`

**Solution:**  
1. 找到产生报错的.c文件
2. 找到`YYLTYPE yylloc`那行，修改为`extern YYLTYPE yylloc`
3. 参考解决方案：      
<https://github.com/BPI-SINOVOIP/BPI-M4-bsp/issues/4>

***

* 在编译内核`$ make modules_prepare`时，遇到`New address family defined, please update secclass_map`

**Solution:**  
1. 找到报错信息中的`scripts/selinux/genheaders/genheaders.c`和`/scripts/selinux/mdp/mdp.c`, 去掉两个文件头部引用中的`#include <sys/socket.h>`
2. 找到报错信息中的`/security/selinux/include/classmap.h`, 在头文件中添加`#include <linux/socket.h>`
3. 参考解决方案：    
<https://mudongliang.github.io/2021/01/20/error-new-address-family-defined-please-update-secclass_map.html>   
<https://blog.csdn.net/zhangpengfei991023/article/details/109672491>   

***

* 在编译内核`$ make modules_prepare`时，遇到：

    /bin/sh: 1: bison: not found  
    /bin/sh: 1: flex: not found  
    /bin/sh: 1: bc: not found  

**Solution:**   
1. 遇到类似问题，直接用apt安装缺失的依赖包就可以了

***

* github.com的443端口连接不上

**Solution:**  
1. 尝试以下命令

        $ git config --global url."https://ghproxy.com/https://github.com".insteadOf https://github.com

***

* **Others**

    * 如果默认使用Python3，一些命令可能需要明确指出安装在Python2的目录下，或者安装与Python2适配的工具，例如使用：

            $ sudo apt install -y python2-dev python2-setuptools  
            $ pip2 install / python2 -m pip install  

    * 安装libelf可以参考[这篇文章](https://tinylab.org/libelf/)

    * 如果运行volatility出现类似"...address space not found..."的问题，需要检查Profile文件的生成过程是否正确

