# 准备工作

## 一、服务器准备

| 用途 | OS | CPU | 内存 | 磁盘 | IP | 备注 |
|--|--|--|--|--|--|--|
| 中控机 | CentOS Linux release 7.9.2009 | 8 core | 15G | 400G 1VDA 机械 | 192.168.0.220 | 虚拟机 |
| observer | CentOS Linux release 7.9.2009 | 16 core | 25G | 400G 1VDA 机械 | 192.168.0.221 | 虚拟机 |
| observer | CentOS Linux release 7.9.2009 | 16 core | 25G | 400G 1VDA 机械 | 192.168.0.223 | 虚拟机 |
| observer | CentOS Linux release 7.9.2009 | 16 core | 25G | 400G 1VDA 机械 | 192.168.0.224 | 虚拟机 |
| backup | CentOS Linux release 7.9.2009 | 4 core | 8G | 400G 1VDA 机械 | 192.168.0.222 | 虚拟机 |

## 二、软件准备

### 1、去OceanBase官网下载社区版一键安装包

> https://www.oceanbase.com/softwarecenter

> 根据自己的操作系统按需下载
img width="1231" alt="image" src="https://github.com/kanseiu/doc/assets/26081934/c64dc889-563b-472e-b423-c7b757b9427a">

## 三、资源规划

### 1、内存

> observer节点是25G内存，预留2G给操作系统，剩余23G可分给OB

### 2、磁盘

> observer节点是400G磁盘空间，其中/home的磁盘空间剩余330G，则OB的全部数据都放在/home中

> 另，需要预留10%的空间给OB运行日志和操作系统，因此可分给OB的磁盘空间大约300G

> 因为没有其他磁盘，所以OB的data和redolog都放在一起，空间比例按照2:1分配，因此为data分配200G，log分配100G

## 四、操作系统配置

### 1、创建admin用户（中控机 + observer节点）

```
# useradd -U admin -d /home/admin -s /bin/bash
	
# mkdir -p /home/admin
	
# sudo chown -R admin:admin /home/admin

# passwd admin

# 密码：自行设置

# 为admin用户设置sudo权限

# vim /etc/sudoers
	
# 添加以下内容：admin		ALL=(ALL)       NOPASSWD: ALL
```

### 2、上传OceanBase All in One安装包到服务器（中控机）

> 上传到 /home/admin/install 目录

### 3、注意操作系统时间的配置（中控机 + observer节点）

> 如果服务器不能链接外网，则需要部署一个NTP服务器，集群和这个服务器保持时间同步

> 如果可以连接外网，看看是否安装了 chrony，安装了以后可以自动同步网络时间

### 4、修改limits.conf（observer节点）

```
# sudo vim /etc/security/limits.conf

# 增加或修改以下内容

root soft nofile 655350
root hard nofile 655350
* soft nofile 655350
* hard nofile 655350
* soft stack 20480
* hard stack 20480
* soft nproc 655360
* hard nproc 655360
* soft core unlimited
* hard core unlimited
```







# OBD白屏安装单机版OB-CE4.2.1

## 1、




