# 适用场景说明

- [适用场景](#适用场景)
- [配置区别](#配置区别)

## 适用场景

物理硬件测试环境适用于全部功能、线速性能、时延等全部测试，软（虚拟化VE）多用于功能测试。两者的配置文件、测试脚本，可自动适配。

- [硬件测试环境](https://github.com/stayyule/sonic-test/wiki/ENV_HW)

![single-dut-topology](https://github.com/Azure/sonic-mgmt/blob/master/docs/testbed/img/single-dut-topology.png)

- [软/虚拟化测试环境](https://github.com/stayyule/sonic-test/wiki/ENV_VM)

![image](https://github.com/stayyule/sonic-test/wiki/image/ENV_VM_1.png)

## 配置区别

环境信息中`ansible/files/sonic_ixia_links.csv`的`vlanid`列
- 软（虚拟化VE）:`vlanid`列为该虚拟测试仪表端口需要配置的vlan值，脚本根据`conf-name`和`dut-port`找到对应的vlanid, 
  更新ixnetwork配置文件中的vlan值进行虚拟化环境下的测试
- 硬件测试环境: `vlanid` 为0