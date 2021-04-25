
# 虚拟化仪表测试床

- 测试拓扑图
- IxNetwork VE 部署
- IxNetwork API Server 部署

## 测试拓扑图：

采用社区测试拓扑连接，在Testbed server中部署IxNetwork VE和IxNetwork API Server

## IxNetwork VE部署说明

- 部署方式

以VM方式部署在社区测试床Testbed Server中

- 下载链接

keysight官网
[下载](https://support.ixiacom.com/support-overview/product-support/downloads-updates/ixvm)
 

- 开启VM: 

编辑配置文件 ixiave1.xml 

```xml
<domain type="kvm">     
    <name>ixiave1</name>   //虚拟机名称 
    <memory unit="MiB">8192</memory>   //虚拟机最大内存上线     
    <currentMemory unit="MiB">8192</currentMemory>    //虚拟机当前 内存 
    <vcpu>4</vcpu>     //cpu数量 
    <os>         
        <type arch="x86_64" machine="pc">hvm</type>         
        <boot dev="hd" />     
    </os> 
    <features>         
        <acpi />         
        <apic />         
        <pae />     
    </features> 
    <clock offset="localtime" /> 
    <on_poweroff>destroy</on_poweroff>     
    <on_reboot>restart</on_reboot>     
    <on_crash>destroy</on_crash> 
    <devices>         
        <emulator>/usr/bin/qemu-system-x86_64</emulator>   //这个 位置一般不动，，这是你的kvm安装位置 
       <disk type="file" device="disk">             
           <driver name="qemu" type="qcow2"/>             
           <source file="/home/wbox/Ixia/VE1/IxiaVE1.qcow2" />   //qcow2镜像盘位置             
           <target dev='sda' bus='virtio'/>      
           <alias name='virtio-disk0'/>         
       </disk> 
        <interface type="bridge">   
            <model type='virtio'/>          
            <source bridge="br1"/> 
        </interface>
        <interface type='bridge'>   
            <model type='virtio'/>   
            <source bridge='ovs-ve1'/>   
            <virtualport type='openvswitch'/>  
        </interface> 
        <interface type='bridge'>                 
            <model type='virtio'/>                 
            <source bridge='ovs-ve1'/>                 
            <virtualport type='openvswitch'/>         
        </interface> 
        <interface type='bridge'>                 
            <model type='virtio'/>                 
            <source bridge='ovs-ve1'/>                 
            <virtualport type='openvswitch'/>         
        </interface> 
        <interface type='bridge'>                 
            <model type='virtio'/>                 
            <source bridge='ovs-ve1'/>                 
            <virtualport type='openvswitch'/>  
        </interface> 
        <input type="mouse" bus="ps2" />  
        <serial type='pty'>    
            <target port='0'/>  
        </serial>  
        <graphics type='vnc' autoport="yes" keymap="en-us" listen="0.0.0.0"/>  
        <console type='pty'>    
            <target type='serial' port='0'/>  
        </console>     
    </devices>
</domain>
```

运行以下命令行：

```
virsh define ixiave1.xml 
virsh start ixiave1 
```

### IxNetwork API Server部署说明

- 部署方式

以容器方式部署在社区测试床Testbed Server中

- 下载链接

建议到keysight官网 
下载9.10或以上版本的
[IxNetwork Web Edition - Docker deployment](https://support.ixiacom.com/public/support-overview/product-support/downloads-updates/versions/68)
，请确保该版本与IxNetwork VE版本一致

- docker

建议使用Testbed server IP作为IxNetwork API Server IP，运行命令参考如下：

```
docker load -i Ixia_IxNetworkWeb_Docker_9.10.2007.146.tar 
docker run -d -p 443:443 --name apiserver --privileged=true  -u root --restart=always ixnetworkweb_9.10.2007.146_image 
```

- 环境验证：

浏览器输入IxNetwork API Server IP地址验证是否可以登录成功





