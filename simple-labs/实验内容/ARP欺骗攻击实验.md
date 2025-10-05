# 一、环境配置
## 1.1  攻击机与靶机
1. 攻击机：kali虚拟机
   1. IP：192.168.2.15
2. 靶机：Cent OS
   1. IP：192.168.2.16
## 1.2  使用工具
1. Ettercap
   1. Ettercap是网络嗅探器和中间人攻击工具，用于网络安全评估和渗透测试。它具有多种功能，包括嗅探、中间人攻击、ARP欺骗、会话劫持、协议分析和报告生成等。
2. wireshark
# 二、开始实验
## 2.1  弹窗界面模式
### 2.1.1  查看靶机被攻击前的ARP表
1. 在靶机CentOS中，使用`arp -a`命令查看当前靶机ARP表，结果显示如下
   ![靶机被攻击前ARP表](ComputerFoundation/计算机网络/网络安全/简易实验/实验内容/images/image.png)
### 2.1.2  启动Ettercap
1. 在攻击机kali的管理员账户中输入`sudo ettercap -G`，打开Ettercap。
   ![启动Ettercap](ComputerFoundation/计算机网络/网络安全/简易实验/实验内容/images/image-1.png)
### 2.1.3  扫描本网段所有主机的MAC信息
2. 在Ettercap启动页中选择好我们用于嗅探的接口后，点击Ettercap右上角的√
3. 接下来点击左上角的🔍scan for host，完成本网段的所有主机信息扫描。
   ![scan for host](ComputerFoundation/计算机网络/网络安全/简易实验/实验内容/images/image-2.png)
4. 下面点击左上角的Hosts List查看扫描结果，可以看到，我们已扫描到靶机192.168.2.16的MAC信息，接下来进行ARP欺骗。
   ![Hosts List位置](ComputerFoundation/计算机网络/网络安全/简易实验/实验内容/images/image-3.png)
### 2.1.4  进行ARP欺骗
1. 查看攻击机当前所在网段的网关(靶机与攻击机的网关一致)，可知当前网关为192.168.2.1
2. 在Ettercap中，分别通过“先单击选定Host List中IP地址，接着点击Add to Target1/2”方式将，网关IP和靶机IP添加为Target1与Target2.
   ![分别将网关IP和靶机IP添加为Target1与Target2](ComputerFoundation/计算机网络/网络安全/简易实验/实验内容/images/image-4.png)
3. 点击右上角的小地球MITM menu，选择ARP Poisoning，弹出的界面选择OK，开始ARP欺骗攻击。
### 2.1.5  查看靶机ARP表，观察ARP攻击结果
1. 观察靶机ARP表发现，其网关MAC地址和攻击机MAC地址相同，即ARP欺骗攻击奏效。
   ![靶机ARP表](ComputerFoundation/计算机网络/网络安全/简易实验/实验内容/images/image-5.png)
## 2.2  命令行模式

# 参考资料
[使用ettercap进行ARP欺骗攻击实验(保姆级教程)](https://blog.csdn.net/m0_74806866/article/details/134853842)