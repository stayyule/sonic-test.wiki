# 远端调试开发工具

- [工具介绍](#工具介绍)
- [安装](#安装)
- [运行及调试](#运行及调试)
- [常见问题](#常见问题)


## 工具介绍

Code-Server ：[code server](https://github.com/cdr/code-server) 
是 coder 公司基于微软开源的 Visual Studio Code 开发的一款产品。
Code-Server 是为开发者构建一个便捷统一的开发环境，让开发者能从任意设备、任意位置通过浏览器来进行代码的编写。

## 安装

- 在sonic测试管理容器（docker exec -it SonicForIxia bash）中安装
- 切换到当前用户的根目录： cd ~
- 下载Code-Server并安装
```
curl -fOL https://github.com/cdr/code-server/releases/download/v3.9.2/code-server_3.9.2_amd64.deb
sudo dpkg -i code-server3.9.2amd64.deb
```

- 运行
```
nohup /usr/bin/code-server --bind-addr 0.0.0.0:8080 >> code-server-log.log 2>&1 &
```

> 提示：可通过当前目录下code-server-log.log文件查看实时log。

- [增加sonic测试容器端口映射](https://www.jb51.net/article/127630.htm)

- 通过游览器输入Testbed的管理地址+端口（8080）访问Code-Server。密码查看、修改在~/.config/code-server/config.yaml
  
![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_1.png)

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_2.png)

- 登录Code-Server，在欢迎界面选择Open folder
  (选择sonic-test文件夹)。或者从Ixia指定仓库克隆，
  选择克隆仓----输入 Ixia仓库(https://github.com/stayyule/sonic-test.git) 地址

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_3.png)
  选择仓库后自动跳转到选择本地路径

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_4.png)
  code-server会自动克隆仓库，克隆后会自动提示是否打开本地目录

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_5.png)
  
- 自动跳转到Explorer视图，该视图可对远端文件进行增、删、改、查等文件级别的操作（如果没有跳转子手工选择）

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_6.png)
- 安装插件。选择扩展视图，安装Python插件（必选）

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_7.png)
- 启用插件

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_8.png)
- 修改code-server设置（以下三个配置；文件在仓库中有保存，可直接使用）

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_9.png)
![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_10.png)
![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_11.png)

## 运行及调试

- 选择要运行的脚本，选择开始按钮或者“F5”按键都可以

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_12.png)
- 进入断点后可查看当前变量信息、实时日志输出、Debug信息

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_13.png)
![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_14.png)

## 常见问题

- error vscode is not running Error: vscode is not running

![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_15.png)
> 解决：将python插件禁用后重启code-server服务，再打开python插件
 	
