# License安装

- [激活License](#激活License)
- [验证License可以使用](#验证License可以使用)

## 激活License

- 在浏览器中输入IxNetwork VE的IP地址，登录IxNetwork VE
- 点击右侧设置图标 -> Administration-> SYSTEM -> LICENSE MANAGER->ACTIVATE LICENSE
- License Server设置为localhost的地址，将license安装到IxNetwork VE上

>该功能在9.10及以上版本支持，若使用9.10之前版本，请额外安装License Utility进行License激活。

![image](./image/ENV_LICENSE_1.png)

## 验证license可以使用

- 登录IxNetwork web UI, 新建Session, 占用端口，新建Topology

![image](./image/ENV_LICENSE_2.png)

- 点击右侧设置图标->SETTINGS->License进行设置，设置成功，开始Test验证license配置是否正确

![image](./image/ENV_LICENSE_3.png)

