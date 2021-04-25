
## 虚拟化仪表测试床

包括虚拟化仪表IxNetwork VE和IxNetwork API Server的部署

### 测试拓扑图：

采用社区测试拓扑连接，在Testbed server中部署IxNetwork VE和IxNetwork API Server

### IxNetwork VE部署说明

- 部署方式

以VM方式部署在社区测试床Testbed Server中

- 下载链接

建议到keysight官网进行下载
https://support.ixiacom.com/support-overview/product-support/downloads-updates/ixvm 

- 开启VM: 

编辑配置文件 VE1.xml 并运行以下命令行：

```
virsh define VE1.xml 
virsh start VE1 
```
### IxNetwork API Server部署说明

- 部署方式

以容器方式部署在社区测试床Testbed Server中

- 下载链接

建议到keysight官网https://support.ixiacom.com/public/support-overview/product-support/downloads-updates/versions/68 
下载9.10或以上版本的IxNetwork Web Edition - Docker deployment，请确保该版本与硬件测试仪版本一致

- docker

建议使用Testbed server IP作为IxNetwork API Server IP，运行命令参考如下：

```
docker load -i Ixia_IxNetworkWeb_Docker_9.10.2007.146.tar 
docker run -d -p 443:443 --name apiserver --privileged=true  -u root --restart=always ixnetworkweb_9.10.2007.146_image 
```

- 环境验证：

浏览器输入IxNetwork API Server IP地址验证是否可以登录成功





