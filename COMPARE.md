# 硬件、虚拟化仪表测试床区别

- [拓扑](#拓扑)
- [适用场景](#适用场景)
- [配置区别](#配置区别)


## 拓扑

参见 [测试环境说明](https://github.com/stayyule/sonic-test/wiki/ENV_HW)

## 适用场景

物理硬件测试环境适用于全部功能、线速性能、时延等全部测试，软（虚拟化VE）多用于功能测试。两者的配置文件在自动化中可自动适配。

## 配置区别

环境信息中ansible/files/sonic_ixia_links.csv的vlanid列，vlanid列为该虚拟测试仪表端口需要配置的vlan值，脚本根据conf-name和dut-port找到对应的vlanid, 更新ixnetwork配置文件中的vlan值进行虚拟化环境下的测试，物理硬件测试环境的vlanid为0即可