Spring AOP使用动态代理技术在运行期织入增强的代码，为了揭示Spring AOP底层的工作机理，有必要对涉及到的Java知识进行学习。

Spring AOP使用了两种代理机制：

* JDK的动态代理：基于接口
* CGLib的动态代理：基于类

#带有横切逻辑的实例 

我们通过具体化代码实现上一节所介绍例子的性能监视横切逻辑，并通过动态代理技术对此进行改造。在调用每一个目标类方法时启动方法的性能监视，在目标类方法调用完成时记录方法的花费时间。 

代码清单6-2  ForumServiceImpl：包含性能监视横切代码 

````java
package top.ningg.spring.aop;

/**
 * Created by guoning on 15/9/20.
 */
public class ForumServiceImpl implements IForumService{

    @Override
    public void removeTopic(int topicId) {
        PerformanceMonitor.start("removeTopic");
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        PerformanceMonitor.end();
    }

    @Override
    public void removeForum(int forumId) {
        PerformanceMonitor.start("removeForum");
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        PerformanceMonitor.end();
    }
}
````

每个Service类和每个业务方法体的前后都执行相同的代码逻辑：方法调用前启动PerformanceMonitor，方法调用后通知PerformanceMonitor结束性能监视并给记录性能监视结果。 

PerformanceMonitor是性能监视的实现类，我们给出一个非常简单的实现版本，其代码如下：

````java
package top.ningg.spring.aop;

/**
 * Created by guoning on 15/9/20.
 */
public class PerformanceMonitor {

    // 1. ThreadLocal中保存性能监控信息
    private static ThreadLocal<MethodPerformance> threadLocal = new ThreadLocal<>();

    // 2. 启动对目标方法的性能监控
    public static void start(String method){
        MethodPerformance methodPerformance = new MethodPerformance(method);
        threadLocal.set(methodPerformance);
    }

    // 3. 结束性能监控
    public static void end(){
        MethodPerformance methodPerformance = threadLocal.get();
        methodPerformance.printPerformance();
    }

}
````

ThreadLocal是将非线程安全类改造为线程安全类的法宝，在9.2节中我们将详细介绍这个Java基础知识。PerformanceMonitor提供了两个方法：通过调用begin(String method)方法开始对某个目标类方法的监视，method为目标类方法的全限定名；而end()方法结束对目标类方法的监视，并给出性能监视的信息。这两个方法必须配套使用。 

用于记录性能监视信息的MethodPerformance类的代码如所示：

````java
package top.ningg.spring.aop;

/**
 * Created by guoning on 15/9/20.
 */
public class MethodPerformance {

    private long start;
    private long end;
    private String serviceMethod;

    public MethodPerformance(String serviceMethod){
        this.serviceMethod = serviceMethod;
        // 1. 记录目标方法开始执行的时间
        start = System.currentTimeMillis();
    }

    public void printPerformance(){
        // 2. 记录目标方法执行完成的时间
        end = System.currentTimeMillis();

        // 3. 计算并输出方法的执行时间
        long elapse = end - start;
        System.out.println(serviceMethod + "运行花费时间:" + elapse + "毫秒");

    }


}
````

通过下面的代码测试拥有性能监视能力的ForumServiceImpl业务方法：

````java
package top.ningg.spring.aop;

/**
 * Created by guoning on 15/9/20.
 */
public class ForumServiceTest {
    public static void main(String[] args) {
        IForumService forumService = new ForumServiceImpl();
        forumService.removeForum(11);
        forumService.removeTopic(12);
    }
}
````

我们得到以下输出信息： 

> removeForum运行花费时间:502毫秒
> removeTopic运行花费时间:202毫秒

当某个方法需要进行性能监视，就必须调整方法代码，在方法体前后分别添加上开启性能监视和结束性能监视的代码。这些非业务逻辑的性能监视代码破坏了ForumServiceImpl业务逻辑的纯粹性。我们希望通过代理的方式，将业务类方法中开启和结束性能监视的这些横切代码从业务类中完全移除。并通过JDK动态代理技术或CGLib动态代理技术将横切代码动态织入到目标方法的相应位置。 

#JDK动态代理 

JDK 1.3以后，Java提供了动态代理的技术，允许开发者在运行期创建接口的代理实例。在Sun刚推出动态代理时，还很难想象它有多大的实际用途，现在我们终于发现动态代理是实现AOP的绝好底层技术。 

JDK的动态代理主要涉及到java.lang.reflect包中的两个类：Proxy和InvocationHandler。其中InvocationHandler是一个接口，可以通过实现该接口定义横切逻辑，并通过反射机制调用目标类的代码，动态将横切逻辑和业务逻辑编织在一起。 

而Proxy利用InvocationHandler动态创建一个符合某一接口的实例，生成目标类的代理对象。这样讲一定很抽象，我们马上着手使用Proxy和InvocationHandler这两个魔法戒对上一节中的性能监视代码进行革新。 

首先，我们从业务类ForumServiceImpl中删除性能监视的横切代码，使ForumService2Impl只负责具体的业务逻辑，如代码清单6-5所示：

````java
package top.ningg.spring.aop;

/**
 * Created by guoning on 15/9/20.
 */
public class ForumService2Impl implements IForumService{

    @Override
    public void removeTopic(int topicId) {
        try {
            Thread.sleep(200);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void removeForum(int forumId) {
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
````

从业务类中移除的性能监视横切代码当然不能漂浮在空气中，它还得找到一个安身之所，InvocationHandler就是横切代码的安家乐园，我们将性能监视的代码安置在PerformanceHandler中，如代码清单6-6所示： 

````java
package top.ningg.spring.aop;

import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;

/**
 * Created by guoning on 15/9/20.
 */

// 1. 实现 InvocationHandler, 通过反射获取对象内部的方法
public class PerformanceHandler implements InvocationHandler {

    private Object target;

    // 2. 目标业务类
    public PerformanceHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        // 3. 开启性能监控
        PerformanceMonitor.start(target.getClass().getName() + "." + method.getName());
        // 4. 利用反射, 执行业务方法
        Object object = method.invoke(target, args);
        // 5. 结束性能监控
        PerformanceMonitor.end();
        return object;
    }
}
````

横切代码只出现一次，而不是原来那样星洒各处。method.invoke()语句通过Java反射机制间接调用目标对象的方法，这样InvocationHandler的invoke()方法就将横切逻辑代码和业务类方法的业务逻辑代码编织到一起了，所以我们可以将InvocationHandler看成是一个编织器。下面，我们对这段代码做进一步的说明。 

首先，我们实现InvocationHandler接口，该接口定义了一个 `invoke(Object proxy, Method method, Object[] args)` 的方法：

* proxy是最终生成的代理实例，一般不会用到；
* method是被代理目标实例的某个具体方法，通过它可以发起目标实例方法的反射调用；
* args是通过被代理实例某一个方法的入参，在方法反射调用时使用。 

此外，我们在构造函数里通过target传入希望被代理的目标对象，如②处所示，在InvocationHandler接口方法invoke(Object proxy, Method method, Object[] args)里，将目标实例传给method.invoke()方法，调用目标实例的方法，如③所示。
 
下面，我们通过Proxy结合PerformanceHandler创建ForumService接口的代理实例，如代码清单6-7所示：



 
