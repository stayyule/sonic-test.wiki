
# 可视化用例设计

- [说明](#说明)
- [拓扑及IP配置](#拓扑及IP配置)
- [图形化配置](#图形化配置)


## 说明

由测试仪向DUT 发送HopLimit为0和1的IPv6报文，目的地址为测试仪另外一个端口，预期DUT不转发

## 拓扑及IP配置

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_1.png)

## 图形化配置 

- 配置测试仪端口的DeviceGroup协议栈，添加ipv6地址

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_2.png)

- 根据拓扑配置仪表IPV6地址和Gateway

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_3.png)

- 配置验证流量命名为hoplimit_0, hoplimit_1

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_4.png)

- 流量type为IPv6状态流，流量中MAC地址和IPV地址设置会从协议栈自动更新

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_8.png)

- 设置两条流HOP Limit字段分别为0和1

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_5.png)

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_6.png)

- 完成手动配置，将ixNetwork 配置文件保存成为.ixncfg文件
 

