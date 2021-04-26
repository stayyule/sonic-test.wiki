
# 虚拟化仪表测试床

- [测试拓扑图](#测试拓扑图)
- [IxNetwork VE 部署](#IxNetwork-VE部署)
- [IxNetwork API Server 部署](#IxNetwork-API-Server部署)

## 测试拓扑图：

采用社区测试拓扑连接，在Testbed server中部署IxNetwork VE和IxNetwork API Server

  ![image](./image/ENV_VM_1.png)

> 图片来源：    
> 左侧拓扑基于社区拓扑[testbed-server](https://github.com/Azure/sonic-mgmt/blob/master/docs/testbed/img/testbed-server.png)，添加了IxNetwork VE和docker API Server    
> 右侧拓扑来源于社区拓扑[testbed](https://github.com/Azure/sonic-mgmt/blob/master/docs/testbed/img/testbed.png)

## IxNetwork VE部署

- 部署方式

以VM方式部署在社区测试床Testbed Server中

- 下载链接

keysight官网
[下载](https://support.ixiacom.com/support-overview/product-support/downloads-updates/ixvm)
 

- 操作步骤: 

   - 添加br1和ovs-ve1
    
    ```
    brctl addbr br1
    brctl show 
    ovs-vsctl add-br ovs-ve1
    ovs-vsctl show
    ```

   - 编辑配置文件 ixiave.xml 

    ```xml
    <domain type="kvm">     
        <name>ixiave</name>   //虚拟机名称 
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

    - 运行以下命令行：

     ```
     virsh define ixiave.xml 
     virsh start ixiave
     virsh autostart ixiave
     ```

   - 配置br的ip地址将管理口和br1绑定，将业务口加入ovs-ve1：
      
      编辑/etc/netplan下文件    
      ovs-vsctl add-port ovs-ve1 业务网口名
   
   - 登录VE，更改IP：
   
    ```
    virsh console ixiave  ---  admin/admin
    set ip [-h] <interface> <IP/"dhcp"> [<netmask>] [<gateway>]
    ```

   - 登录IxNetwork web UI，新建Session，验证是否可以连接虚拟机框并显示端口：

       ![image](./image/ENV_VM_2.png)

### IxNetwork API Server部署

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
 
   ![image](./image/ENV_HW_2.png)




