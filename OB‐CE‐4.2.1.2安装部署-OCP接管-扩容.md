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
<img width="500" alt="image" src="https://github.com/kanseiu/doc/assets/26081934/c64dc889-563b-472e-b423-c7b757b9427a">

## 三、资源规划

### 1、内存

> observer节点是25G内存，预留2G给操作系统，剩余23G可分给OB

### 2、磁盘

> observer节点是400G磁盘空间，其中/home的磁盘空间剩余330G，则OB的全部数据都放在/home中

> OB运行时的磁盘空间占用大致分为3部分：数据 + redolog + 运行日志

> 其中 运行日志大致分为4个种类，每种日志的每个文件最大为256M，若每种日志最大保留10个文件，且开启enable_syslog_wf，则运行日志最大占用磁盘空间为 4 * 10 * 2 * 256M = 20G

> 另，需要预留部分空间给操作系统的其进程，因此可分给OB的磁盘空间大约300G

> 因为没有其他磁盘，所以OB的data和redolog都放在一起，空间比例按照2:1分配，因此为data分配200G，log分配100G

| 磁盘占用项 | 数值 |
|--|--|
| 数据库运行日志 | 20G |
| 数据库数据 | 200G |
| redolog | 100G |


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
	
# 添加以下内容：

# admin		ALL=(ALL)       NOPASSWD: ALL
```

### 2、上传OceanBase All in One安装包到服务器（中控机）

> 上传到 /home/admin/install 目录

### 3、注意操作系统时间的配置（中控机 + observer节点）

> 如果服务器不能链接外网，则需要部署一个NTP服务器，集群和这个服务器保持时间同步

> 如果可以连接外网，看看是否安装了 chrony，安装了以后可以自动同步网络时间

### 4、配置limits.conf（中控机 + observer节点）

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
> 退出当前会话，ulimit -a验证是否生效

> 查看 /etc/security/limits.d/20-nproc.conf 文件中是否存在 nproc 的配置，若存在需同步修改该文件中 nproc 的值

### 5、配置 /etc/sysctl.conf（中控机 + observer节点）

```
sudo vim /etc/sysctl.conf

# 新增或修改以下内容

fs.aio-max-nr=1048576 # 修改内核异步 I/O 限制
net.core.somaxconn = 2048 # Socket 监听队列的最大长度，频繁建立连接需要调大该值
net.core.netdev_max_backlog = 10000 # 协议栈处理的缓冲队列长度，设置的过小有可能造成丢包   
net.core.rmem_default = 16777216 # 接收缓冲区队列的默认长度
net.core.wmem_default = 16777216 # 发送缓冲区队列的默认长度
net.core.rmem_max = 16777216 # 接收缓冲区队列的最大长度
net.core.wmem_max = 16777216 # 发送缓冲区队列的最大长度

net.ipv4.tcp_rmem = 4096 87380 16777216 # Socket 接收缓冲区的大小，分别为最小值、默认值、最大值
net.ipv4.tcp_wmem = 4096 65536 16777216 # Socket 发送缓冲区的大小，分别为最小值、默认值、最大值
net.ipv4.tcp_max_syn_backlog = 16384 # 处于 SYN_RECVD 状态的连接数
net.ipv4.tcp_fin_timeout = 15 # Socket 主动断开之后 FIN-WAIT-2 状态的持续时间
net.ipv4.tcp_max_syn_backlog = 16384
net.ipv4.tcp_tw_reuse = 1 # 允许重用处于 TIME WAIT 状态的 Socket
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_slow_start_after_idle=0 # 禁止 TCP 连接从 Idle 状态的慢启动，降低某些情况的网络延迟

vm.swappiness = 0 # 优先使用物理内存
vm.min_free_kbytes = 2097152
vm.max_map_count=655360
fs.file-max=6573688

# 系统内核dump日志存储目录，结合具体使用修改目录位置
kernel.core_pattern = /home/admin/core-dump/core-%e-%p-%t
```

### 6、关闭防火墙和SELinux（中控机 + observer节点）

```
# 关闭防火墙
sudo systemctl status firewalld
sudo systemctl disable firewalld
sudo systemctl stop firewalld

# 关闭SELinux
sudo vim /etc/selinux/config

# 将以下内容改为 disabled
SELINUX=disabled

# 查看 SELinux 状态
sudo sestatus

# 重启
```

### 7、手动关闭透明大页

> echo never > /sys/kernel/mm/redhat_transparent_hugepage/enabled


# OBD白屏部署单机版OB-CE4.2.1

## 1、软件部署规划

> 192.168.0.220（以下简称220）中控机上安装OBD，并通过OBD在192.168.0.221（以下简称221）上部署单机版OB

> 虽然应用可直连OB，但考虑到后续扩容的需求，因此在220上同时安装OBProxy，应用连接OBProxy，这样后续可在用户无感知的情况下扩容

| IP | 部署内容 |
|--|--|
| 192.168.0.220 | OBD |
| 192.168.0.220 | OBProxy |
| 192.168.0.221 | OB数据库 |

## 2、解压、安装OBD、启动OBD WEB

> 解压、安装OBD

```
# su admin

# cd install

# tar -xzf oceanbase-all-in-one-*.tar.gz && rm -rf oceanbase-all-in-one-*.tar.gz

# cd oceanbase-all-in-one/bin/

# ./install.sh

# echo "source ~/.oceanbase-all-in-one/bin/env.sh" >> ~/.bashrc
```
<img width="644" alt="image" src="https://github.com/kanseiu/doc/assets/26081934/6ab39fb5-817a-4563-8940-a74d50b93853">

> 启动 OBD WEB
<img width="617" alt="image" src="https://github.com/kanseiu/doc/assets/26081934/540d5117-05d8-42fe-a467-8e438d333e51">

> 访问白屏安装页面
<img width="1304" alt="image" src="https://github.com/kanseiu/doc/assets/26081934/73b4f36f-3885-4487-bae2-a66bff650ccb">

<img width="1301" alt="image" src="https://github.com/kanseiu/doc/assets/26081934/4062b5b3-6211-4a10-9ba2-e54e769168bc">


## 3、连接OBProxy、创建租户



