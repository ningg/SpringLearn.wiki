Java语言允许通过程序化的方式间接对Class进行操作，Class文件由类装载器装载后，在JVM中将形成一份描述Class结构的元信息对象，通过该元信息对象可以获知Class的结构信息：如构造函数、属性和方法等。Java允许用户借由这个Class相关的元信息对象间接调用Class对象的功能，这就为使用程序化方式操作Class对象开辟了途径。 

#简单实例 

我们将从一个简单例子开始探访Java反射机制的征程，下面的Car类拥有两个构造函数、两个方法以及三个属性，如代码所示： 

````java

package top.ningg.spring.ioc;

/**
 * Created by guoning on 15/9/19.
 */
public class Car {

    private String brand;
    private String color;
    private int maxSpeed;

    public Car() {
    }

    public Car(String brand, String color, int maxSpeed) {
        this.brand = brand;
        this.color = color;
        this.maxSpeed = maxSpeed;
    }

    public String introduce(){
        return String.format("brand:%s, color:%s, maxSpeed:%d", brand, color, maxSpeed);
    }

    public String getBrand() {
        return brand;
    }

    public void setBrand(String brand) {
        this.brand = brand;
    }

    public String getColor() {
        return color;
    }

    public void setColor(String color) {
        this.color = color;
    }

    public int getMaxSpeed() {
        return maxSpeed;
    }

    public void setMaxSpeed(int maxSpeed) {
        this.maxSpeed = maxSpeed;
    }
}

````

通过反射，基于Class创建实例对象，代码如下：

````java

package top.ningg.spring.ioc;

import java.lang.reflect.Constructor;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

/**
 * Created by guoning on 15/9/19.
 */
public class CarOfReflect {

    public static void main(String[] args)
            throws ClassNotFoundException, NoSuchMethodException, InvocationTargetException, InstantiationException, IllegalAccessException {
        // 创建 Car 实例: 传统方式
        // Car carOfOrdinary = new Car();
        Car carOfOrdinaryWithArgs = new Car("New Brand", "Red", 100);

        // 创建 Car 实例: 反射
        Car carOfReflect = initByDefaultConst();
        String result = carOfReflect.introduce();
        System.out.println(result);

    }

    static Car initByDefaultConst()
            throws ClassNotFoundException, NoSuchMethodException, IllegalAccessException, InvocationTargetException, InstantiationException {
        // 1. 通过类加载器,获取Car的Class对象
        ClassLoader classLoader = Thread.currentThread().getContextClassLoader();
        Class clazz = classLoader.loadClass("top.ningg.spring.ioc.Car");

        // 获取Car的Class对象的其他方法:
        // Class clazz = Class.forName("top.ningg.spring.ioc.Car");
        // Class clazz = Car.class;
        // Class clazz = new Car().getClass();

        // 思考: 上述几种获取 Class 对象的方式, 哪种最优?

        // 2. 获取Car的Class中的默认构造方法,创建Car对象
        // 补充: getDeclaredConstructor((Class[])null), 使用 Class[] 是因为底层使用
        // Object[] 来匹配构造方法的输入参数, 如果使用(Class)null, 则抛出异常.
        Constructor constructor = clazz.getDeclaredConstructor((Class[]) null);
        Car car = (Car) constructor.newInstance();

        // 3. 获取Car的Class中的setter方法,设置属性
        Method setBrand = clazz.getMethod("setBrand", String.class);
        setBrand.invoke(car, "new Brand");
        Method setColor = clazz.getMethod("setColor", String.class);
        setColor.invoke(car, "Red");
        Method setMaxSpeed = clazz.getMethod("setMaxSpeed", int.class);
        setMaxSpeed.invoke(car, 1000);

        return car;
    }
}
````

这说明我们完全可以通过编程方式调用Class的各项功能，这和直接通过构造函数和方法调用类功能的效果是一致的，只不过前者是间接调用，后者是直接调用罢了。 

在ReflectTest中，使用了几个重要的反射类，分别是`ClassLoader`、`Class`、`Constructor`和`Method`，通过这些反射类就可以间接调用目标Class的各项功能了。

* 在①处，我们获取当前线程的`ClassLoader`，然后通过指定的全限定类`“top.ningg.spring.ioc.Car”`装载Car类对应的反射实例。
* 在②处，我们通过Car的反射类对象获取Car的构造函数对象`constructor`，通过构造函数对象的`newInstrance()`方法实例化Car对象，其效果等同于`new Car()`。
* 在③处，我们又通过Car的反射类对象的`getMethod（String methodName,Class paramClass）`获取属性的Setter方法对象，第一个参数是目标Class的方法名；第二个参数是方法入参的对象类型。
* 获取方法反射对象后，即可通过`invoke（Object obj,Object param）`方法调用目标类的方法，该方法的第一个参数是操作的目标类对象实例；第二个参数是目标方法的入参。 

在`CarOfReflect`代码中，粗体所示部分的信息即是通过反射方法操控目标类的元信息，如果我们将这些信息以一个配置文件的方式提供，就可以使用Java语言的反射功能编写一段通用的代码对类似于Car的类进行实例化及功能调用操作了。








