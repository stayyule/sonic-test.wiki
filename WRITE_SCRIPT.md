# 脚本书写说明

- [可视化用例设计](#可视化用例设计)
- [脚本实现](#脚本实现)


## 可视化用例设计

由测试仪向DUT 发送HopLimit为0和1的IPv6报文，目的地址为测试仪另外一个端口，预期DUT不转发

 - 拓扑及IP 配置：

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_1.png)

 - 打开IxNetwork: 

1.配置测试仪端口的DeviceGroup协议栈，添加ipv6地址

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_2.png)

2.根据拓扑配置仪表IPV6地址和Gateway

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_3.png)

3.配置验证流量命名为hoplimit_0, hoplimit_1

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_4.png)

4.流量type为IPv6状态流，流量中MAC地址和IPV地址设置会从协议栈自动更新

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_8.png)

5.设置两条流HOP Limit字段分别为0和1

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_5.png)

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_6.png)

6.完成手动配置，将ixNetwork 配置文件保存成为.ixncfg文件
 


## 脚本实现

[完整脚本]

- 用例脚本需要加载的库和变量设置

```python
# -*- coding:UTF-8 -*-

import logging
import time, os, sys
import pytest

from ixnetwork_restpy import Files
from common.reboot import logger
from common.ixia.ixia_helpers import *
from common.helpers.assertions import pytest_assert

"""
IPV4V6  8.HopLimit为0和1的报文接收
      2，如果是转发，只要HopLimit为0或1，都不能转发
"""
###############################################################
#                  Declaring Global variables
###############################################################

dut1Port1v6Mask = 64
dut2Port1v6Mask = 64

dut1dut2Port1v6addr = "2500:0:0:1::1"
dut2dut1Port1v6addr = "2500:0:0:1::2"

dut1IxiaNet = "2000:0:0:1::"
dut2IxiaNet = "2000:0:1:1::"

```

`tests/common/reboot/logger`: 日志记录

`tests/common/ixia/ixia_helpers.py`:  ixNetwork 高层封装接口

`tests/common/helpers/assertions/pytest_assert`:  脚本运行PASS, FAIL判断函数


- 准备预置条件

```python
def test_ipv6_8_2(ixiahost, testbed, duthost):
    ###############################################################
    #                   STEP1: 准备预置条件
    ###############################################################
    # 1.1 设置全局结果，默认为True, 如果中间检测点不通过，将该值更新为False
    result = True

    # 1.2 设置测试仪表IxNetwork配置文件名称，建议和测试例函数同名
    configFile = os.path.join(os.path.dirname(__file__), sys._getframe().f_code.co_name + '.ixncfg')
    logger.info(configFile)

    # 1.3 根据testbed.csv中dut列的输入值获取dut名字和ip
    dut_name1 = testbed['duts'][1]
    dut_ip1 = duthost.host.options['inventory_manager'].get_host(dut_name1).get_vars()['ansible_host']
    dut_name2 = testbed['duts'][2]
    dut_ip2 = duthost.host.options['inventory_manager'].get_host(dut_name2).get_vars()['ansible_host']

    # 1.4 获取拓扑连接信息，获得intf, vlanid, 其中intf用于配置DUT, vlanid用于更新测试仪表配置文件
    logger_msg(u'获取拓扑连接信息。')
    intf, vlanid = get_connection_info(testbed)

    # 1.5 创建Ixia session, 返回session句柄和测试环境中要使用的端口信息
    logger_msg(u'创建 Ixia Session IP。')
    session, portList = ixiahost
    
```
configfile的设置，默认和脚本放在同一个目录下，和脚本相同名称的.ixncfg文件

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_9.png)

其中步骤1.3 中DUT信息读取自表格为`ansible/files/sonic_ixia_links.csv`

