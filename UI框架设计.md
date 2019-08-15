网上有几个不错的UI框架，都写得很不错，各位可以参考参考：

* 1.Unity-UI-Framework的设计与实现 By:王选易 Github
* 2.简单、强大的TTUIFramework By:chiuan 游戏蛮牛 （这位的设计思路是参考上面那位作者的）
* 3.设计和开发一套自动化UI框架  By:NPC燕 游戏蛮牛
这些封装度都比较高，不适合我这种新人进行学习了解，所以，此次我就从简单的UI框架开始着手设计。


在学习Siki学院中的精神之后，

* 1.设计一套用于管理UI的框架，各个UI的生成，销毁，切换，都是通过这个Manager单例来实现。各个UI间不直接联系。
* 2.所有UI都基于一个UIBase基类，每个UI的预设对应一个UIBase子类脚本，UI的基本逻辑在该类中实现，例如：_MenuView.prefab 对应 _MenuView.cs
* 3.重新实现Unity3D的消息通讯，原有SendMessage效率较低，利用订阅-发布（即观察者模式）重新设计一套通讯中心，所有UI间的通讯，
* 以及UI和游戏层的通讯，皆间接通过MessageCenter来管理。实现解耦。
* 4.以栈发方式管理UI，每次打开一个新的UI，都将它堆入栈，关闭时出栈。这个栈是一个特殊的栈，例如它可以实现，某个不在栈顶的UI，可以“TOP”到栈顶。


从项目的需求出发，利用框架去解决常见问题：

* 1）打开界面，传递参数
* 2）打开和关闭界面，播放动画
* 3）界面刷新，包括玩法上主动刷新
* 4）界面重复打开
* 5）界面显示特效
* 6）界面显示模型





UIPanel继承Monobehaviour，定义四个事件：
(1)OnEnter()
(2)OnPause()：面板停止调用【鼠标与面板交互停止
(3)OnResume():面板恢复调用【鼠标和面板交互恢复】
(4)OnExit():面板退出时调用

public abstract class UIPanel : MonoBehaviour
{
    public abstract void OnEnter();

    public abstract void OnPause();
    
    public abstract void OnResume();

    public abstract void OnExit();


}


public class MainPanel : UIPanel
{
    public override void OnEnter();


}


UIManager:

public class UIManager
{
    private static UIManager _instance;
    private Transform canvasTransform;


private Dictionary<string,string> panelPathDic;
private Dictionary<string,UIPanel> panelDic;

private Stack<UIPanel> panelStack;

public void PuShPanel(string panelType)
{
    if(panelStack == null)
    {
        panelStack = new Stack<UIPanel>();
    }

    //
    if(panelStack.Count > 0)
    {
 
    }

}




}

























通常来说：

UI逻辑大体分为两类：
* （1）UI和U交互 【商城产生，充值界面产生】
* （2）UI和后台交互【金币显示，体力显示】



UI采用堆栈管理取决于UI本身的 功能机制：
* （1）UI产生一个新UI，自己消失不见
* （2）UI产生一个新UI【比如子UI】
* （3）UI自己消失，返回刚才UI
* （4）UI自己消失

客观来说，UI的产生和消失并不算复杂，但是伴随自身行为会变得复杂。
比如：
自己产生一个新UI，自己消失不见理解为自己进栈
自己消失，产生新UI；理解为刚进栈的UI出栈。




UI层级管理：



UI动画：
主要指入场和出场动画。


特效：


例如黑屏、高斯模糊、边缘模糊，一般非全屏窗口会带一个这样的底图效果
特效和UI系统结合时，会有一些裁剪、深度、缩放等问题，需要来解决
还需要测试特效对性能的影响，可以进行性能分档，低端机降低或屏蔽特效


https://coding.net/u/huiseguiji/p/survival-game-demo/git/tree/master/Assets/Scripts


参考

https://blog.csdn.net/qq_34937637/article/details/80374387

