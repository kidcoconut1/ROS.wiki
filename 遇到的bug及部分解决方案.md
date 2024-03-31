1. 文档似乎要求学的是noetic，但是在我这里多次尝试下载失败，只能装melodic。最后发现应该是ubuntu的版本不兼容的问题。不过教程里的这些东西用melodic应该是都能做的。
2. 初学使用rosrun运行节点的时候总是失败。尝试了很多次以后发现，节点名字是要带上.cpp的。加上以后即可正常运行。
3. 用roslaunch运行launch文件也总是失败，提示包或文件不存在。最后发现，在roslaunch之前需要先source ./devel/setup.bash。这么做完再在终端roslaunch就能成功。
4. rviz中机器人的报错No transform from ... to ...。具体而言，属性是“continueous”的节点会报错而“fixed”的正常。有说是命名空间出问题的，或者缺少插件。尝试了以后还是没能解决。
5. 同样是ubuntu系统的问题。在最后一天的时候ubuntu突然连不上网了...我的ubuntu是18.04.6的，还是得按要求换成20.04的。