
# Ubuntu初始软件配置与安装

## 一、软件安装 & 环境配置

[Ubuntu-Server-ESP32开发环境搭建](Ubuntu-Server-ESP32开发环境搭建.md)
[Ubuntu-Server-Git环境搭建](Ubuntu-Server-Git环境搭建.md)
[Ubuntu-Server-OpenMV-Docker配置步骤](Ubuntu-Server-OpenMV开发环境搭建.md)
[Ubuntu-Server-网络代理配置](Ubuntu-Server-网络代理配置.md)

---

## 二、网络设置

> [!info]
> ℹ️ 为了方便在 Windows 系统种使用 MobaXTerm 对 Linux-server 进行运维管理，需要设置一下 Ubuntu的静态IP地址，以方便每次进行远程连接。

### 使用Netplan进行IP地址设置

```bash

# 确定网络接口名称

ip a
```
![确定网络接口名称](server-ip-config-1.png)

```bash

# 备份原配置

sudo cp /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.backup

# 编辑配置文件

sudo nano /etc/netplan/00-installer-config.yaml
```
![编辑网络配置文件](server-ip-config-2.png)

```bash

# 生成配置

sudo netplan generate  

# 测试配置（按Enter确认）

sudo netplan try       

# 或直接应用

sudo netplan apply
```
![应用配置文件](server-ip-config-3.png)

```bash

# 查看IP地址

ip a

# 测试网络连接

ping -c 4 8.8.8.8

# 查看路由

ip route show
```

### DNS配置

> [!info]
> ℹ️ 在更新以及下载工具链时， Ubuntu 系统无法解析域名，导致更新失败。

![更新失败](server-dns-config-1.png)

1. 绕过 DNS 直接测试网络系统的连通性

```bash

# 测试 IP 连通性

ping -c 4 8.8.8.8

# 如果能通，说明网络没问题，问题在 DNS

# 如果超时，说明网络本身未连接（检查网线/Wi-Fi、路由器）

```

2. 查看系统使用的 DNS 服务器

```bash
cat /etc/resolv.conf
```
![DSN服务器](server-dns-config-2.png)

```bash
resolvectl status
```
你会看到类似输出，注意 Current DNS Server 是否为空或不可用：
```bash
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub

Link 2 (eth0)
    Current Scopes: DNS
Current DNS Server:  # <- 这里可能是空的！

       DNS Servers: 
```

3.修改 DNS 配置

```bash

# 编辑配置文件

sudo nano /etc/systemd/resolved.conf

# 取消注释并修改为公共 DNS：

DNS=8.8.8.8 8.8.4.4 1.1.1.1  # Google + Cloudflare DNS

# 或阿里云的：

# DNS=223.5.5.5 223.6.6.6

# 重启服务

sudo systemctl restart systemd-resolved
sudo systemctl enable systemd-resolved
```

4.测试 DNS 解析

```bash

# 测试解析

nslookup cn.archive.ubuntu.com

# 或

dig cn.archive.ubuntu.com

# 成功应返回 IP 地址（如 91.189.91.83）

```

5.重新尝试更新

### 更换镜像源

设置全局镜像源

```bash

# 1. 备份源文件

sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak

# 2. 编辑 sources.list（用 nano 或 vim）

sudo nano /etc/apt/sources.list

# 3. 把所有 cn.archive.ubuntu.com 替换为清华大学镜像

deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-backports main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ focal-security main restricted universe multiverse

# 其他可选中国镜像：

# 阿里云：mirrors.aliyun.com/ubuntu/

# 网易：mirrors.163.com/ubuntu/

# 中科大：mirrors.ustc.edu.cn/ubuntu/

# Ubuntu官方：http://cn.archive.ubuntu.com/ubuntu 

# 4. 检查网络

ping mirrors.tuna.tsinghua.edu.cn

```

![修改完成以后](server-ip-config-4.png)

---

## 三、个性化配置

### 终端颜色配置

```bash

# 生成默认颜色配置：

						dircolors -p > ~/.dircolors

# 编辑颜色规则： 

						nano ~/.dircolors

# 找到DIR条目并修改：

						DIR 01;36  # 目录颜色：粗体 + 青色

# 加载配置到 ~/.bashrc：

						echo 'eval "$(dircolors ~/.dircolors)"' >> ~/.bashrc
						source ~/.bashrc

```

