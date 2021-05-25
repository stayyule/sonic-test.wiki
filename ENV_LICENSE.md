# License安装

- [激活License](#激活License)
- [验证License可以使用](#验证License可以使用)

## 激活License

- 在浏览器中输入Api Server的IP地址，登录Api Server的Web界面

- 进入License Manager
  
  点击右侧“设置”图标 -> Administration-> SYSTEM -> LICENSE MANAGER
  
  License Server设置为IxNetwork VE的地址，将license安装到IxNetwork VE上

- 在线安装License
  
  点击ACTIVATE LICENSE

![image](./image/ENV_LICENSE_1.png)

- 离线安装License
  
  点击OFFLINE OPERATIONS -> GENERATE REQUEST， 保存request文件发给Keysight Support
  
  点击OFFLINE OPERATIONS -> IMPORT LICENSE， 导入Keysight Support申请的license文件

![image](./image/ENV_LICENSE_4.png)

>该功能在9.10及以上版本支持，若使用9.10之前版本，请额外安装License Utility进行License激活。



## 验证license可以使用

- 登录IxNetwork web UI, 新建Session, 占用端口，新建Topology

![image](./image/ENV_LICENSE_2.png)

- 点击右侧设置图标->SETTINGS->License进行设置（License设置按照实际license的填写），设置成功，开始Test验证license配置是否正确

![image](./image/ENV_LICENSE_3.png)

