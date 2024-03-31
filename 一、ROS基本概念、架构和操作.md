ROS指的是机器人操作系统，通过集成大量工具、库、协议，简化对机器人的控制，提高效率，便于在多台机器上的协作。
### 基本概念
1. 节点 Node：基本执行单元。
2. 节点管理器 ROSMaster：控制中心。
3. 话题Topic：异步通信机制。
4. 消息Message：话题数据。
5. 服务Service：同步通信机制。
6. 参数parameter：全局共享词典
7. 功能包package 等。

### 基本架构
站在ROS自身实现的角度，ROS的架构可以分为三层，分别是文件系统，计算图和开源社区。

最直接能在硬盘上看到的是文件系统。其结构如图所示。

<img width="613" alt="image" src="https://github.com/kidcoconut1/ROS/assets/137392432/be05eb58-cb59-4a98-9f5e-002a95a13b62">

文件系统在运行过程中以图示化形式呈现，就得到了计算图。可以显示不同节点之间的关系。
开源社区指的是ROS在网络上的代码发布，受限于时间，暂不涉及。
### 基本操作
ROS基本操作包括创建文件夹，添加依赖，编译运行等。这里通过ROS中文件编译的完整步骤展现ROS的基本操作。

<img width="751" alt="image" src="https://github.com/kidcoconut1/ROS/assets/137392432/b77195a6-2fc0-4357-8690-99ca3e69d2dc">

当节点数目较多时，通过rosrun运行变得麻烦，可以在第一张图的launch文件夹里编写launch文件，然后通过 roslaunch 包名 launch文件名 来运行。launch文件具体语法见后文。