![image](https://github.com/stayyule/sonic-test/wiki/image/WRITE_SCRIPT_7.png)

    Intf,vlanid=get_connection_info(testbed)

读取`sonic_ixia_links.csv`表格信息，返回`intf`,`vlanid`两个dict(),分别以`dut-port`为key,
以`interface`,`vlanid`为value

- DUT下发配置

```python
    ###############################################################
    #                   STEP2: 下发DUT配置
    ###############################################################
    logger_msg(u'配置DUT接口地址。')
    CmdList = []
    CmdList.append('enable')
    CmdList.append('configure  terminal')
    CmdList.append('interface ' + intf['dut1port1'])
    CmdList.append('ipv6 address 2000:0:0:1::1/64')
    CmdList.append('exit')
    CmdList.append('interface ' + intf['dut1to2port1'])
    CmdList.append('ipv6 address %s/%s' % (dut1dut2Port1v6addr, dut1Port1v6Mask))
    CmdList.append('no shutdown')
    CmdList.append('exit')
    CmdList.append('ipv6 route %s/%s %s' % (dut2IxiaNet,dut1Port1v6Mask,dut2dut1Port1v6addr))
    CmdList.append('end')
    ret = send_cmd(dut_ip1, configList=CmdList)
    logger_msg(ret)
    
    CmdList = []
    CmdList.append('enable')
    CmdList.append('configure  terminal')
    CmdList.append('interface ' + intf['dut2port1'])
    CmdList.append('ipv6 address 2000:0:1:1::1/64')
    CmdList.append('exit')
    CmdList.append('interface ' + intf['dut2to1port1'])
    CmdList.append('ipv6 address %s/%s' % (dut2dut1Port1v6addr, dut2Port1v6Mask))
    CmdList.append('no shutdown')
    CmdList.append('exit')
    CmdList.append('ipv6 route %s/%s %s' % (dut1IxiaNet,dut2Port1v6Mask,dut1dut2Port1v6addr))
    CmdList.append('end')
    ret = send_cmd(dut_ip2, configList=CmdList)
    logger_msg(ret)
    
    # Step2:2 登录到DUT,检测arp表项
    logger_msg(u'查看DUT arp表项')
    CmdList = []
    CmdList.append('enable')
    CmdList.append('show ip interface brief')
    ret1 = send_cmd(dut_ip1, configList=CmdList)
    logger_msg(ret1)
    ret2 = send_cmd(dut_ip2, configList=CmdList)
    logger_msg(ret2)
   
```

`send_cmd`方法需要输入`dut_ip`, 及`configList`两个参数，返回值是`configList`里面最后一条命令的回显
命令中要输出对应端口时建议使用变量输入的方式，如本例中

    CmdList.append('interface ' + intf['dut1port1'])

其中`intf['dut1port1']`就是DUT1的端口 Eth400GE31（详见`sonic_ixia_links.csv`表格配置）



- 加载仪表配置文件，配置拓扑启动协议

```python
    ###############################################################
    #                   STEP3: 测试仪表相关操作
    ###############################################################

    # 3.1: 加载仪表配置文件
    logger_msg(u'加载配置文件。')
    load_config(session, configFile)

    # 3.2: 配置license server
    logger_msg(u'配置License server信息。')
    licenseInfo = get_ixia_license(testbed, duthost)
    config_license_server(session, licenseInfo)

    # 3.3: 加载仪表端口对应的vlan, 需要更新仪表配置文件中的端口名字
    logger_msg(u'更新vlan, 虚拟机框更新vlan, 物理机框disable vlan。')
    modify_vlan(session, 'Ethernet - 001', vlanid['dut1port1'])
    modify_vlan(session, 'Ethernet - 002', vlanid['dut2port1'])

    # 3.4: 占用端口
    logger_msg(u'连接机框，开始抢占端口%s' % portList)
    reserve_port(session, portList)
    
    # 3.5: 开启协议仿真进行测试
    logger_msg(u'protocol start')
    start_protocols(session, checkstatus=False)
    time.sleep(5)
```

`load_config` : 导入IxNetwork配置文件
此部分所有用例可以复用，其中`start_protocols`有一个`checkstatus`的参数设置，
设置为True的时候，会检测所有协议状态全部为up才是pass,如果设置为FALSE,则不check状态


- 流量统计判断操作

```python
    ###############################################################
    #                STEP4: 仪表发送unicast报文
    ###############################################################
    # 6.1: 测试仪表发送流量
    logger_msg(u'Ixia测试仪表下发学习流量。')
    start_traffic(session)
    time.sleep(5)
    stop_traffic(session)
    time.sleep(2)
    logger_msg(u'Ixia测试仪表下发验证流量。')
    start_traffic(session)
    time.sleep(10)
    stop_traffic(session)

    logger_msg(u'Ixia测试仪表根据需求按照Flow统计方式定制统计结果。')
    flowStatistics = get_traffic_statistics(session, "Flow Statistics")
    for rowNumber, flowStat in enumerate(flowStatistics.Rows):
        logger_msg('\n\nSTATS: {}\n\n'.format(flowStat))
        logger_msg('\nRow:{}  TxPort:{}  RxPort:{}  TxFrames:{}  RxFrames:{} Tx Frame Rate:{} Rx Frame Rate:{}\n'.format(
            rowNumber, flowStat['Tx Port'], flowStat['Rx Port'],
            flowStat['Tx Frames'], flowStat['Rx Frames'], flowStat['Tx Frame Rate'], flowStat['Rx Frame Rate']))
        tx_rate = float(flowStat['Tx Frame Rate'])
        rx_rate = float(flowStat['Rx Frame Rate'])
        tx_frames = float(flowStat['Tx Frames'])
        rx_frames = float(flowStat['Rx Frames'])
        if tx_frames > 0 and rx_frames == 0:
            logger_msg('Check2: 流量：%s , DUT流量不转发，PASS'%flowStat['Traffic Item'])

        else:
            logger_msg('Check2:流量：%s , DUT流量转发, Failed，请检查'%flowStat['Traffic Item'],'ERROR')
            result = False
```

可以通过流名判断及对应的相关统计项根据用例设计做结果判断


- 清除DUT配置

```python
    ##############################################################
    #               STEP5: 清除配置
    ##############################################################
    logger_msg(u'清除DUT配置。')
    CmdList = []
    CmdList.append('enable')
    CmdList.append('configure  terminal')
    CmdList.append('interface ' + intf['dut1port1'])
    CmdList.append('no ipv6 address 2000:0:0:1::1/64')
    CmdList.append('exit')
    CmdList.append('interface ' + intf['dut1to2port1'])
    CmdList.append('no ipv6 address %s/%s' % (dut1dut2Port1v6addr, dut1Port1v6Mask))
    CmdList.append('no shutdown')
    CmdList.append('exit')
    CmdList.append('no ipv6 route %s/%s %s' % (dut2IxiaNet,dut1Port1v6Mask,dut2dut1Port1v6addr))
    CmdList.append('end')
    ret = send_cmd(dut_ip1, configList=CmdList)
    logger_msg(ret)
    
    CmdList = []
    CmdList.append('enable')
    CmdList.append('configure  terminal')
    CmdList.append('interface ' + intf['dut2port1'])
    CmdList.append('no ipv6 address 2000:0:1:1::1/64')
    CmdList.append('exit')
    CmdList.append('interface ' + intf['dut2to1port1'])
    CmdList.append('no ipv6 address %s/%s' % (dut2dut1Port1v6addr, dut2Port1v6Mask))
    CmdList.append('no shutdown')
    CmdList.append('exit')
    CmdList.append('no ipv6 route %s/%s %s' % (dut1IxiaNet,dut2Port1v6Mask,dut1dut2Port1v6addr))
    CmdList.append('end')
    ret = send_cmd(dut_ip2, configList=CmdList)
    logger_msg(ret)
```

为防止影响下一个用例配置，需要在每个用例之后清除dut的配置


- 结果判断

```python
   ##############################################################
    #STEP6: 设置最终结果，判断测试例是否通过
    ##############################################################
    pytest_assert(result == True, 'Test case test_ipv6_8_2 failed')
```

如果全局变量result是True,  则脚本PASS, 反之Fail, 所以在脚本中失败的地方要将全局变量result设置为False






