Welcome to the AopDemo wiki!
[AOP如何实现及实现原理](https://blog.csdn.net/qq_41701956/article/details/84427891)
[AOP面向切面编程在Android中的使用](https://www.cnblogs.com/ganchuanpu/p/8594877.html)
[AspectJ在Android中的使用](https://www.jianshu.com/p/0cf692f4a2d0)




**Demo需求：**：
* 考虑当前越来越注重隐私政策，尽量在必须时才请求用户获取权限
* 传入需要申请的权限组
* 是否忽略权限请求结果，权限组在当前场景可能不是必须的，如果是无论权限是否申请成功，忽略申请结果，继续执行任务，并且会提前解释，默认不 
  忽略
* 解释为什么需要这些权限组，如果权限组可能不是必须的，即可以忽略申请结果，会提前显示这些解释，否则中断请求时解释

------------------------------------------AspectJ在Android中的使用------------------------------------------

**AspectJ在Android中的使用**
AspectJ官方并不支持AndroidStudio开发，但官方提供了AspectTools，它包含了AspectJ编译器ajc，提供了aspectj语言的编译和织入功能，可以把aspectJ文件织入目标java代码，然后生成class文件。GitHub有开源方案利用AspectJTools和Gradle的api，编译并织入注解式的AspectJ代码。

Github开源方案：https://github.com/HujiangTechnology/gradle_plugin_android_aspectjx

**使用方法：**
1、在项目根目录的build.gradle里依赖AspectJX，插件包含了aspecttool相关功能，根据注解文件编译和织入。
`dependencies { 
        classpath 'com.android.tools.build:gradle:3.5.3'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
        //切面AspectJx
        classpath 'com.hujiang.aspectjx:gradle-android-plugin-aspectjx:2.0.8'

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }`
* * 切面AspectJx是跟gradle3.6版本不兼容，若AS升级到3.6，gradle还维持在旧版本 是正常


2.在app项目的build.gradle里应用插件,kotlin的注解插件
`apply plugin: 'android-aspectjx'`
在dependencies里加入依赖
`implementation 'org.aspectj:aspectjrt:1.8.+'`
此处还依赖了RxPermission，要使用RxPermission那就少不了Rxjava（尽管我至今还没用明白Rxjava。。悲伤）

---------------------------------------配置完成，可以开始耍了-------------------------------------------

**代码的具体实现**
1. 首先定义一个自定义注解@Permissions作为切点
`@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Permissions {
    String[] permissions();
    boolean ignoreResult() default false;
    String explain();
}`

2.接下来就是要定义切面类了，用来处理触发切面的回调
`@Aspect
public class PermissionAspect{}`
在切面类中实现申请权限的方法
**首先：**找到处理的切点
* 这里的Pointcut注解，就是切点，即触发该类的条件，
*  * *(..)  可以处理Permissions这个类所有的方法（这个也可有门道了，但是我懒，不求甚解。）
`@Pointcut("execution(@com.jinx.annotation.Permissions * *(..))")
    public void methodAnnotated() {

    }`
**其次：**处理切面
* Around是指JPoint执行前或执行后被触发，除了Around还有Before，After，AfterReturning，AfterThrowing几种方式。（注1）
* JointPoint是所有的目标方法都是连接点
`@Around("methodAnnotated()")
    public void aroundJoinPoint(ProceedingJoinPoint joinPoint) {
        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();
        Permissions annotation = method.getAnnotation(Permissions.class);//这里就获得了自定义注解并能取到参数
        //。。。。。具体实现看demo
}`

3.使用注解
* 在要切入的方法上加注解
`@Permissions(permissions = {Manifest.permission.READ_PHONE_STATE,Manifest.permission.ACCESS_WIFI_STATE},
    explain = "我需要申请设备标识，获取使用Wi-Fi等WLAN无线网络权限")
    public void askPermission(){
        Toast.makeText(MainActivity.this,"被切面方法",Toast.LENGTH_LONG).show();
    }`

4.运行Demo，大功告成

（注1）
![Aspect通知表](https://images2018.cnblogs.com/blog/1044471/201803/1044471-20180318115620213-352476902.png)
* @Before:前置通知，在目标执行之前执行通知
* @After:后置通知，目标执行之后执行通知
* @Around:环绕通知，在目标执行中执行通知，控制目标执行时机
* @AfterReturning:后置返回通知，目标返回时执行通知
* @AfterThrowing:异常通知，目标抛出异常时执行通知


 
