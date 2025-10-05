## 2.2  DNS挟持
### 2.2.1  修改配置文件
1. 在kali中再打开一个终端，输入`sudo vim /etc/ettercap/etter.dns`即可使用vim进入配置文件
2. 将攻击机IP地址添加到如下图中位置，这可使得靶机的网络访问转移到攻击机上，使用`:wq`保存退出。
   
### 2.2.2  启动攻击机Apache服务
1. 在root模式下，使用命令打开攻击机kali的Apache服务：`/etc/init.d/apache2 start`
### 2.2.3  开始DNS挟持
1. 打开正在运行的Ettercap，点击右上角的三个竖排点按钮，选择plugins->manage plugins
2. 双击选择攻击模式–>dns_spoof