# 自动化运行说明

测试床使用 [PYTEST测试框架](https://github.com/pytest-dev/pytest)
实现测试例的编写和执行，sonic-test 添加了私有`conftest.py`文件来实现商业仪表相关的
[fixture](https://docs.pytest.org/en/stable/fixture.html) 功能接口, 
如`ixiahost`, `ixia_api_server_session`, `get_ixia_port_list` 等。

- [测试例运行](#测试例运行)
- [脚本工作流](#脚本工作流)

## 测试例运行

- 命令行：
同社区测试例运行方式相同，通过pytest命令行运行测试例，具体参考如下：
- 注意：所有操作都在sonic测试管理容器（docker exec -it SonicForIxia bash）
~~~
cd /var/johnar/sonic-test/tests
pytest --host-pattern accton-as7716 --testbed vms-example-ixia-1   ixia/test_ixia_demo.py 
~~~
    - host-pattern: 被测DUT名称，全部DUT列表位于example_ixia文件中
    - testbed: 测试拓扑选择，对应testbed.csv中的conf-name    
    - ixia/test_ixia_demo_32_bgp.py: 表示运行该文件下的所有测试例    

- 其他参数设置

固定参数设置可以定义在`tests/pytest.ini`中，通过`pytest –help`查看更多参数和用法

- 测试例运行方式

pytest 默认会执行该目录下所有符合 pytest 格式要求的测试例，可以使用以下不同的命令执行特定测试例
  

| 运行方式 | 命令 |
| ------- | ---------------- |
| 单个python文件中的测试例 | pytest ixia/test_case_1.py |
| 多个Python文件中的测试例 | pytest ixia/test_case_1.py ixia/test_case_2.py |
| 选择python文件中的某些测试例函数 | pytest  -k "test_case_1 or test_case_3" | 
| 通过marker选择运行测试例 | pytest  -m ‘testbgp’ | 

## 脚本工作流

### 初始化准备阶段
  
主要调用如下fixture函数并获取相关信息，为后续执行测试做准备：

- `ixiahost`

  登录api server, 创建session, 读取sonic_ixia_links.csv中拓扑连接信息，获得session句柄和仪表端口信息

- `testbed`

  根据命令行中testbed_file参数输入读取该文件内容，获得testbed相关信息，如dut名称，api server的IP地址, 测试仪表机框名称

- `duthost`

  获取Sonic主机信息，根据inventory文件内容获得dut ip, 用户名，密码

### 执行测试逻辑

根据pytest命令行调用测试例执行相应的测试逻辑

### 判断结果

通过assert来对测试结果进行判定，检查测试结果是否符合预期

### 清除操作

删除初始化过程中创建的api server session
