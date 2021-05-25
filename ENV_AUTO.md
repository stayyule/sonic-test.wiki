# 自动部署安装Testbed

## 适用范围
适用于裸服务器、EXSI安装部署（如果在EXSI等虚拟化平台上需要配置EXSI层的VSwitch的混杂模式）

## 自动部署安装镜像
镜像下载连接请发送邮件至eric.yu@keysight.com ，邮件格式如下：

主题：SONIC-TEST自动部署镜像

必填项：
```
姓名：
电话：
公司名称：
使用sonic-test的目的/项目名称
```

## 安装部署步骤
### 下载ISO，检查ISO文件md5，防止iso下载过程中出现错误，文件MD5信息：
```
文件: UBUNTU-SERVER 18.04.4-ixia-v1117-V1.iso
大小: 5718349824 字节
修改时间: 2021年2月20日, 1:21:40
MD5: AEFA7CE6145B9E71C5DC892078F7CFD1
SHA1: E6FE7A5DC9581AD93F41CBFC6F60AB46D8370DF3
CRC32: 12C74C92
```

### 定制UBUNTU系统安装
```
将下载的ISO文件通过烧录到U盘、光盘、服务器远端镜像挂载（BMC）等方式开始安装
目前支持UEFI和Legacy两种模式，推荐使用Legacy模式
在语言选择界面有30秒的时间，如果自动安装只需等待，如果需要手动安装则手工选择语言后即可手工安装。
```

### 软件部署
系统安装完成后配置网络，使用ixia/Ixia.com通过SSH登录系统，切换换到root用户下（密码Ixia.com），执行/Ixia目录下的run.sh脚本（命令 ：bash ./run.sh，最好使用ssh方式执行shell脚本，控制台直接执行shell脚本中文显示需要自行修改）

### 执行shell脚本后，配置br的ip地址将管理口和br1绑定，将业务口加入ovs-ve1 虚拟交换机

Bridge配置示例（SSH root权限下操作）

![](https://github.com/stayyule/sonic-test/wiki/image/ENV_AUTO_1.png)

OVS配置命令：ovs-vsctl add-port ovs-ve1 [业务口]

### 配置VE管理IP（SSH root权限下操作）
登录VE（用户名 密码：admin/admin），更改IP：

```
virsh console ixiave 
set ip [-h] <interface> <IP/"dhcp"> [<netmask>] [<gateway>]
reboot machine
```

### 部署验证
登录IxNetwork web UI，新建Session，验证是否可以连接虚拟机框并显示端口：
  
![image](https://github.com/stayyule/sonic-test/wiki/image/ENV_VM_2.png)

### 测试用例运行及开发
- [License](https://github.com/stayyule/sonic-test/wiki/ENV_LICENSE)
- [环境参数修改](https://github.com/stayyule/sonic-test/wiki/ENV_VARIABLE)
- [运行一个 sonic-test 脚本](https://github.com/stayyule/sonic-test/wiki/RUN_TESTCASE)
- [编写一个新的 IPv6 脚本](https://github.com/stayyule/sonic-test/wiki/WRITE_SCRIPT)
- [开发工具集成](https://github.com/stayyule/sonic-test/wiki/DEBUG)
