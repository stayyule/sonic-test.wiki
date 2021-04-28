# 硬件仪表测试床

- [测试拓扑图](#测试拓扑图)
- [IxNetwork API Server 部署](#IxNetwork-API-Server部署说明)

## 测试拓扑图

硬件测试仪与被测设备端口一一相连

![single-dut-topology](https://github.com/Azure/sonic-mgmt/blob/master/docs/testbed/img/single-dut-topology.png)

> 图片来源于SONiC社区拓扑 https://github.com/Azure/sonic-mgmt/blob/master/docs/testbed/img/single-dut-topology.png


## IxNetwork API Server部署说明

- 部署方式

以容器方式部署在社区测试床Testbed Server中

- 下载链接

建议到keysight官网 
下载9.10或以上版本的
[IxNetwork Web Edition - Docker deployment](https://support.ixiacom.com/public/support-overview/product-support/downloads-updates/versions/68)
，请确保该版本与硬件测试仪版本一致

- docker

建议使用Testbed server IP作为IxNetwork API Server IP，运行命令参考如下：

```
docker load -i Ixia_IxNetworkWeb_Docker_9.10.2007.146.tar 
docker run -d -p 443:443 --name apiserver --privileged=true  -u root --restart=always ixnetworkweb_9.10.2007.146_image 
```

- 环境验证：

浏览器输入IxNetwork API Server IP地址验证是否可以登录成功

![image](https://github.com/stayyule/sonic-test/wiki/image/ENV_HW_2.png)