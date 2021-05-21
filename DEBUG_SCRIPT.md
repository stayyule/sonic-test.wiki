
# 脚本调试

- [使用远端调试开发工具](https://github.com/stayyule/sonic-test/wiki/DEBUG)配置运行环境， 运行脚本

## Debug Tips:

1. 如果报错是DUT配置部分，请在 `sonic-mgmt/tests/ixia/send_cmd_log/用例同名.txt `文件查看，里面有用例运行过程中所有下发的命令和回显，注意，这个日志文件的保存模式是 `a+`，所以多次运行的日志会叠加，可以删除文件做重置处理

2. 如果报错是IxNetwork相关，可以用web登录ixNetwork API Server，通过实时界面查看ixNetwork的端口，协议，流量状态。
ixNetwork API Server地址： 请查看[IxNetwork API Server部署说明](https://github.com/stayyule/sonic-test/wiki/ENV_HW#ixnetwork-api-server%E9%83%A8%E7%BD%B2%E8%AF%B4%E6%98%8E) ，或者运行日志中就会有对应说明

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_1.png)

- 登录界面， 默认用户名：`admin`,   密码：`admin`

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_2.png)

- 找到自动化运行对应的session，session号码会根据运行次数递增，除非重启ixNetwork API Server, 不然不会重置session ID.  如果只有自己在使用这个api server环境，一般为最新的session。

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_3.png)

- 点击IxNetwork Test对应的session,进入ixNetwork web配置界面，查看端口，协议，流量等状态。
  端口显示绿色， 表示端口正常up。
  协议启动后为绿色，表示所有协议栈启动正常， 如果有红色，或者黄色，请检查ixNetwork协议栈配置及对应DUT接口的协议状态及配置。

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_4.png)

- 流量检测，可以在traffic界面检查各个流量的状态和流量编辑的内容

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_5.png)
![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_6.png)

- 在统计界面可以看到流量的统计值

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_SCRIPT_7.png)
 

