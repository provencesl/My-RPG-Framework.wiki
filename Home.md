My-RPG-Framework 简易架构图：

采用PureMVC类似的MVC架构，利用多种设计模式，消息模式（使用观察者模式，发布/订阅模式）来解耦各个模块。

MVC：
* 表现层（View）:游戏画面，UI
* 逻辑层（Controller）:数据接口，操作控制，AI
* 数据层（Model）:数据保存，图片，声音等


* 控制层Command
* 视图层Mediator
* 模型层Proxy

通常采用Facade,Mediator,proxy,Command来架构项目。
由SendNotification交互。

优点：强解耦，实现了MVC高度分离
缺点：增加代码量，降低执行效率，函数调用层次较深，容易找不到消息发送源。Facade作为单例接口，本应管理MVC，Model、View、Controller却提供了 getInstance()方法，让人奇怪



资源下载参考：
Unity3D 引擎制作大型RPG游戏教程205例  Hack & Slash RPG A Unity3D Game Engine Tutorial

http://www.6m5m.com/service-sid-7612.html


https://www.cnblogs.com/sols/p/8455279.html


![](https://blog.csdn.net/kdsrpg/article/details/51153694)
