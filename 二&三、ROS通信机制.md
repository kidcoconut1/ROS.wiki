ROS的通信机制分为三种：话题通信、服务通信和参数服务器。
> 话题通信是ROS使用频率最高的通信模式。它基于**发布订阅模式**，一（多）个节点发布消息，一（多）个节点订阅消息。

> 服务通信也比较常用。它基于**请求响应模式**，即一（多）个节点A向令一个节点B发送请求，B接受处理请求后把响应结果返回A。

> 参数服务器实现的是节点之间的**数据共享**。相当于一个独立于所有节点的公共容器。

三种通信机制因其不同特点有各自的适用场景。进行数据传输时往往采用话题通信，例如雷达、里程计等**连续高频**的数据的发布与接收。与之相对的，拍照、语音识别这种**偶尔调用**且涉及逻辑处理的功能会采用服务通信。参数服务器负责的主要是节点间数据共享，比如存放机器人尺寸等参数。

### 话题通信基本操作
发布方：
设置编码。初始化节点。实例化ROS句柄（ros::NodeHandle）.实例化发布者对象（ros::Publisher）。组织被发布的数据（std_msgs::String）。设置频率。
while(ros::ok()) 循环发送。发布者.publish(被发布的数据对象)。
订阅方：
设置编码。初始化节点。实例化ROS句柄，实例化订阅者对象(ros::Subscriber)，循环接收。
ROSmaster不用实现，已事先封装完成。msg也可以自行定义，此时需要对vscode进行一定配置。

### 服务通信基本操作
前面几步类似，对象的类变成ros::ServiceServer和ros::ServiceClient。逻辑处理的函数作为参数在初始化时传递给server。客户端先等待服务器启动成功(waitForExistence())，接着组织请求数据，发送请求，处理响应。

### 参数服务器基本操作
参数服务器比较简单，采用NodeHanle中setParam("键"，值)即可设置或修改。查询操作主要如下图：

<img width="451" alt="image" src="https://github.com/kidcoconut1/ROS/assets/137392432/44f44a0e-66f6-482c-96cf-334fc0ee136f">

此外，ROS通信还有如下的常用命令：

<img width="218" alt="image" src="https://github.com/kidcoconut1/ROS/assets/137392432/e95b7d96-4e42-4e7a-80ee-a4c43f0ee4f1">

### 常用的API与头文件源文件的设置

![d52921189e3b870fbbad54b2f2cff58](https://github.com/kidcoconut1/ROS/assets/137392432/5d3fa81e-c3ff-4790-927e-1eb310cc8820)


