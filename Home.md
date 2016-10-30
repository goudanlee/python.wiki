 办法三：

最后一招，端口转发（当你有一台外网linux服务器时）

（1）首先：把该linux服务器占用80号端口的服务关闭；

（2）打开服务器的远程转发功能，执行以下命令：

sudo nano /etc/ssh/sshd_config

在/etc/ssh/sshd_config文件末尾加入一句：

GatewayPorts yes

然后重启SSH：sudo service ssh restart

最后一步，设置端口转发
ssh -R 80:localhost:8080 root@43.224.XXX.XXX -p 12580