# Android Activity的启动过程

## 前言

**在了解Activity的启动的过程的时候，我们需要先了解下面几个东西是什么，这将更加有助于你深入了解android 活动的启动机制**  
老司机绕道 

* **Activity**  
这个类大家再熟悉不过了，android最重要的组件之一，实际上它就是一个Java对象，它会被创建，同时也会被垃圾回收就只销毁，只不过它受AMS(ActivityManagerService)管理，所以它才有生命周期。

* **ActivityResult**  
Activity 管理服务端中，Activity的记录和缓存，换句话说：就是客户端启动一个Activity，AMS(ActivityManagerService)会对它进行缓存，而缓存的Activity的类型就是ActivityResult。  

* **AMS - ActivityManagerService**  
android系统服务，Android管理的服务端，用于管理Activity的各种行为，控制Activity的生命周期，派发消息事件，低内存管理等等。实现了IBinder接口，可以用于进程间的通信。  

* **ApplicationThread**  
该类实现了IBinder接口，Activity整个框架中客户端和服务端AMS（ActivityManagerService）通信的接口。同时也是ActivityThread的内部类。这样就有效的把AMS(ActivityManagerService）和ActivityThread绑在了一起。

*  **ActivityThread**  
ApplicationThread所绑定的客户端就是ActivityThread，ActivityThread这个类在Activity客户端中的作用举足轻重。
  
>	1. 它是应用程序的入口，大家都知道，Java程序的入口为main()方法，同样，当AMS（ActivityManagerService）拉起了一个新的进程，同时启动一个主线程的时候，主线程就从ActivityThread.main方法开始执行，他回初始化一些对象，然后自己进入消息等待队列，也就是Looper.looper();一旦进入loop()方法，线程就进入了死循环，再也不会退出；一直等待别人给它发消息，然后执行这个消息。这也是EDT(事件驱动模型)的原理。
>	2. 它是Activity客户端的管理类，由它来决定什么时候调用onCreate()，什么时候调用onResume()方法，当Activity发起一个请求时，比如startActivity()或者finish()的时候，它就会来除了这个请求，然后调用其它的人来做具体的事。  
 
* **Launcher**  
Android系统启动后，加载的第一个程序，是其他应用程序的入口。  
也可以简单的理解为我们看到的android桌面  

* **Instrumentation**  
这个类在Activity启动的时候以及广播注册的时候都会调用，除了跟android的测试有关之外，还是Activity管理中实际做事的人，比如说startActivity()，在某种情况下，就是调用这个类，然后调用AMS(ActivityManagerService),但是有的时候也是通过ApplicationThread去访问AMS的。  

* **PackageManagerService** 
是Android系统中最常用的服务之一。它负责系统中Package的管理，应用程序的安装、卸载、信息查询等。这只是一个很笼统的说法。  
[PackageManagerService详解点我](https://www.cnblogs.com/chenlong-50954265/p/5729553.html)



## 正文

> Activity作为android 四大组件之一,也是最基本的组件，负责用户的交互的所有功能。Activity的启动过程也并非是一件神秘的事情，接下来就简单的从源码的角度分析一下Activity的启动过程。  
根Activity一般就是指我们项目中的MainActivity，代表了一个android应用程序，一般也是在一个新的进程中启动起来。在android系统中所有的Activity组件都保存在堆栈中，我们启动一个新的Activity组件就位于上一个Activity的上面，那么我们从桌面（Launcher）打开一个APP的 是一个怎么样的过程呢，如下所示：  

    1. Launcher向ActivityManagerService发送一个启动MainActivity的请求；  

    2. ActivityManagerService首先将MainActivity的相关信息保存下来，然后向Launcher发送一个实质进入暂停的状态的请求；  
    
    3. Launcher收到暂停状态之后，就会向ActivityManagerService发送一个已经进入暂停的状态的请求，便于ActivityManagerService继续执行启动MainActivity的操作； 

    4. ActivityManagerService检查用于运行MainActivity的进程，如果不存在，则会启动一个新的进程

    5. ActivityManagerService将第（2）步保存下来的MainActivity相关信息发送个新的进程，便于该进程启动MainActivity组件
    
1. **Launcher.startActivitySafely**  

   ```java
   boolean startActivitySafely(Intent intent, Object tag) {    
        intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);    
        try {    
            startActivity(intent);    
            return true;    
        } catch (ActivityNotFoundException e) {}    
    }    
   
   ```

   > 当我们在Launcher上点击应用图标时，startActivitySafely方法会被调用。需要启动的Activity信息保存在Intent中，包括action、category等等。那么Launcher是如何获得Intent里面的这些信息呢？首先，系统在启动时会启动一个叫做PackageManagerService的管理服务，并且通过它来安装系统中的应用程序，这个过程中，PackageManagerService会对应用程序的配置文件androidManifest.xml进行解析，从而得到程序里面的组件信息（包括Activity、Service、Broadcast等），然后PackageManagerService去查询所有的action为```android.intent.action.MAIN```并且category为“android.intent.category.LAUNCHER”的Activity，然后为每一个应用程序创建一个快捷图标，并把程序信息与之关联。上述代码中，Activity的启动标志位位置为```Intent.FLAG_ACTIVITY_NEW_TASK```,便于它可以在一个新的任务战中启动。
 
2. **Activity.startActivity**  

	```java

    @Override
    public void startActivity(Intent intent, @Nullable Bundle options) {
        if (options != null) {
            startActivityForResult(intent, -1, options);
        } else {
            // Note we want to go through this call for compatibility with
            // applications that may have overridden the method.
            startActivityForResult(intent, -1);
        }
    }

	```
	> 调用startActivityForResult,第二个参数requestCode为-1，则表示Activity关闭时不需要将结果传回来。

3. **Activity.startActivityForResult**  

	```java

	public void startActivityForResult(@RequiresPermission Intent intent, int requestCode,
            @Nullable Bundle options) {
        if (mParent == null) {
            options = transferSpringboardActivityOptions(options);
            Instrumentation.ActivityResult ar =
                mInstrumentation.execStartActivity(
                    this, mMainThread.getApplicationThread(), mToken, this,
                    intent, requestCode, options);
            if (ar != null) {
                mMainThread.sendActivityResult(
                    mToken, mEmbeddedID, requestCode, ar.getResultCode(),
                    ar.getResultData());
            }
            if (requestCode >= 0) {
                // If this start is requesting a result, we can avoid making
                // the activity visible until the result is received.  Setting
                // this code during onCreate(Bundle savedInstanceState) or onResume() will keep the
                // activity hidden during this time, to avoid flickering.
                // This can only be done when a result is requested because
                // that guarantees we will get information back when the
                // activity is finished, no matter what happens to it.
                mStartedActivity = true;
            }

            cancelInputsAndStartExitTransition(options);
            // TODO Consider clearing/flushing other event sources and events for child windows.
        } else {
            if (options != null) {
                mParent.startActivityFromChild(this, intent, requestCode, options);
            } else {
                // Note we want to go through this method for compatibility with
                // existing applications that may have overridden it.
                mParent.startActivityFromChild(this, intent, requestCode);
            }
        }
    }
    
	```
	
	> 实际上是调用的```mInstrumentation.execStartActivity```来启动Activity，mInstrumentation类型为Instrumentation, Instrumentation用于监控程序和系统之间的交互操作。mInstrumentation代为执行Activity的启动操作，便于它可以监控这个交互过程。
	
	
	
	
	
	





## 感谢以下文章提供的帮助
1. [浅析Android Activity的启动过程](http://blog.csdn.net/yyh352091626/article/details/51086117#)
2. [Android之ActivityManagerService浅谈](http://blog.csdn.net/LHQJ1992/article/details/50983618)


 
