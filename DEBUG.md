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

- 切换到当前用户的根目录： cd ~
- 下载Code-Server
```
curl -fOL https://github.com/cdr/code-server/releases/download/v3.9.2/code-server3.9.2amd64.deb
sudo dpkg -i code-server3.9.2amd64.deb
```

- 运行
```
nohup /usr/bin/code-server --bind-addr 0.0.0.0:8080 >> code-server-log.log 2>&1 &
```

> 提示：可通过当前目录下code-server-log.log文件查看实时log。

- 通过游览器输入Testbed的管理地址+端口（8080）访问Code-Server。密码查看、修改在~/.config/code-server/config.yaml
  
![image](https://github.com/stayyule/sonic-test/wiki/image/DEBUG_1.png)

- 登录Code-Server，在欢迎界面选择Open folder
  (选择Sonic-mgmt文件夹)。或者从Ixia指定仓库克隆，
  选择克隆仓----输入 Ixia仓库地址选择仓库后自动跳转到选择
  本地路径code-server会自动克隆仓库，克隆后会自动提示是否打开
  本地目录
  
- 自动跳转到Explorer视图，该视图可对远端文件进行增、删改、查等文件级别的操作（如果没有跳转子手工选择）
- 安装插件。选择扩展视图，安装Python插件（必选）
- 启用插件
- 修改code-server设置（以下三个配置 文件在仓库中有保存，可直接使用）

## 运行、调试

- 选择要运行的脚本，选择开始按钮或者“F5”按键都可以
- 进入断点后可查看当前变量信息、实时日志输出、Debug信息

## 常见问题

- error vscode is not running Error: vscode is not running

> 解决：将python插件禁用后重启code-server服务，再打开python插件
 	
