本章侧重于对ROS进行运行管理的语法，包括rosrun、launch(xml)和编码(C++/python)。
### ROS节点管理launch文件
launch文件的基本要素如下：
![c7ae32f184b4a56efcc8ea6938ea99a](https://github.com/kidcoconut1/ROS/assets/137392432/e4b5090a-a1d8-4962-9458-41862eb67f40)

### ROS工作空间覆盖
即不同工作空间中的功能包重名。此时配置在前的优先执行，存在安全隐患，会导致程序异常。

### 节点名称重名
有两种策略：使用命名空间(**为名字加前缀**)或名称重映射(起别名)
![e29e581f66613ebc261dd4e8a32510a](https://github.com/kidcoconut1/ROS/assets/137392432/7413cbcc-bec7-40e8-a717-ea8b696427ef)

### ROS话题名称设置
重名的话题可能要改为不同；不同名话题为了通信可能要改成相同。
![ecde4fd953584ad7235746f42c0f987](https://github.com/kidcoconut1/ROS/assets/137392432/1c7823c4-04b2-4fc1-bee6-f2a7e6eeeec1)

### ROS参数名称设置
![6b3135bb8f46ad6483bf70ed215f75e](https://github.com/kidcoconut1/ROS/assets/137392432/84574a22-ad26-4c7d-be89-007833c4359f)

### 其它
ROS元功能包：将其它包组合起来方便安装的虚包。
ROS分布式通信：多主机之间通过网络进行通信。

