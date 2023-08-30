# Volatility2的部分功能

* In this part, we will introduce some Linux plugins of volatility to analyze the memory file we extracted (either from our local machine or some external machines)  
* Before this part, we need to make sure the profile we built matches the target system in **Linux distribution**, **exact kernel version**, and **CPU architecture** (32-bit, 64-bit, etc)  

* NOTE：在使用volatility的任何插件时，python命令行都需要带上`--profile=`

> 例如下图，我查看生成的Profile，确认了与我获取内存的内核版本一致后；在使用任何插件时，都应在命令行包含`--profile=LinuxUbuntu_4_15_0-112-generic_profilex64`   

  <img width="700" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/ebc8bb2a-d195-4b29-aa97-19cde48456e8">

### 查看Linux支持的Plugins

        $ python2 vol.py --info  | grep linux

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/6f09257e-030f-4c5a-bc9f-6a3fb36fd965">
    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/4faf4e42-1517-436b-9109-661af1f5c8d9">


### linux_psaux: 查看系统运行的程序

        $ python2 vol.py -f ../LiME/dump.mem linux_psaux --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/706e6c1c-df42-4e7f-9888-ec36f20ec1db">
    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/943635e1-e94f-4025-a482-bbdbd6497550">


### linux_netstat: 查看网络连接状态

        $ python2 vol.py -f ../LiME/dump.mem linux_netstat --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/e2eead44-6dbc-43fa-89d5-118ab13a2660">


### linux_mount: which file system were mounted

        $ python2 vol.py -f ../LiME/dump.mem linux_mount --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/6a0ffa78-fa4b-450c-b143-b73459c2a664">

### linux_lsmod: what kernel modules were loaded

        $ python2 vol.py -f ../LiME/dump.mem linux_lsmod --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/98815975-43ee-4422-8eee-2b8e52fbb62f">


### linux_bash: 查看Bash command history

        $ python2 vol.py -f ../LiME/dump.mem linux_bash --profile=<Profile name>
    
    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/b76db0cf-032d-4a9f-b42a-b8ddcd6cd41b">


### linux_mount: what files were opened by which processes

        $ python2 vol.py -f ../LiME/dump.mem linux_lsof --profile=<Profile name>

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/4d505b28-357a-4b55-ac4e-c54a065235fc">


### Check the Linux plugins scripts

        $ ls volatility/plugins/linux/
	
### Open a shell within the memory dump

        $ python2 vol.py -f ../LiME/dump.mem linux_volshell --profile=<Profile name> -v

    <img width="550" alt="image" src="https://github.com/XuehengWang/LiME-Volatility/assets/71973702/7e8e9519-0c8a-4aa4-b790-06c582ca14b4">