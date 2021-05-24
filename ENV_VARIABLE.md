# 环境参数修改
- [运行测试环境](#运行测试环境)
- [修改inventory文件](#修改inventory文件)
- [修改testbed.csv文件](#修改testbedcsv文件)
- [修改sonic_ixia_links.csv](#修改ansiblefilessonic_ixia_linkscsv)

## 运行测试环境

```
加载sonic-mgmt 容器（如果使用的自动部署本步骤忽略）
docker load -i docker load -i sonic_mgmt_general_version.tar
docker run -ti -d -p 10022:22  --restart=always --name sonicfor-1 --privileged=true sonic_mgmt_general_version:v0910
```

```
进入sonic测试管理容器
docker exec -it SonicForIxia bash
```
注意：以下步骤操作全部都在sonic测试容器里面

## 从git同步最新框架及Demo脚本

```
cd /var/johnar
git clone https://github.com/stayyule/sonic-test.git
```
## 修改inventory文件

进入/var/johnar/sonic-test/ansible，修改以下文件：

- 打开example_ixia文件，修改DUT相关信息 
   
![image](./image/ENV_VARIABLE_1.png)

- 打开ixia文件，修改测试仪表相关信息    

![image](./image/ENV_VARIABLE_2.png)

## 修改testbed.csv文件

该文件用于添加新的测试拓扑，和社区测试环境的拓扑添加略有不同
    
![image](./image/ENV_VARIABLE_3.png)

- vm_base列为使用的测试仪表的名称，该名称对应的IP地址定义在/ansible /ixia文件中
- ptf_ip列为ixnetwork api server的IP地址
- ptf_image_name列未使用

## 修改ansible/files/sonic_ixia_links.csv

![image](./image/ENV_VARIABLE_4.png)

该文件包括了dut和测试仪表连接的拓扑信息
- interface列为dut在该conf-name下使用的端口
- ixia_port列为该连接中使用的测试仪表端口
- vlanid列为该虚拟测试仪表端口需要配置的vlan值，脚本根据conf-name和dut-port找到对应的vlanid, 更新ixnetwork配置文件中的vlan值进行虚拟化环境下的测试
