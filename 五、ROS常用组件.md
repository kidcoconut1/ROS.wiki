### TF坐标变换
TF坐标变换分为静态，动态和多坐标变换。静态与动态指的是两个坐标系之间的相对位置。我们从静态坐标变换开始。
静态坐标变换分为以下几步
> 新建功能包，添加依赖

> 编写发布方实现

> 编写订阅方实现

> 执行并查看结果

其中，依赖的功能包有：tf2、tf2_ros、tf2_geometry_msgs、roscpp rospy std_msgs geometry_msgs。
发布方的实现，同样需要先初始化ROS节点，接着创建静态坐标转换广播器**tf2_ros::StaticTransformBroadcaster**对象与坐标系信息**geometry_msgs::TransformStanped**对象，并设置后者的头信息、子级坐标系、以及子级相对父的偏移量。可以将欧拉角转换为四元数计算，最后通过广播器发布坐标系信息。
对于订阅方，初始化完成后创建**tf2_ros::Buffer**对象作为订阅节点tf2_ros::TransformListener，以某一频率接收并通过geometry_msgs::PointStamped来作为转换结果。

动态坐标变换步骤和静态坐标变换相同，但由于两个坐标的相对位置不再恒定，发布和订阅的对象变成坐标之间的相对关系。多坐标变换相当于父级坐标系统world下面有多个子级系统son1，son2。也就是多个坐标相对关系的发送。
### rosbag 和 rqt
![82d34eb84e5980b99b6320333df1326](https://github.com/kidcoconut1/ROS/assets/137392432/01d063f5-a8a7-41fa-b443-35db97cbb5e2)
 
