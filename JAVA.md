

Java：源码（`.java`）→ 编译成字节码（`.class`）→ JVM（Java 虚拟机） 解释执行字节码 →（热点代码）JIT 编译成机器码 → CPU 直接执行





### 安装JDK

JDK（Java Development Kit：Java开发者工具包) 是开发Java程序的基石，必须安装JDK才能开发Java代码



1、下载的jdk-21

2、添加环境变量，变量名JAVA_HOME，变量值为 JDK安装路径

<img src="./assets/image-20261117225552294.png" alt="image-20261117225552294" style="zoom:50%;" />



3、添加环境变量，在环境变量`path`中追加一个值 `%JAVA_HOME%\bin`

<img src="./assets/image-20261117225633317.png" alt="image-20261117225633317" style="zoom:50%;" />



4、验证配置：打开新CMD，输入 `java -version` ，显示版本信息即成功

![image-20261117225703340](./assets/image-20261117225703340.png)





### 安装IDEA

2026.4.1版本的idea,默认集成JDK26, 生成的主方法不适配JDK21, 我们可以通过如下操作修改

<img src="./assets/image-20261117230807684.png" alt="image-20261117230807684" style="zoom: 25%;" />

<img src="./assets/image-20261117230824318.png" alt="image-20261117230824318" style="zoom: 50%;" />

<img src="./assets/image-20261117230839286.png" alt="image-20261117230839286" style="zoom:50%;" />





### IDEA快捷键

| 快捷键                            | 功能效果               |
| --------------------------------- | ---------------------- |
| Ctrl+C　Ctrl+V　Ctrl+X            | 复制　粘贴　剪切       |
| Ctrl+Z　Ctrl+Y                    | 撤销　反撤销           |
| main/psvm、sout、…                | 快速键入相关代码       |
| Ctrl + D                          | 复制当前行数据到下一行 |
| Ctrl + ALT + L                    | 格式化代码             |
| ALT + SHIFT + ↑ , ALT + SHIFT + ↓ | 上下移动当前代码       |
| Ctrl + / , Ctrl + Shift + /       | 单行注释，多行注释     |





### 项目结构

IDEA通过分层管理代码，结构如下：

Project（工程）：顶级组织单元，在我们开发中经常是一个项目一个工程

Module（模块）：项目的子单元，对应一个项目中的独立业务



Package（包）：

- 用于给类划分文件夹
- 模块内分类管理代码，命名规范为「公司域名倒写 + 业务名称」（如 com.itheima.demo）这么做是为了防止重名



Class（类）：Java代码的最小单元，所有代码写在类中

<img src="./assets/image-20261120103404500.png" alt="image-20261120103404500" style="zoom: 67%;" />



按照如下步骤在IDEA中创建代码结构

1. 创建一个`Empty Project`，命名为`java_base`
2. 将工程对应JDK版本设置为`21`
3. 在项目中创建一个今天代码的模块，命名为`day01`
4. 在模块的`src目录`下新建一个包命名为`com.itheima.a_quickstart`
5. 在包下创建一个类命名为`Demo1`

<img src="./assets/image-20261117233848289.png" alt="image-20261117233848289" style="zoom: 80%;" />

<img src="./assets/image-20261120100914402.png" alt="image-20261120100914402" style="zoom:67%;" />

记得取消 IDEA 的「紧凑中间包」（Compact Middle Packages）功能。它把中间没有其他内容、只有一个子包的层级合并显示。

打开效果如图：

![image-20261117234014800](./assets/image-20261117234014800.png)



![image-20261120101123951](./assets/image-20261120101123951.png)





### 运行程序

Demo1.java

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

```
Hello, Java!
我的年龄是：18
```

1.  `public class Demo1 {`：定义一个叫 `Demo1` 的类。Java 的代码都要放在类里面。类名必须和文件名一致（`Demo1.java`），`public` 表示公开。`{` 到最后的 `}` 是这个类的范围。
3. `public static void main(String[] args) {`：这是程序的入口。运行时 Java 从这里开始，一行一行往下执行。
   - `public`：公开，Java 虚拟机才能调用它。
   - `static`：不用先创建对象就能直接调用。
   - `void`：没有返回值。
   - `main`：固定的名字，Java 就认这个名字。
   - `String[] args`：接收命令行参数的字符串数组。





点击运行按钮时发生了什么

<img src="./assets/image-20261120112941752.png" alt="image-20261120112941752" style="zoom:80%;" />

顶部的运行按钮是 Current File 模式，运行的是当前打开的文件，也就是 Demo2.java。IDEA 会：



1、用 javac 把 src 下的 .java 编译成 .class，输出到 day01\out 目录。

<img src="./assets/image-20261120113126348.png" alt="image-20261120113126348" style="zoom:50%;" />

2、JVM启动并加载`com.itheima.b_package`下 `Demo2`这个类。

3、JVM 只找 `public static void main(String[] args)`进行调用，之后代码从这个方法的第一行开始执行

```
day01\src
└─ com\itheima
   ├─ a_quickstart\Demo1.java      ← 有 main，可单独运行
   └─ b_package
      ├─ model\User.java           ← 没有 main，只是被调用
      ├─ model\Address.java        ← 没用到，不会被执行
      └─ Demo2.java                ← 有 main，当前入口
```



下拉框（Current File ▾）可以创建固定的 Run Configuration，指定 Main class。以后不管当前打开哪个文件，点运行都会执行那个类。

<img src="./assets/image-20261120113643817.png" alt="image-20261120113643817" style="zoom:80%;" />





### 变量

变量的定义格式：数据类型  变量名 =  数据值

![image-20261118091729000](./assets/image-20261118091729000.png)



字面量

现实中数据在程序中的写法称之为字面量

| 常用数据 | 生活中的写法 | 程序中               | 说明                                      |
| -------- | ------------ | -------------------- | ----------------------------------------- |
| 整数     | 666，-88     | `666`，`-88`         | 写法一致                                  |
| 小数     | 13.14，-5.21 | `13.14`，`-5.21`     | 写法一致                                  |
| 字符     | A，0，我     | `'A'`，`'0'`，`'我'` | 程序中必须使用单引号，有且仅能一个字符    |
| 字符串   | HelloWorld   | `"HelloWorld"`       | 程序中必须使用双引号，内容可有可无        |
| 布尔值   | 真、假       | `true`、`false`      | 只有两个值：`true` 代表真，`false` 代表假 |
| 空值     | -            | 值是：`null`         | 代表不存在、什么都没有的意思              |







### 数据类型

| 类别           | 数据类型         | 内存占用（字节） | 数据范围                                               |
| -------------- | ---------------- | ---------------- | ------------------------------------------------------ |
| 整型           | `byte`           | 1                | -128 ～ 127                                            |
| 整型           | `short`          | 2                | -32768 ～ 32767                                        |
| 整型           | `int`（默认）    | 4                | -2147483648 ～ 2147483647（约 ±21 亿）                 |
| 整型           | `long`           | 8                | -9223372036854775808 ～ 9223372036854775807（19 位数） |
| 浮点型（小数） | `float`          | 4                | 1.401298 × 10⁻⁴⁵ ～ 3.4028235 × 10³⁸                   |
| 浮点型（小数） | `double`（默认） | 8                | 4.900000 × 10⁻³²⁴ ～ 1.797693 × 10³⁰⁸                  |
| 字符型         | `char`           | 2                | 0 ～ 65535                                             |
| 布尔型         | `boolean`        | 1（原图标注）    | `true`、`false`                                        |



数据范围决定了类型自动转换的方向：`byte , short ,char) -> int → long → float → double`

若反向，则要手动指定

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
        int a = 10;
        byte b = (byte) a; // 将a从int类型强行转换成byte类型，再赋值给b
        System.out.println(b);
    }
}
```

 





### 分支、循环



#### if分支

![image-20261118100414145](./assets/image-20261118100414145.png)

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
        
        //需求3: 根据考试成绩score打印考试奖励
        //[95,100]  山地自行车一辆
        //[90,95)   游乐场玩一次
        //[80,90)   变形金刚玩具一个
        //[0,80)   胖揍一顿
        //其它值    分数错误
        
        double score = -95.5;
        if (score >= 95 && score <= 100) {
            System.out.println("山地自行车一辆");
        } else if (score >= 90 && score < 95) {
            System.out.println("游乐场玩一次");
        } else if (score >= 80 && score < 90) {
            System.out.println("变形金刚玩具一个");
        } else if (score >= 0 && score < 80) {
            System.out.println("胖揍一顿");
        } else {
            System.out.println("分数错误");
        }
    }
}
```





#### switch分支

<img src="./assets/image-20261118100941164.png" alt="image-20261118100941164" style="zoom:80%;" />

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
       int month = 3;

       // 表达式类型：byte、short、int、char、String、枚举类型
       switch (month) {
           case 12, 1, 2:
                System.out.println("冬季");
                break;
           case 3, 4, 5:
                System.out.println("春季");
                break;
           case 6, 7, 8:
                System.out.println("夏季");
                break;
           case 9, 10, 11:
                System.out.println("秋季");
                break;
           default:
                System.out.println("月份不合法");
       }
    }
}
```





#### for循环

![image-20261118101642029](./assets/image-20261118101642029.png)

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
        int sum = 0;  //定义累加器
        for (int i = 1; i <= 10; i++) {
            sum += i;
        }
        System.out.println(sum);
    }
}
```





#### while循环

条件为`true`时执行循环体，条件为`false`时结束

![image-20261118101759457](./assets/image-20261118101759457.png)

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
       // 已知有一张足够大的纸, 厚度是0.1毫米, 现在要求对折,请问折多少次可以超过珠峰高度

        int count = 0;         // 记录折叠次数
        double paper = 0.0001; // 记录纸张厚度

        while (paper <= 8848.86) {
            paper *= 2; // 折叠一次厚度翻倍
            count++ ;
        }
        System.out.println("折叠次数为:" + count + "可以超过珠峰高度, 目前纸张厚度为:" + paper + "米");
    }
}
```





#### break、continue

```java
/*
跳转关键字
    break: 跳出并结束当前所在循环的执行
    continue: 用于跳出当前循环的本轮执行，直接进入循环的下一轮执行
 */
public class Demo4 {
    public static void main(String[] args) {
        //break: 跳出并结束当前所在循环的执行
        for (int i = 0; i < 10; i++) {
            if (i == 5) {
                break; //当i=5的时候 结束循环
            }
            System.out.println(i);
        }

        //continue: 用于跳出当前循环的本轮执行，直接进入循环的下一轮执行
        for (int i = 0; i < 10; i++) {
            if (i == 5) {
                continue; //当i=5的时候 结束打印5的这一次, 继续下一次
            }
            System.out.println(i);
        }
    }
}
```





### 键盘录入



`java.util.Scanner`是 Java 提供的键盘录入类，用于获取用户从键盘输入的字符串、整数、小数等数据

常用方法：`next()`（字符串）、`nextInt()`（整数）、`nextDouble()`（小数）

```java
package com.itheima.a_quickstart;

import java.util.Scanner;

public class Demo1 {
    public static void main(String[] args) {
        // 创建Scanner对象,System.in表示从键盘输入
        Scanner sc = new Scanner(System.in);

        // 提示用户输入
        System.out.print("请输入字符串:");
        String name = sc.next();

        System.out.print("请输入整数:");
        int number = sc.nextInt();

        System.out.print("请输入小数:");
        double d = sc.nextDouble();

        // 使用输入的数据
        System.out.println("您输入的字符串是:" + name);
        System.out.println("您输入的整数是:" + number);
        System.out.println("您输入的小数是:" + d);
    }
}
```





### 方法



#### 定义与调用

![image-20261118104905495](./assets/image-20261118104905495.png)

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
        //调用方法获取10和20的和,并在main方法中打印
        int res = getSum(10, 20);
        System.out.println(res);
    }
    //需求: 定义一个方法，能够计算任意两个整数的和,并返回计算结果
    public static int getSum(int a, int b) {
        //明确的使用return 返回具体的内容
        return a + b;
    }
}
```





#### 方法重载

在同一个类中，允许存在多个"方法名相同但参数列表不同”的方法。

参数列表的不同体现在：类型、数量、顺序这三个维度上。

用同样的方法名实现”相似功能“（"计算两个数的和" "计算三个数的和”），减少记忆多个方法名的成本。

调用方法的时候，Java虚拟机根据传入参数的不同来区分同名的方法

比如 JDK 提供的`print()`方法

<img src="./assets/image-20261118110007682.png" alt="image-20261118110007682" style="zoom:80%;" />

```java
package com.itheima.a_quickstart;

public class Demo1 {
    public static void main(String[] args) {
        System.out.println(add(1, 2));
        System.out.println(add(1, 2, 3));
        System.out.println(add(1, 2, 3, 4));
        System.out.println(add(1.5, 2.5));
    }

    //需求: 定义三个方法,分别实现2个int数相加, 3个int数相加, 4个int数相加的功能
    public static double add(int b, double a) {
        return a + b;
    }

    public static double add(double a, int b) {
        return a + b;
    }

    public static double add(double a, double b) {
        return a + b;
    }

    public static int add(int a, int b) {
        return a + b;
    }

    public static int add(int a, int b, int c) {
        return a + b + c;
    }

    public static int add(int a, int b, int c, int d) {
        return a + b + c + d;
    }
}
```





### 面向对象

类是对象的模板，对象是类的具体实现，Java必须先定义类（模板），然后根据模板产生对象。



1、定义类，在类中定义属性和方法，语法格式如下:

```
public class 类名{
    //属性 --> 使用成员变量来记录
    //行为 --> 使用成员方法来描述
}
```

2、使用类创建对象，给对象的属性赋值，然后调用对象的方法：

```
类名 对象名 = new 类名()
```

使用对象：

```
往对象中存储数据 ====>   对象名.属性名= 数据;
取对象中的数据 ===>  对象名.属性名
使用对象的行为
返回值类型 变量名 = 对象名.方法名(对参数列表赋值);
```



this关键字用于在方法中调用本对象的成员属性。

new关键字用于创建对象。



```java
package com.itheima.a_quickstart;

class Student {
    // 属性（成员变量）：描述特征
    String name;
    int age;
    double score;

    // 方法：描述行为
    public void study() {
        //1. this关键字用于在方法中调用本对象的成员属性
        System.out.println(this.name + "正在学习Java！");
    }

    public void takeExam() {
        System.out.println(this.name + "参加考试，成绩是" + this.score + "分！");
    }
}

public class Demo1 {
    public static void main(String[] args) {
        //2. 使用类创建对象，给对象的属性赋值，然后调用对象的方法
        Student s1 = new Student();
        s1.name = "张三";
        s1.age = 18;
        s1.score = 92.5;
        s1.study(); // 输出：张三正在学习Java！
        s1.takeExam(); // 输出：张三参加考试，成绩是92.5分！

        // 再创建一个学生对象（复用Student类）
        Student s2 = new Student();
        s2.name = "李四";
        s2.age = 19;
        s2.score = 88.0;
        s2.study(); // 输出：李四正在学习Java！
    }
}
```





#### 封装

仅隐藏成员变量这一体现

1、private修饰的成员变量仅能在当前类内部访问

2、类中提供public修饰的setter方法来对属性进行赋值

3、类中提供public修饰的getter方法来获取属性值

```java
package com.itheima.a_quickstart;

class Student {
    // 1. 使用private关键字修饰成员变量
    private String name;

    // 2. 在当前类中提供public修饰的setter方法来对属性进行赋值
    public void setName(String name) {
        // 校验：姓名不能为null或空字符串
        if (name != null && !name.equals("")) {
            this.name = name; // this.name指当前对象的name属性，避免与参数名冲突
        } else {
            System.out.println("姓名不能为空！");
        }
    }

    // 3. 在当前类中提供public修饰的getter方法来获取值
    public String getName() {
        return this.name;
    }

}

public class Demo1 {
    public static void main(String[] args) {
        Student s1 = new Student();
        s1.setName("张三");   //s1.name = "张三";

        //单独获取属性值
        System.out.println(s1.getName());
    }
}
```





#### 构造器

除了调用对象的setter方法给属性赋值，还可以使用构造器一次给多个属性赋值，不像setter方法那么繁琐。

1、方法名必须和类名保持一致

2、方法没有返回值，也不能使用void修饰

3、new对象的时候，通过变量的传递给对象属性赋值

<img src="./assets/image-20261118155747298.png" alt="image-20261118155747298" style="zoom:80%;" />

```java
package com.itheima.a_quickstart;

class Student {
    private String name;
    private int age;

    //构造器(无参)
    public Student() {}

    //构造器(有参数)
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }


    public String getName() {
        return this.name;
    }

    public int getAge() {
        return age;
    }

}

public class Demo1 {
    public static void main(String[] args) {
        //使用构造器在创建对象的时候直接进行赋值
        Student student = new Student("张三", 19);
        System.out.println(student.getName());
        System.out.println(student.getAge());
    }
}
```





#### 内存划分

线程：想象成一个正在干活的人

内存分为5个区域：

- 方法区：线程共用，说明区域，记录了代码中类的信息和方法调用方式
- 堆：线程共用，new创建的对象数据放这里
- 虚拟机栈：线程私有，相当于这个人面前的工作记录，每进入一个函数，就在栈里加一条函数记录，记录就是“栈帧”，内容里记着调用参数、局部变量等。进入新的方法就把新记录叠上去，执行完毕后就拿走上面那张。
- 程序计数器：线程私有，记录线程执行到哪条字节码。
- 本地方法栈：线程私有，Java有时会调用C++实现的 native 方法，这部分的执行也需要进行记录



以一段代码执行为例，图示在后面

```Java
// 定义一种对象：Box（盒子）
class Box {
    int n;  // 每个 Box 对象都有一个整数 n，默认是 0
}

public class Main {
    public static void main(String[] args) {
        demo();  // 程序从 main 开始，然后调用 demo
    }

    static void demo() {
        Box b = new Box();  // 创建一个 Box 对象
        grow(b);           // 把这个对象的引用传给 grow
    }

    static void grow(Box p) {
        p.n = 2;           // 把这个对象的 n 改成 2
    	System.nanoTime();   // 第 5 步：正在执行这个调用
	}                       // 调用返回后，grow 才能结束
}
```



进入 demo()，demo 被调用，虚拟机栈里多了一张调用记录，也就是栈帧。

<img src="./assets/image-20261119101536577.png" alt="image-20261119101536577" style="zoom: 67%;" />

new Box()：创建对象，b 保存引用 #1；真正的 Box 对象和它的字段 n 在堆里。

<img src="./assets/image-20261119101643372.png" alt="image-20261119101643372" style="zoom:67%;" />

grow(b)：再调用一个方法，grow 的栈帧压在上面；参数 p 和变量 b 指向同一个 Box 对象。

<img src="./assets/image-20261119101750070.png" alt="image-20261119101750070" style="zoom:67%;" />

p.n = 2：修改对象，改的是堆里对象的 n；两个引用看到的都是这个对象。

<img src="./assets/image-20261119101919953.png" alt="image-20261119101919953" style="zoom:67%;" />

native 调用：执行本地实现，执行本地实现时用到本地方法栈；此时 JVM 程序计数器的值未定义。

<img src="./assets/image-20261119102132571.png" alt="image-20261119102132571" style="zoom:67%;" />

grow 返回：它的栈帧退出，grow 的调用记录消失了；demo 的 b 仍指着对象，所以对象继续存在。

<img src="./assets/image-20261119102217919.png" alt="image-20261119102217919" style="zoom:67%;" />

demo 返回：示例中的引用消失，假设没有其他可达引用，这个 Box 已可被 GC 回收，但不保证立刻回收。

<img src="./assets/image-20261119102339220.png" alt="image-20261119102339220" style="zoom:67%;" />

之后的一次 GC，GC 在这里回收了 Box；类信息不会因为一次方法返回就一起消失。

<img src="./assets/image-20261119102505073.png" alt="image-20261119102505073" style="zoom:67%;" />





#### 继承

通过extend关键字去继承一个父类，继承后，当前类就可以从使用父类中非私有的方法

```
public 子类 extends 父类 {
}
```



```java
package com.itheima.a_quickstart;

//父类
class A {
    private String name;
    int age;

    private void a(){}
    void b(){}
}

//子类
class B extends A{

}

public class Demo1 {
    public static void main(String[] args) {
        B b = new B();
        //System.out.println(b.name);// 错误，name属性是private修饰的，子类不能访问
        System.out.println(b.age);// 正确，age属性是成员变量，子类可以访问

        //b.a(); // 错误，a()是private修饰的，子类不能访问
        b.b(); // 正确，b()是protected修饰的，子类可以访问
    }
}
```



继承可以抽取子类中的公共代码到父类中，但是会增加父子类之间的耦合，只有这种耦合符合问题本身的结构时，才是划算的。

agent时代真正需要关注的指标：为了正确修改一处代码，一个人究竟需要同时理解多少东西。



支持单继承和多层继承(A extend B，B extend C)

Object类是Java中所有类的祖宗类

```java
package com.itheima.a_quickstart;

//如果一个类, 它不明确的声明自己继承谁, 那么它就会继承Object
class D {
}

//如果一个类, 它已经明确说明了继承谁, 那么Java编译器就不会给他添加继承Object语法 这种情况相当于间接的继承了Object
class E extends D {
}

class F extends E {
}


public class Demo1 {
    public static void main(String[] args) {
        //创建F的对象
        F f = new F();

        //1. 我们创建的任意一个对象, 都可以直接使用Object类中提供的方法
        //2. toString是用来显示当前类名的一个方法
        //3. 如果我们直接去打印一个对象, 打印的时候就会默认调用toString
        System.out.println(f.toString());   //打印出当前类名@内存地址标识
        System.out.println(f);
    }
}
```

```
com.itheima.a_quickstart.F@1d81eb93
com.itheima.a_quickstart.F@1d81eb93
```





##### 方法重写

子类可以重写从父类中继承的方法，逻辑可以改写，但是必须保证方法名称、列表参数一样

Java中提供了一个注解`@Override`，将这个注解标在方法上，JVM会自动检查这个方法是不是一个满足重写格式的方法



```java
package com.itheima.a_quickstart;

class Father{
    //交朋友
    public void makeFriend(){
        System.out.println("正在通过写信的方式交朋友~~~");
    }
}

class Son extends Father{
    //交朋友
    @Override
    public void makeFriend(){
        System.out.println("正在通过微信的方式交朋友~~~");
    }
}


public class Demo1 {
    public static void main(String[] args) {
        Son son = new Son();
        son.makeFriend();
    }
}
```

```
正在通过微信的方式交朋友~~~
```





##### super

子类中访问变量和方法时，遵从“就近原则”，访问顺序：子类局部范围 → 子类成员范围 → 父类成员范围 → 仍无则报错

n → 局部 n → 30

<img src="./assets/image-20261118173216397.png" alt="image-20261118173216397" style="zoom:67%;" />

onlyParent → 局部无 → 子类无同名声明 → 父类字段 → 99

<img src="./assets/image-20261118173150954.png" alt="image-20261118173150954" style="zoom:67%;" />



this、super可以强制指定访问变量和方法的范围

- 强行访问子类的成员： this
- 强行访问父类的成员： super



this.n → 子类字段 n → 20

<img src="./assets/image-20261118173016939.png" alt="image-20261118173016939" style="zoom: 67%;" />

super.n → 父类字段 n → 10

<img src="./assets/image-20261118173048687.png" alt="image-20261118173048687" style="zoom:67%;" />

super.ping() → Parent.ping()

<img src="./assets/image-20261118173335160.png" alt="image-20261118173335160" style="zoom:67%;" />





##### 子构造器

子类构造器在执行自身逻辑前，都会先调用父类的构造器

super的另一种用法：super(...)：调用父类的构造器



情况一：父类存在可访问的无参构造器。

```java
package com.itheima.a_quickstart;

class Father {

    public Father() {
        System.out.println("父类的无参构造器被调用了");
    }
}

class Son extends Father {
    public Son() {
        // 隐式调用 super();
        System.out.println("子类的构造器被调用了");
    }
}

public class Demo1 {
    public static void main(String[] args) {
        Son s = new Son();
    }
}
```

```
父类的无参构造器被调用了
子类的构造器被调用了
```



情况二：父类没有无参构造器。

```java
package com.itheima.a_quickstart;

class Father {
    String name;

    public Father(String name) {
        this.name = name;
        System.out.println("父类的有参构造器被调用了");
    }
}

class Son extends Father {
    public Son() {
        super("张三");   // 需要在Son()中显示调用super，将父类所需要的参数传递过去
        System.out.println("子类的构造器被调用了");
    }
}

public class Demo1 {
    public static void main(String[] args) {
        Son s = new Son();
    }
}
```

```
父类的有参构造器被调用了
子类的构造器被调用了
```





### 静态

静态（static）是Java的一个关键字，可修饰成员变量和成员方法





#### 修饰变量

被static修饰的成员变量属于类而非对象，随着类的加载而加载，可以使用使用`类名.变量名`访问，进而达到类共享

![image-20261119135805560](./assets/image-20261119135805560.png)

```java
package com.itheima.a_quickstart;

class Student {
    String name;                 // 普通成员变量
    static String nationality;   // 静态成员变量
}

public class Demo1 {
    public static void main(String[] args) {

        // 两个对象各自保存自己的name，互不影响
        Student s1 = new Student();
        Student s2 = new Student();
        s1.name = "张三";
        s2.name = "李四";

        // nationality是类共享的一份
        Student.nationality = "中国";

        // 两个对象读的都是同一个静态变量，因此输出一致
        System.out.println(s1.nationality); // 中国
        System.out.println(s2.nationality); // 中国
    }
}
```





#### 修饰方法

- 静态方法(也叫类方法)：有static修饰，推荐使用`类名.方法名`访问
- 实例方法：无static修饰，必须使用`对象名.方法`名访问

```java
package com.itheima.a_quickstart;

class Teacher {
    //编写一个类方法(使用static修饰方法)打印hello
    public static void printHello(){
        System.out.println("Hello");
    }

    //编写一个实例方法(不使用static修饰方法)打印HelloWorld
    public void printHelloWorld(){
        System.out.println("HelloWorld");
    }
}

public class Demo1 {
    public static void main(String[] args) {
        //需求1: 类方法调用
        Teacher.printHello();

        //需求2: 实例方法调用
        Teacher teacher = new Teacher();
        teacher.printHelloWorld();
    }
}
```





#### 工具类

工具类指那种，类里方法都是用来解决一个个独立问题，无需为该类创建对象，所以里面的方法全部用`static`进行修饰

可以将工具类构造器变成私有的，放置工具类被创建对象

```java
class MathUtil{
    //将工具类的构造器私有化,如此一来, 就无法创建对象了
    private MathUtil(){}

    //最大值
    public static int max(int a, int b){
        return a > b ? a : b;
    }

    //最小值
    public static int min(int a, int b){
        return a < b ? a : b;
    }

    //总和
    public static int sum(int a, int b){
        return a + b;
    }
}
```





### 抽象类

被abstract修饰的类就是抽象类，不能用来创建对象，只能被继承

被abstract修饰的方法就是抽象方法，不能有方法体



作用

- 写已经实现的公共代码（普通方法，成员变量，构造器）
- 声明抽象方法强制让子类各自实现

```java
package com.itheima.a_quickstart;

abstract class Animal {
    private String name;                 // 公共属性
    public void sleep() {                // 公共行为，子类直接用
        System.out.println(name + "睡觉");
    }
    public abstract void cry();          // 各子类必须自己实现
}

class Dog extends Animal {
    @Override
    public void cry() { System.out.println("汪汪"); }  // 子类自己实现
}

public class Demo1 {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.cry();
    }
}
```







### 接口

规定类必须实现哪些功能，但不规定类具体怎么做

内容：

| 成员 | 默认修饰符            | 说明                 |
| ---- | --------------------- | -------------------- |
| 变量 | `public static final` | 都是常量，必须赋初值 |
| 方法 | `public abstract`     | 只有声明，没有方法体 |

```java
public interface Flyable {
    int MAX_HEIGHT = 1000;   // 等价于 public static final int MAX_HEIGHT = 1000;
    void fly();              // 等价于 public abstract void fly();
}
```



```java
package com.itheima.a_quickstart;

class Demo1 {
    public static void main(String[] args) {
        ClassA classA = new ClassA();
        classA.method1();
        classA.method2();
    }
}

//声明接口(规范)
interface InterA {
    //变量（接口中的成员变量都是常量, 默认是被public static final修饰的）
    String a = "接口";

    //方法（接口中的成员方法都是抽象方法, 默认是被public abstract修饰的）
    void method1();
}

interface InterB {
    void method2();
}

//  一个类可以实现多个接口，实现类实现多个接口，必须重写完全部接口的全部抽象方法，否则实现类需要定义成抽象类。
//  修饰符 class 实现类 implements 接口1, 接口2, 接口3 , ... {}
class ClassA implements InterA, InterB {
    @Override
    public void method1() {
        System.out.println("实现了接口InterA的method1方法");
    }

    @Override
    public void method2() {
        System.out.println("实现了接口InterB的method2方法");
    }
}
```

```
实现了接口InterA的method1方法
实现了接口InterB的method2方法
```





### 多态

Dog类和Cat类都继承自Animal类，就可以

```
Animal a1 = new Dog();
Animal a2 = new Cat();
```

`类名 对象名 = new 类名()`只是最基础的写法

完整的语法：`声明类型 变量名 = new 实际类型();`，只要“实际类型”是“声明类型”本身，或者它的子类，实现类，就合法。

声明类型可以是类、加了泛型的类、接口

```Java
ArrayList<String> a = new ArrayList<>();      // 左右相同，最基本写法
List<String> b = new ArrayList<>();           // 左边是接口，右边是实现类
Collection<String> c = new ArrayList<>();     // 左边是更上层的接口
```



示例：

```java
package com.itheima.a_quickstart;

class Demo1 {
    public static void main(String[] args) {
        // 多态：子类对象赋值给父类变量
        Animal animal = new Cat();
        animal.eat();
    }
}

//定义抽象父类Animal
abstract class Animal {
    public abstract void eat();
}

//定义子类Dog继承Animal
class Dog extends Animal {
    @Override
    public void eat() {
        System.out.println("狗吃骨头");
    }
}

//定义子类Cat继承Animal
class Cat extends Animal {
    @Override
    public void eat() {
        System.out.println("猫吃鱼");
    }
}
```





### 常量和枚举

####  final

`final` 意为"最终的"，可以修饰类、方法、变量。

|      |                            |
| ---- | -------------------------- |
| 类   | 最终类，不能被继承         |
| 方法 | 最终方法，不能被重写       |
| 变量 | 只能赋值一次，之后不能修改 |



```java
package com.itheima.a_quickstart;

class Demo1 {
    public static void main(String[] args) {
        final int age = 10;
        //修饰方法：该方法被称为最终方法, 方法不能被重写 Cannot assign a value to final variable 'age'
        //age = 20;
    }
}

final class Father {
    public final void run() {
        System.out.println("爸爸在跑");
    }
}

//修饰类：该类被称为最终类, 类不能再被继承   Cannot inherit from final 'com.itheima.m_final.Father'
class Son extends Father {

    //修饰方法：该方法被称为最终方法, 方法不能被重写 overridden method is final
    @Override
    public void run() {
        System.out.println("儿子在跑");
    }
}
```





#### 常量

通过 public static final 修饰的变量，其值可以通过类名访问，运行期间不可改变

1. 命名规范：英文单词全部大写，多个单词用下划线`_`连接（如`MAX_VALUE`、`PI`）
2. 赋值要求：定义时必须直接赋值

```java
package com.itheima.a_quickstart;

class Demo1 {
    public static void main(String[] args) {
        int gen = Constant.MAN;//1
        System.out.println(gen);
    }
}

class Constant {
    //提前定义两个常量
    public static final int MAN = 1;
    public static final int WOMEN = 0;
}
```

```
1
```





#### 枚举

枚举：把所有可能的取值一个一个列出来

Java里的枚举指的是实例个数被固定死的类



格式

![image-20261120092639022](./assets/image-20261120092639022.png)



```java
public enum Sex { MAN, WOMEN; }
```

上面这行代码被编译成.class后，再反编译得到的的结果是：

```Java
public final class Sex extends java.lang.Enum<Sex> {
    public static final Sex MAN   = new Sex();
    public static final Sex WOMEN = new Sex();
    public static Sex[] values();
    public static Sex valueOf(String);
}
```

这里的`MAN`、`WOMEN`是`sex`类中的的两个对象，是`public static final`常量，因此`enum`枚举类里的每个常量记住的都是一个对象

枚举类的构造器是私有的，所以sex类在外部不能再继续新建，保证对象个数是固定的



```java
package com.itheima.a_quickstart;

class Demo1 {
    public static void main(String[] args) {
        // 需求: 创建Student对象,使用set赋值为:MAN
        Student student = new Student();
        student.setSex(Sex.MAN);
        System.out.println(student);
    }
}


//定义枚举类
enum Sex {
    //1、枚举类的第一行只能罗列一些名称，且默认都是常量，每个常量记住的就是枚举类的一个对象
    MAN, WOMEN;

    //2、枚举类的构造器都是私有的，自己提供也只能是私有的
    private Sex(){}
}


class Student {
    private Sex sex;

    // 参数类型是Sex枚举类
    public void setSex(Sex sex) {
        this.sex = sex;
    }

    // toString方法重写,打印对象时会调用该方法
    @Override
    public String toString() {
        return "Student{" +
                "sex='" + sex + '\'' +
                '}';
    }
}
```

```
Student{sex='MAN'}
```





###  package、import



package

给类划分文件夹，避免重名

```
假设 A 公司和 B 公司都写了一个 User 类：
com.companyA.User
com.companyB.User
引入两家的库时，因为全限定名不同，所以不会冲突。
```

必须卸载文件夹第一行，包名要和src文件夹下的路径完全对应

```Java
package com.itheima.a_quickstart;   // 对应的结构如下图

class Demo1 {
    public static void main(String[] args) {

    }
}
```

<img src="./assets/image-20261120102934877.png" alt="image-20261120102934877" style="zoom: 67%;" />



import

告诉编译器，需要用别的包里的类，之后就只用写短类名(`User`)，不用写全限定名(`com.itheima.b_package.model.User`)



文件结构

```
day01\src\com\itheima\b_package\
├── Demo2.java            ← 带 main，使用 import
└── model\User.java       ← 被导入的类
```

User.java

```java
// package 声明：这个类属于 com.itheima.b_package.model 这个“包”，必须和文件夹路径一致
package com.itheima.b_package.model;


public class User {
    public String name = "张三";

    public void hello() {
        System.out.println("你好，我是 " + name);
    }
}
```

Demo2.java，从User.java中引入类

```java
package com.itheima.b_package;

import com.itheima.b_package.model.User; // 导入其它包里的类

public class Demo2 {
    public static void main(String[] args) {
        // 已 import，可以直接写类名
        User user = new User();
        user.hello();

        // 不 import 也可以，但必须写全限定名
        java.util.Date now = new java.util.Date();
        System.out.println(now);

        // java.lang 包（String、System、Math 等）会自动导入，无需 import
    }
}
```





### 权限修饰符

用来限制类中成员（变量、方法、构造器）、被访问的范围

private：类内部访问

缺省：本类，同一个包中的类

```
day01\src\com\itheima\b_package\
├── Demo2.java            
└── Demo3.java         
```

protected：同包 + 跨包子类

```
模块/
└── src/
    ├── packA/                         
    │   └── Base.java                  ← 本类
    └── packB/                         ← 另一个包
        └── Sub.java extends Base      ← ③ 跨包子类
```

public：任意位置

![image-20261120105035242](./assets/image-20261120105035242.png)





### Array

用于批量储存类型相同的数据，数组一旦创建，大小不可改变



静态初始化数组：在定义数组的同时进行赋值，分简化和完整两种格式

`数据类型[] 数组名 = { 元素1，元素2 ，元素3，… }`

`数据类型[] 数组名 = new 数据类型[]{ 元素1，元素2 ，元素3，… }`



动态初始化数组：定义数组时不赋值，只定存储的数据类型和数组长度

`数据类型[]  数组名 = new 数据类型[长度]`



访问

`数组名[索引]` 

```java
//使用动态定义数组方式, 存储3个同学的分数(80, 90, 100)
int[] scores = new int[3];

//使用索引对分数数组中的元素进行赋值
scores[0] = 80;
scores[1] = 90;
scores[2] = 100;
```



遍历

```java
//数据类型[] 数组名 = { 元素1，元素2 ，元素3，… }
String[] names = {"刘备", "关羽", "张飞"};

//使用普通for循环对名称数组中的元素进行遍历访问
for (int i = 0; i < names.length; i++) {
    System.out.println(names[i]);
}

// 使用增强for循环对名称数组中的元素进行遍历访问
for (String name : names) {
    System.out.println(name);
}
```





### String&StringBuilder



String

String是Java提供的一个字符串处理类，字符串是一个字符序列，一旦创建不可改变

String用于储存和操作文本数据

```Java
String s = "aaa"; // 推荐

String(byte[] bytes) //将字节数组转换成字符串
String(char[] value) //将字符数组转换成字符串
```



```java
// String(byte[] bytes) 有用, 功能：将字节数组转换成字符串
byte[] arr = {97, 98, 99};
String s3 = new String(arr);// abc , 功能性构造, 可以将字节数组转换成字符串

// String(char[] value) 有用, 功能：将字符数组转换成字符串
char[] arr1 = {'a', 'b', 'c'};
String s4 = new String(arr1);// "abc" 功能性构造, 可以将字符数组转换成字符串

System.out.println(s3);
System.out.println(s4);
```

```
abc
abc
```





StringBuilder

也是字符串处理类

String对象一旦创建，内容就固定了；StringBuilder对象创建后，内容可以直接在原对象上修改

```java
String s = "abc";
s = s + "d";      // 创建了新对象 "abcd"，s 改为指向它；"abc" 对象本身没变
```

内存里的过程：

```
s ──► "abc"            (原对象，没被修改)

s + "d" 之后：
      "abc"            (被抛弃，等待回收)
s ──► "abcd"           (新对象)
```



StringBuilder内部维护一个字符数组，这个字符数组可以直接修改

```Java
StringBuilder sb = new StringBuilder("abc");
sb.append("d");        // 在原对象上追加
sb.insert(0, "X");     // 在开头插入
sb.reverse();          // 反转
System.out.println(sb); // dcbaX
```

sb始终指向一个对象，只是对象内容变了

```
sb ──► "abc"  →  "abcd"  →  "Xabcd"  →  "dcbaX"   (同一个对象)
```







### 集合

用来存储和操作数据的一组容器。



![image-20261120141847527](./assets/image-20261120141847527.png)

单列集合（Collection）：集合中每个元素只包含一个值



Collection：父接口，规定了所有单列集合都有的通用功能。如 `add()`、`remove()`、`size()`、`contains()`、`clear()`。

List：继承 Collection，额外规定集合元素是有序、可重复、有索引。因此多了 `get(int index)`、`set(int index, E e)` 这类按索引操作的方法。

Set：继承 Collection，额外规定元素不可重复，无索引，所以没有 `get(index)`。



双列集合（Map）：集合中每个元素是一个键值对，键唯一，值可以重复。



创建集合对象例子

```java
package com.itheima.a_quickstart;

// 导入 JDK 自带的类
import java.util.ArrayList;

class Demo1 {
    public static void main(String[] args) {
        //创建集合对象
        ArrayList<String> al = new ArrayList<>();

        // 添加元素
        al.add("梅军建");
        al.add("张三");

        System.out.println(al);
    }
}
```

```
[梅军建, 张三]
```





#### List

元素是有序、可重复、有索引

有序的意思是：添加顺序和取出（遍历）顺序是一样的



##### 实现类（class）

用 `implements` 实现接口的类

实现类`ArrayList`理解：

- Array（数组）：表示的是一种具体的存储结构，在内存里是一块连续的空间，长度固定。
- List（列表）：表示一种结构关系，只规定"元素有顺序、可重复、可按索引访问"，不规定底层怎么存。所以上图中显示List是一个接口。





##### 泛型

让类型可以像参数一样传递。用`<>`表示，

```java
ArrayList<String> list = new ArrayList<>();
list.add("abc");
list.add(123);            // ❌ 编译报错，只能存 String
```

不加

```Java
ArrayList list = new ArrayList();
list.add("abc");
list.add(123);            // ✅ 不报错，什么都能存
```



泛型规定只能传引用数据类型，不能传基本数据类型

```Java
ArrayList<int> al = new ArrayList<>();// 这个是典型的错误, 泛型不能确定为基本数据类型
```



除了基本数据类型，其他的都是引用数据类型，比如：

- 类：`String`、`Object`、`Integer` 等包装类、自定义类（如 `Person`）
- 接口：`List`、`Map`、`Runnable` 等
- 数组：`int[]`、`String[]`（注意：`int[]` 是引用类型，所以 `List<int[]>` 是合法的）
- 枚举：`enum`



如果想让集合储存基本类型的数据，就要传基本数据类型对应的包装类

| 基本类型  | 对应包装类（引用类型） |
| --------- | ---------------------- |
| `byte`    | `Byte`                 |
| `short`   | `Short`                |
| `int`     | `Integer`              |
| `long`    | `Long`                 |
| `float`   | `Float`                |
| `double`  | `Double`               |
| `char`    | `Character`            |
| `boolean` | `Boolean`              |

```Java
List<Integer> list = new ArrayList<>();
list.add(5);          // 自动装箱 int -> Integer
int x = list.get(0);  // 自动拆箱 Integer -> int
```





##### 遍历

```java
package com.itheima.a_quickstart;

// 导入 JDK 自带的类
import java.util.ArrayList;
import java.util.List;

class Demo1 {
    public static void main(String[] args) {
        // 声明类型是 List，泛型是 Movie 类，实际类型的是 ArrayList，创建集合对象movies
        List<Movie> movies = new ArrayList<>();

        // 添加Movie对象到集合中
        movies.add(new Movie("《肖生克的救赎》", 9.7, "罗宾斯"));
        movies.add(new Movie("《霸王别姬》", 9.6, "张国荣、张丰毅"));
        movies.add(new Movie("《阿甘正传》", 9.5, "汤姆.汉克斯"));

        //2. 遍历输出
        //2-1 普通for  fori
        for (int i = 0; i < movies.size(); i++) {
            Movie movie = movies.get(i);
            System.out.println(movie);
        }

        //2-2 增强for for
        // 写法 for (Movie movie : movies)，意思是“从 movies 中依次取出每个元素，赋值给变量 movie”。
        // 每轮自动拿下一个元素，取完自动结束。
        for (Movie movie : movies) {
            System.out.println(movie);
        }

        //2-3 迭代器
        // movies.iterator() 创建一个“游标”，初始指向第一个元素之前。
        // hasNext()：问“后面还有没有元素？”有就返回 true，循环继续。
        // next()：做两件事——返回当前游标后面的那个元素，并把游标往后挪一位。
        Iterator<Movie> iterator = movies.iterator();
        while (iterator.hasNext()) {
            Movie movie = iterator.next();
            System.out.println(movie);
        }

        //2-4 lambda: 所有的Lambda的用处都是为了简化代码的  forEach
        //forEach 是对集合进行遍历,得到每一个遍历的元素movie  ->{ 元素处理 }
        movies.forEach(movie -> {
            System.out.println(movie);
        });

    }
}


class Movie {
    private String name;
    private double score;
    private String actor;

    public Movie(String name, double score, String actor) {
        this.name = name;
        this.score = score;
        this.actor = actor;
    }

    @Override
    public String toString() {
        return "Movie{" +
                "name='" + name + '\'' +
                ", score=" + score +
                ", actor='" + actor + '\'' +
                '}';
    }
}
```





#### Set

无序、不可重复、无索引，主要用来实现去重

主要实现类是HashSet



```java
package com.itheima.a_quickstart;

// 导入 JDK 自带的类
import java.util.HashSet;
import java.util.Set;

// ....

// 声明类型是接口Set，泛型指定的元素类型是 String，实际类型是实现类 HashSet
Set<String> set = new HashSet<>();
set.add("Java");
set.add("Python");
set.add("C++");
System.out.println(set);
```

```
[Java, C++, Python]
```





##### hash去重

hash值

Java中的Object类中提供了一个hashcode()方法，这个方法被native关键字修饰，这种方法叫做本地方法，这些本地方法是和c以及c++语言交流的桥梁，底层是c或者c++写的，这个本地方法能根据真实的内存地址算出来一个伪地址，称之为hash值。



HashSet去重的原理

比较存入对象的 hash值 和 equals方法 是否和集合中某个对象相同，如果相同就判断为重复元素，则删除





#### Map

集合中每个元素都是键值对组合，键唯一，值可以重复

实现类: HashMap<K,V>





##### 遍历

```java
package com.itheima.a_quickstart;

// 导入 JDK 自带的类
import java.util.HashMap;
import java.util.Map;
import java.util.Set;

class Demo1 {
    public static void main(String[] args) {
        // 声明类型是Map的实现类 HashMap，泛型指定键和值都是 String，实际类型是 HashMap
        HashMap<String, String> map = new HashMap<>();

        map.put("001", "aaa");
        map.put("002", "bbb");
        map.put("003", "ccc");


        // 遍历方式1: 先获取Map集合全部的键，再通过遍历键来找值
        // 变量 keys 的类型是 Set接口+泛型<String>，接收的数据是 map.keySet() 方法返回的 Set 集合，里面存放的是 map 的所有键
        Set<String> keys = map.keySet();
        // 从keys集合中依次取出每个元素，赋值给String类型的变量key
        for (String key : keys) {
            // 循环体中用key来取对应的value
            String value = map.get(key);
            System.out.println("key:" + key + ",value:" + value);
        }


        // 遍历方式2: 将map中的所有键值对放入一个set集合中, 然后遍历set集合拿到每个键值对, 再取里面的键值
        // 变量 entries 的类型是 Set接口+泛型<Map.Entry<String, String>>，接收的数据是 map.entrySet() 方法返回的 Set 集合，里面存放的是 map 的所有键值对
        // entries:[001=aaa, 002=bbb, 003=ccc]
        Set<Map.Entry<String, String>> entries = map.entrySet();
        // 从entries集合中依次取出每个元素，赋值给Map.Entry<String, String>类型的变量entry
        for (Map.Entry<String, String> entry : entries) {
            String key = entry.getKey();
            String value = entry.getValue();
            System.out.println("key:" + key + ",value:" + value);
        }


        //遍历方式3: Lambda, 使用foreach
        // 遍历 map 的每个键值对，依次将键、值传递给 Lambda 的 key、value 参数，并执行方法体
        map.forEach((key, value) -> {
            System.out.println("key:" + key + ",value:" + value);
        });
    }
}
```







### 快速创建子类对象

开发中的麻烦：

抽象类和接口只定义了“要做什么”，没有说要怎么做，所以不能直接`new Inter()`

```js
interface Swim { void swim(); }

Swim s = new Swim();   // ❌ 编译错误：接口没有具体实现，不能 new
```

想得到swim对象，还需要写一个实现类再new

```java
// 1. 写一个实现类（通常还要单独一个文件）
class Dog implements Swim {
    public void swim() { System.out.println("狗刨"); }
}

// 2. new 这个实现类
Swim s = new Dog();
```

很多场景下，只需要临时用一次某个行为：

```Java
// 给集合排序（Comparator 是接口）
Collections.sort(list, 比较规则);
```

却要：

1. 新建接口
2. 写 `implements`实现类、重写方法
3. 再 `new` 出来

下面有三种方法能够简化掉这些仪式性代码





#### 匿名内部类

```
new 已知类型|已知接口(对参数赋值){
    对方法进行重写
}
```



```Java
class Demo1 {
    public static void main(String[] args) {
        // 采用匿名内部类创建子类对象
        A a = new A() {
            @Override
            public void method() {
                System.out.println("匿名内部类实现方法");
            }
        };
        a.method();
    }
}

interface A {
    void method();
}
```





#### Lambda

简化函数式接口子类对象的创建

函数式接口：指的是只定义了一个抽象方法的接口

![image-20261121133851877](./assets/image-20261121133851877.png)



```java
//  @FunctionalInterface 注解，告诉编译器下面的接口是函数是接口（只能有一个抽象方法）
@FunctionalInterface
interface B {
    int method(int num);
}

class Demo1 {
    public static void main(String[] args) {
        
        // Lambda 表达式，直接创建接口B的实现对象并赋值给变量 b
        // (int num)：参数列表，对应 method 的参数
        // ->：箭头，分隔参数和方法体
        // { return num * 2; }：方法体，把参数乘以 2 返回
        B b = (int num)-> {
            return num * 2;
        };
        
        System.out.println(b.method(5));
    }
}
```

```
10
```





### Stream

Stream能对数据源进行管道抽象，结合大量 Lambda 函数式风格，让数据处理代码更简洁、可读性更好

```Java
// JDK 7：筛选长度>3的名字，转大写，排序
List<String> result = new ArrayList<>();
for (String s : names) {
    if (s.length() > 3) result.add(s.toUpperCase());
}
Collections.sort(result);

// JDK 8 Stream
List<String> result = names.stream()   // 把names转换成“流”，再用链式调用处理
    .filter(s -> s.length() > 3)       // s -> ... 是lambda表达式，s代表每个元素
    .map(String::toUpperCase)          // String::toUpperCase是方法引用，等价于s->s.toUpperCase。
    .sorted()                          
    .collect(Collectors.toList());     // 终止操作，把流收集成新的List<String>，赋给result
```



![image-20261121141006900](./assets/image-20261121141006900.png)

Stream的中间操作是惰性的，终止操作才触发求值





#### 惰性

假设 `names = ["Tom", "Alice", "Bob", "Charlie", "David"]`。

JavaScript 数组：

```js
names
  .filter(s => s.length > 3)   // 立即遍历全部，产生新数组 ["Alice","Charlie","David"]
  .map(s => s.toUpperCase())   // 再遍历一遍，产生新数组
  .sort();                     // 再处理一遍
```

每调用一个方法，立刻完整执行并生成一个中间数组

Java Stream（惰性）：

```Java
Stream<String> s = names.stream()
    .filter(x -> { System.out.println("filter: " + x); return x.length() > 3; })
    .map(x -> { System.out.println("map: " + x); return x.toUpperCase(); });
// 到这里什么都不会打印！filter 和 map 的 lambda 一次都没执行
```

filter、map 只是把“要做什么”登记到流水线上，返回一个新的Stream对象。此时没有任何元素被处理，也没有中间集合产生。

只有加上终结操作后才真正执行：

```Java
List<String> result = s.collect(Collectors.toList()); // 此刻才触发整条流水线
```



惰性优势

1、循环融合

惰性是让元素依次走完 filter → map，而不是“全部先filter，再map"，JS 数组则是先把所有元素 filter 完，再全部 map。惰性相当于把几个循环融合起来了，只遍历一次，没有中间集合。

2、可以短路

还是假设 `names = ["Tom", "Alice", "Bob", "Charlie", "David"]`。

```java
names.stream()
	.filter(s -> s.length() >3)
	.map(String::toUpperCase)
	.findFirst();   // 找到第一个满足的就停止
```

找到 Alice 后，后面的元素根本就不会处理。而 JS 的 filter 则必须处理完全部元素，再取`[0]`。

这也是 Stream 能支持无限流的原因，这在 JS 数组里做不到，因为数组是有限且已存在的。

3、性能

JS每步都生成中间数组，数据量大的时候有额外的内存和遍历开销。Stream 只遍历一次，不产生中间集合。





### 异常

```mermaid
graph TD
    Throwable --> Error["Error<br/>严重错误（不用管）"]
    Throwable --> Exception

    Exception --> RE["RuntimeException<br/>运行时异常（非受检）"]
    Exception --> Checked["其他异常<br/>编译时异常（受检）"]

    RE --> NPE[NullPointerException<br/>空指针]
    RE --> AIOOBE[ArrayIndexOutOfBoundsException<br/>数组越界]
    RE --> AE[ArithmeticException<br/>除以 0]

    Checked --> IOE[IOException<br/>文件/IO 问题]
    Checked --> PE[ParseException<br/>日期解析问题]

    style Error fill:#BF360C,stroke:#333
    style RE fill:#01579B,stroke:#333
    style Checked fill:#2E7D32,stroke:#333
```

1、顶层：`Throwable`

Java 中所有能被 `throw` 抛出的对象，都必须是 `Throwable` 或它的子类。它分成两大支：`Error` 和 `Exception`。



2、`Error`：系统级严重错误

- 含义：JVM 自身出了问题，程序基本无能为力。
- 例子：内存溢出 `OutOfMemoryError`、栈溢出 `StackOverflowError`。



 3、`Exception`：程序可以处理的异常

受检异常：编译器会要求强制处理，可以用 `try-catch` 捕获，或用 `throws` 向上抛

不受检异常：编译器不检查，出错也能通过编译，比如数组越界、除以 0





#### 抛出异常

如果一个方法中出现了异常，可以用throws关键字进行声明，本方法自己不进行处理，默认抛给调用方法去处理。

如下图

- B方法中出现异常，B自己不处理，异常抛给调用它的A方法
- A也不处理，继续抛给调用它的 main 方法
- main如果再不处理，最终抛给 JVM。JVM会打印信息并终止程序
- 调用者只有用try...catch包住对该方法的调用，就能捕获被抛过来的异常并处理

<img src="./assets/image-20261121155610784.png" alt="image-20261121155610784" style="zoom:67%;" />



```java
package com.itheima.a_quickstart;

import java.io.FileInputStream; // 导入java.io包里的FileInputStream类（用来读取文件）
import java.io.FileNotFoundException; // 导入文件未找到异常类


class Demo1 {
    // throws 声明方法内部可能会出现 FileNotFoundException 异常，自己不处理，抛给调用者
    public static void main(String[] args) throws FileNotFoundException {
        
        // 如果 F 盘下没有 b.jpeg，这一行会抛出 FileNotFoundException
        FileInputStream fis = new FileInputStream("F:\\b.jpeg");
        
        // 上一行没有抛出异常，这一行才会执行
        System.out.println("啦啦啦");
    }

}
```





#### 异常捕获

```
try{
    可能出现问题的代码
    出现问题后不需要执行的代码
}catch(异常类型1 异常名){
    处理方式
}catch(异常类型2 异常名){
    处理方式
}
```

还是上面的例子，抛出的异常被try...catch捕获并处理

```Java
public static void main(String[] args) {
    try {
        readFile();  // 调用会抛出异常的方法
    } catch (FileNotFoundException e) {  // 捕获被抛过来的异常
        // 捕获异常，打印异常信息
        System.out.println("文件未找到：" + e.getMessage());
    }
    System.out.println("程序继续执行");
}

// throws 声明方法内部可能会出现 FileNotFoundException 异常，自己不处理，抛给调用者
static void readFile() throws FileNotFoundException {
    FileInputStream fis = new FileInputStream("F:\\b.jpeg");
}
```





#### 自定义异常

当代码中出现某个问题需要用异常来表示和管理，可以使用自定义异常，比如：对于年龄这个不合法的操作就可以采用异常描述出来

流程：定义类（继承官方异常类） → 在不合法时 `throw new 异常类(信息)` → 调用处`catch`处理



```Java
// 1、定义一个年龄不合法异常类，继承自 Exception，可以被 throws 抛出、被 catch 捕获
class AgeIllegalException extends Exception {
    // 该构造器接收一个字符串，super(message) 把它交给父类 Exception 保存。之后用 e.getMessage() 就能取出这段文字。
    public AgeIllegalException(String message) {
        // super(...)：调用父类的构造器
        super(message);
    }
}

class Demo1 {

    // throws：声明该方法可能抛出此异常，调用者必须处理
    public static void setAge(int age) throws AgeIllegalException {
        if (age < 0 || age > 150) {
            // 2、在不合法的时候 throw 一个异常对象
            throw new AgeIllegalException("年龄 " + age + " 不合法，应在 0~150 之间");
        }
        System.out.println("年龄设置成功：" + age);
    }

    public static void main(String[] args) {
        try { // try里面放可能出现异常的代码
            setAge(1000);
        } catch (AgeIllegalException e) {  // 3、调用catch捕获并处理异常
            System.out.println("捕获到异常：" + e.getMessage());
        }
    }
}
```

```
捕获到异常：年龄 1000 不合法，应在 0~150 之间
```







### Maven

Maven是一款用于构建和管理Java项目的工具

![image-20261121171836179](./assets/image-20261121171836179.png)

左侧Maven本体

- `pom.xml` 是配置文件：

  - 项目对象模型（POM）：项目是谁。包括项目名称、版本号、打包方式（jar/war）等基本信息。

  - 依赖管理模型（Dependency）：项目需要用哪些第三方 jar 包（图中的 A、B）。

- Maven 把构建一个项目的过程规定成固定的几个阶段（phase），按顺序排好，也叫做生命周期

  ```
  clean → compile → test → package → install → deploy
   清理    编译     测试    打包     装到本地仓库  发布到远程
  ```

- 每个阶段对应一个插件，插件才是真正动手的：

  - 编译阶段 → 编译插件，把 `.java` 变成 `.class`

  - 测试阶段 → 测试插件，运行测试代码

  - 打包阶段 → 打包插件，把成果压成 `.jar`



右半边（仓库）：

- 依赖 A、B 先在本地仓库找。
- 找不到就去远程私服。
- 私服也没有就去中央仓库下载，再逐级缓存回来（图里往返的虚线箭头就是这个意思）。





#### 安装

`https://maven.apache.org/download.cgi`

下载 `apache-maven-3.9.16-bin.zip`，解压到一个不含中文和空格的路径



仓库：

> - 中央仓库: apache公司内部维护的, 是国外网站访问受限
> - 私服: 自己搭建的私服, 比如阿里就搭建了私服, 镜像了中央仓库的大部分的相关的jar包, 我们后期可以配置阿里的私服取代中央仓库
> - 本地仓库: maven下载软件首先先从本地仓库中寻找, 然后在从私服中寻找, 然后在从中央仓库寻找, 这样jar只需要从私服或者中央仓库中下载一次, 提高jar包的下载速率



配置本地仓库：

找到maven的安装路径下conf/settings.xml , 可以在xml文件中配置本地仓库

<img src="./assets/image-20261123092907506.png" alt="image-20261123092907506" style="zoom:80%;" />

此时 Maven 使用默认本地仓库：`${user.home}\.m2\repository`，也就是 `C:\Users\19425\.m2\repository`。

果想改本地仓库路径，需要在注释块外添加一行，例如：

```xml
<localRepository>D:/maven/repository</localRepository>
```



可以配置镜像，方便从国内下载jar包

- `<mirrorOf>external:http:*</mirrorOf>`：匹配所有使用 `http://`（非 HTTPS）的外部仓库。`localhost` 和  不算外部仓库。
- `<url>http://0.0.0.0/</url>`：把请求重定向到一个无效地址。
- `<blocked>true</blocked>`：直接禁止访问这些仓库。

<img src="./assets/image-20261123093438560.png" alt="image-20261123093438560" style="zoom:67%;" />

配置阿里云镜像可以如此这般操作

```xml
<mirrors>
    <mirror>
      <id>aliyunmaven</id>
      <mirrorOf>*</mirrorOf>
      <name>阿里云公共仓库</name>
      <url>https://maven.aliyun.com/repository/public</url>
    </mirror>

    <mirror>
      <id>maven-default-http-blocker</id>
      <mirrorOf>external:http:*</mirrorOf>
      <name>Pseudo repository to mirror external repositories initially using HTTP.</name>
      <url>http://0.0.0.0/</url>
      <blocked>true</blocked>
    </mirror>
</mirrors>
```



JDK 不需要在 `settings.xml` 里配置。Maven 通过 `JAVA_HOME` 找 JDK。





#### 使用



##### 配置环境

当前 C:\Program Files\apache-maven-3.9.16 下有 mvn.cmd，Maven 已安装。

搜索「编辑系统环境变量」并打开。



1、新建 MAVEN_HOME

- 在下方「系统变量(S)」区域点「新建」。
- 变量名：MAVEN_HOME
- 变量值：C:\Program Files\apache-maven-3.9.16
- 点确定。



2、把 Maven 加进 Path

- 在「系统变量」里选中 Path，点「编辑」。
- 点「新建」，输入 %MAVEN_HOME%\bin。
- 一路点确定保存。



3、验证 关闭所有 PowerShell 和 IDEA 窗口，重新打开一个 PowerShell（旧窗口不会读到新变量），执行：`mvn -v`

正常会显示 Apache Maven 3.9.16，以及 Java version: 21.0.11。





##### idea配置maven

如果JDK 已经在系统环境变量中配好，又只在 IDEA 里使用 Maven，那么只需在 IDEA 中配置 Maven 即可，不用再配置 Maven 的系统环境变量。

打开 File → Settings → Build, Execution, Deployment → Build Tools → Maven，设置：

![image-20261123095230451](./assets/image-20261123095230451.png)





##### 创建maven项目

创建一个新module

<img src="./assets/image-20261123100715450.png" alt="image-20261123100715450" style="zoom:67%;" />

整体项目结构

```
java_base/                          ← IDEA 项目根目录
├── .idea/                          ← IDEA 项目配置（自动生成）
│   ├── .gitignore
│   ├── compiler.xml
│   ├── encodings.xml
│   ├── jarRepositories.xml
│   ├── misc.xml
│   ├── modules.xml
│   └── workspace.xml
└── day05_maven/                    ← Maven 模块
    ├── .mvn/                       ← Maven 的项目级配置目录（当前为空）
    ├── pom.xml                     ← Maven 核心配置文件
    └── src/
        ├── main/
        │   ├── java/               ← 项目源代码
        │   └── resources/          ← 配置文件、资源文件
        └── test/
            └── java/               ← 单元测试代码
```





##### 具体代码

Maven 项目的目录是固定的：

```
day05_maven
├── pom.xml
└── src
    ├── main
    │   ├── java        ← 所有 .java 源码放这里（它叫“源码根目录”）
    │   └── resources   ← 配置文件放这里
    └── test
        └── java        ← 测试代码放这里
```

还是跟之前一样，在 src/main/java 下不要直接建类，要先建包（package），包名是域名倒写：

```
src/main/java
└── com
    └── itheima
        └── lombokdemo
            ├── model
            │   ├── UserPlain.java      ← 不用 lombok
            │   └── UserLombok.java     ← 用 lombok
            └── LombokDemo.java         ← 带 main 方法，运行对比
```

IDEA 操作：右键 java 文件夹 → New → Package，输入 com.itheima.lombokdemo.model，再右键对应的包新建 Class

在Java文件下编写代码执行即可







#### 依赖管理



##### 引入依赖

lombok 是一个第三方 Java 库，用来少写重复代码。

1、找到坐标。 一般去 `https://mvnrepository.com` 搜 “lombok”，选版本，页面会直接给出 `<dependency>` 代码，复制即可。

<img src="./assets/image-20261202141833551.png" alt="image-20261202141833551" style="zoom: 25%;" />

<img src="./assets/image-20261202141904192.png" alt="image-20261202141904192" style="zoom:25%;" />

<img src="./assets/image-20261202141919056.png" alt="image-20261202141919056" style="zoom:25%;" />



2、写进 pom.xml。 在 `</properties>` 之后、`</project>` 之前加上：

```xml
<dependencies>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.38</version>
    </dependency>
</dependencies>
```

pom.xml文件里的标签关系是：

- `<dependencies>` 是总容器，整个文件里只写一个。
- 每个 `<dependency>` 对应一个库，要几个库就写几个。
- 每个 `<dependency>` 里的三行就是这个库的坐标。



3、点刷新按钮。 它在 IDEA 右侧 Maven 面板，或者编辑器右上角会出现一个小 m 图标。Maven 会：

- 先查本地仓库有没有。
- 没有就从中央仓库下载。
- 下载完成后，IDEA 的 External Libraries 里就能看到 lombok。



4、之后就能在代码里 `import lombok.Data;` 了。



使用示例：

![image-20261123114007927](./assets/image-20261123114007927.png)

不用 lombok 的写法

```Java
package com.itheima.lombokdemo.model;

public class UserPlain {
    public static void main(String[] args) {
        User user = new User();
        user.setId(1);
        user.setName("张三");
        user.setAge(18);
        System.out.println(user);
    }

    static class User {
        private int id;
        private String name;
        private int age;

        public int getId() {
            return id;
        }

        public void setId(int id) {
            this.id = id;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

        public int getAge() {
            return age;
        }

        public void setAge(int age) {
            this.age = age;
        }

        @Override
        public String toString() {
            return "User{" +
                    "id=" + id +
                    ", name='" + name + '\'' +
                    ", age=" + age +
                    '}';
        }
    }
}
```

使用lombok的写法

```java
package com.itheima.lombokdemo.model;

import lombok.Data;

public class UserLombok {
    public static void main(String[] args) {
        User user = new User();
        user.setId(1);
        user.setName("张三");
        user.setAge(18);
        System.out.println(user);
    }

    @Data
    static class User {
        private int id;
        private String name;
        private int age;
    }
}
```





##### 坐标

坐标是jar包在 Maven世界里的唯一地址，groupId：组织名，哪个公司团队做的；artifactId：项目名，具体是哪个库；version：版本号。

```
org.projectlombok : lombok : 1.18.38
```

这就唯一确定了“lombok 官方团队发布的 lombok 1.18.38 版本”。

Maven 有一个中央仓库（一个巨大的网上 jar 包库）。Maven 按坐标去仓库找到对应 jar 包，下载到你电脑的本地仓库，再加到你项目的类路径里。





##### 依赖传递

依赖传递（Transitive Dependency）：你声明依赖 A，而 A 自己又依赖 B，Maven 会自动把 B 也引入你的项目。你不用手动声明 B。





##### 依赖冲突

1、直接依赖相互冲突，后面依赖的版本覆盖掉前面依赖的版本

```xml
<dependency>fastjson 1.2.70</dependency>
<dependency>fastjson 1.2.83</dependency>   <!-- 最终用这个 -->
```



2、直接依赖和间接依赖冲突，直接依赖优先

```
myapp
├── fastjson 1.2.83     ← 直接(第1层)  ✅ 最终用它
└── A
    └── fastjson 1.2.70 ← 间接(第3层)  ❌
```



3、间接依赖相互冲突

层级一致，则先声明优先

```
myapp
├── A
│   └── fastjson 1.2.70 ← 第2层,A 先声明  ✅ 最终用它
└── B
  └── fastjson 1.2.83 ← 第2层,B 后声明  ❌
```

层级不一致浅的优先

```
myapp
├── A
│   └── fastjson 1.2.70      ← 第2层  ✅ 最终用它
└── B
  └── C
      └── fastjson 1.2.83  ← 第3层  ❌
```



直接依赖：pom.xml文件里亲手写的

间接依赖：依赖的某个jar包的依赖

```xml
<dependency>A</dependency>
<dependency>B</dependency>
```

 A 的 pom 里依赖了 C,C 的 pom 里又依赖了 D:

```
myapp
├── A        ← 直接依赖(你写的)
│   └── C    ← 间接依赖(A 带来的)
│       └── D  ← 间接依赖(C 带来的)
└── B        ← 直接依赖(你写的)
```

依赖层级指的就是jar在依赖树中的深度

| jar  | 层级 |
| ---- | ---- |
| A、B | 1    |
| C    | 2    |
| D    | 3    |





##### 依赖范围

Maven三个阶段

|      |                                   |
| ---- | --------------------------------- |
| 编译 | `src/main/java`里的代码编译       |
| 测试 | `src/test/java`里的代码编译和测试 |
| 运行 | 项目真正跑起来（部署到服务器）    |



maven可以设置依赖的jar包在项目里的存在阶段，可以通过scope标签来设置

```xml
<!--导入测试的起步依赖-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

| scope值       | 编译 | 测试 | 运行 | 典型例子                        |
| ------------- | ---- | ---- | ---- | ------------------------------- |
| compile(默认) | ✅    | ✅    | ✅    | 绝大多数依赖,如 spring、hutool  |
| test          | ❌    | ✅    | ❌    | junit、spring-boot-starter-test |
| provided      | ✅    | ✅    | ❌    | lombok、servlet-api             |
| runtime       | ❌    | ✅    | ✅    | MySQL 驱动                      |

比如：Lombok 的注解(@Data 等)只在编译时生成 getter/setter。编译完成后 .class 里已经有这些方法了,运行时不再需要 Lombok。 你项目里 UserLombok.java 就是这种情况。





##### 排除依赖

告诉maven，引入A时，别把A带进来的某个jar一起引进来

```xml
<!--引入 spring-boot-starter-web,-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- 但不要它自带的 spring-boot-starter-tomcat -->
    <exclusions>
        <exclusion>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <groupId>org.springframework.boot</groupId>
        </exclusion>
    </exclusions>
</dependency>
```





### Maven高级



#### jar

jar (Java ARchive) 本质上是一个zip压缩包，里面装着编译后的 .class 文件（以及配置文件、图片资源等）。可以把后缀改成 .zip 解压查看。

可执行jar，Java的后端jar运行后，会启动一个服务端监听端口。

<img src="./assets/image-20261123153630951.png" alt="image-20261123153630951" style="zoom: 67%;" />

war（Web ARchive）也是 zip 包，装的是 Web 应用，需要放进外部 Tomcat 等服务器里运行。现在 Spring Boot 通常直接打 jar。



库jar

<img src="./assets/image-20261123154056460.png" alt="image-20261123154056460" style="zoom:67%;" />



可以用Maven，执行 mvn package，会自动把项目打包成jar包，类似前端npm build。

底层是JDK自带的jar命令，先用 javac 把 .java 编译成 .class，再用 jar 命令压缩成 zip 格式.





#### 标准 POM 文件

POM 是 *Project Object Model*，也就是 Maven 用来描述一个项目的模型。



Maven只有先阅读POM.XML文件，把里面的写的显式声明和默认值整理成一份生效配置。然后，像 `mvn package` 这样的命令才根据这份配置执行编译、测试和打包。



一份普通的POM文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>day05_maven</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.38</version>
        </dependency>
    </dependencies>
</project>
```

POM文件回答了四个内容：

1、文件如何读？

- `<project>` 是根元素，里面的链接说明了格式。
- `<modelVersion>4.0.0</modelVersion>` 是 POM 模型版本。

2、项目是谁？`groupId`、`artifactId`、`version` 组成项目坐标

<img src="./assets/image-20261202210302104.png" alt="image-20261202210302104" style="zoom:67%;" />

3、编译时用什么设置？

<img src="./assets/image-20261202210356588.png" alt="image-20261202210356588" style="zoom: 67%;" />

4、要用哪些库？

<img src="./assets/image-20261202210715747.png" alt="image-20261202210715747" style="zoom:67%;" />





#### maven聚合

假设有 3 个模块，要打包就得：

```
cd day06_test1 ; mvn package
cd ../day06_test2 ; mvn package
cd ../day06_test3 ; mvn package
```

或者在 IDEA 的 Maven 面板里，依次展开每个模块，分别点 package。模块有 20 个，就要点 20 次。



有聚合后：

比如在`day06_parent`中的`pom.xml`中聚合day06_test1 ,  day06_test2 ,day06_test3 三个模块。

![image-20261123162310290](./assets/image-20261123162310290.png)

```xml
<!-- 聚合工程只用来聚合子模块,打包方式必须是 pom -->
<packaging>pom</packaging>

<!-- 聚合: 列出要一起构建的子模块 -->
<modules>
    <module>../day06_test1</module>
    <module>../day06_test2</module>
    <module>../day06_test3</module>
</modules>
```

接下来的操作：在 IDEA 右侧 Maven 面板点刷新按钮（Reload All Maven Projects）。然后展开 day06_parent → Lifecycle，双击 compile。





#### maven继承

先说概念

继承：指子模块通过 `<parent>` 继承父 POM 的配置。

父 POM 在`<dependencies>`里写的依赖，所有子模块都会自动获得，不需要再声明。



直接依赖：父 POM 中声明的依赖，子模块自动继承，对应标签`<dependencies>`

依赖管理：Dependency Management，`<dependencyManagement>`，这个标签里放的是父组件不会引入，但部分子模块会用到的依赖，父模块自己不会引入





还是以这四个模块为例

<img src="./assets/image-20261123175119327.png" alt="image-20261123175119327" style="zoom:67%;" />

父 pom 的 `<modules>` 只表示"一起构建"，不等于继承。

这里让三个 `day06_test` 模块区继承 `day06_parent`，只需要在子 POM 用 `<parent>` 指定父 POM，并改写部分配置即可：

```xml
<parent>
    <groupId>org.example</groupId>
    <artifactId>day06_parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    <relativePath>../day06_parent/pom.xml</relativePath>
</parent>

<artifactId>day06_test1</artifactId>

<dependencies>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>
</dependencies>
```

在 `<parent>` 里，先写父项目的坐标。

解析父项目坐标有三种方式：

1. 通过`<relativePath>` 指向的本地路径。
2. 本地仓库
3. 远程仓库

Maven解析`<parent>`和解析依赖是一样的

1. 按坐标 groupId:artifactId:version 先查本地仓库（~/.m2/repository）。
2. 本地没有，就去远程仓库（默认是中央仓库）下载。

`relativePath` ，告诉 Maven 先到哪里找这份 POM。从 `day06_test1/` 出发，`..` 回到 `java_base/`，再进入 `day06_parent/` 找 `pom.xml`。

![image-20261202212521966](./assets/image-20261202212521966.png)



`<artifactId>day06_test1</artifactId>` 是子项目自己的名字。

子项目省略了自己的 `groupId` 和 `version`，这两项由父 POM 提供，所以最终坐标是 `org.example:day06_test1:1.0-SNAPSHOT`。

![image-20261202212534405](./assets/image-20261202212534405.png)



`<properties>`属性部分直接省略，用父 POM 的设置。

![image-20261202212703271](./assets/image-20261202212703271.png)



子模块直接继承父模块的依赖。

![image-20261202212744513](./assets/image-20261202212744513.png)



子模块依赖省略版本信息，依赖父模块 POM 补全

![image-20261202212900312](./assets/image-20261202212900312.png)



父pom内容

![image-20261202152723761](./assets/image-20261202152723761.png)

子POM内容

![image-20261202161431509](./assets/image-20261202161431509.png)







### Spring boot

SpringBoot用来快速构建项目，减少配置工作，让程序员专心项目。

MybatisPlus用于在Java中操作数据库。





#### 配置全局maven

之前操作，通过：打开 File → Settings → Build, Execution, Deployment → Build Tools → Maven，进行设置只在单个项目中有效。

全局设置可以对所有创建的项目生效。

通过File → New Projects Setup → Settings for New Projects...，这是 IDEA 里专门给新项目设置默认值的入口。

在打开的窗口里依次选择 Build, Execution, Deployment → Build Tools → Maven。

![image-20261205141224074](./assets/image-20261205141224074.png)





#### 创建新maven项目

![image-20261205150341456](./assets/image-20261205150341456.png)





#### 配置依赖

配置文件pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>day06_springboot</artifactId>
    <version>1.0-SNAPSHOT</version>

    <!--继承springboot的项目-->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.8</version>
    </parent>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!--
            引用web开发的起步依赖
            起步依赖： 这种类型的一般都是整合性依赖用的
        -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!--测试-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

        <!--lombok-->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.38</version>
        </dependency>
    </dependencies>

</project>
```

1、`<parent>`：继承 spring-boot-starter-parent

- 父级 spring-boot-dependencies 里通过 dependencyManagement 预先定义了几百个常用依赖的版本，这些版本互相兼容。
- 因此下面的 spring-boot-starter-web、spring-boot-starter-test 都不用写 `<version>`，版本由 parent 统一管理，避免版本冲突。
- 3.4.8 就是选择的 Spring Boot 版本

2、spring-boot-starter-web：起步依赖（Starter）

- 它是一个整合包，一行引入就带上 Web 开发所需的全部依赖：

  - Spring MVC

  - 内嵌 Tomcat

  - Jackson（JSON 处理）

  - Spring 核心和 AOP 等

3、spring-boot-starter-test（scope=test）

- 引入 JUnit、Mockito、Spring Test 等测试工具。
- test 作用域表示只在测试时使用，不会打进正式包。





#### 创建SpringBoot启动类

<img src="./assets/image-20261205171256233.png" alt="image-20261205171256233" style="zoom:50%;" />

```java
package com.itheima;

//导入 SpringApplication。它是 SpringBoot 提供的启动工具类，负责创建容器、启动 Tomcat 等。从本地仓库导入。
import org.springframework.boot.SpringApplication;

// 导入一个注解类型，表示这是一个 SpringBoot 启动类。
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication // SpringBoot启动类上固定的注解
public class QuickStartApp {
    public static void main(String[] args) {

        //参数一: 类名.class 固定写法
        //参数二: args  固定写法
        SpringApplication.run(QuickStartApp.class, args);
    }
}
```

- SpringApplication.run(...)：执行启动流程，包括创建 Spring 容器、加载自动配置、扫描并创建 Bean、启动内嵌 Tomcat。
- QuickStartApp.class：告诉 Spring 以这个类作为配置入口，读取它上面的 @SpringBootApplication，并以它所在的包作为扫描起点。
- args：把命令行参数传给 Spring，例如 --server.port=8081 可以修改端口。







#### 创建Controller类

```Java
package com.itheima.controller;

import org.springframework.web.bind.annotation.GetMapping;

import org.springframework.web.bind.annotation.RestController;

@RestController //标识当前类是一个请求处理类
public class HelloController {

    @GetMapping("/hello") //标识请求方式和路径
    public String hello(String name) {//接收参数
        //处理业务逻辑
        System.out.println("HelloController ... hello: " + name);

        //返回结果
        return "Hello " + name;
    }
}
```



import ...GetMapping / import ...RestController

含义:导入 Spring MVC 提供的两个注解。



@RestController

含义:告诉 Spring 这个类是请求处理类,也就是控制器。



@GetMapping("/hello")

含义：把 HTTP GET 请求、路径 /hello 与下面的方法绑定。当浏览器访问 http://localhost:8080/hello 时,Spring 就调用这个方法。

 原因：服务器收到请求后,要知道交给哪个方法处理。

@GetMapping表示仅仅接收Get请求，类似的注解还有@PostMapping、@PutMapping、@DeleteMapping

如果不确定前端发送的是哪种方式的请求，可以使用@RequestMapping，它可以接受所有类型的请求





#### 启动项目

在启动类上启动项目

![image-20261206151401936](./assets/image-20261206151401936.png)

然后打开浏览器，输入 `http://localhost:8080/hello?name=itheima`

<img src="./assets/image-20261206151439943.png" alt="image-20261206151439943" style="zoom:50%;" />









#### 配置文件

背景：

- 目前的代码运行起来后可以一直接受请求，是因为Spring Boot 内置了 Tomcat。
- 如果不做任何配置,项目启动后默认占用 8080 端口。
- 如果 8080 已被占用，或想换端口，就要改配置。



以该端口配置为例：

做法 在 src/main/resources 目录下新建一个 Spring Boot 配置文件,Spring Boot 启动时会自动读取。可选的文件名有三种:

- application.properties
- application.yml
- application.yaml



写法区别：

1、application.properties:键值对形式,没有层级。

```
server.port=8081
```

2、application.yml / application.yaml:两者语法一致,用缩进表示层级,更清晰,推荐使用。

```yaml
server:
  port: 8081
```



之前的页面改为访问：`http://localhost:8081/hello?name=itheima`







#### Web应用案例



##### demo结构

```
day06_springboot
└── src/main
    ├── java/com/itheima
    │   ├── QuickStartApp.java          (已有，启动类，未改动)
    │   ├── controller
    │   │   └── EmpController.java      ★新建：提供 /emps/list 接口
    │   └── pojo
    │       └── Emp.java                ★新建：员工实体（record）
    └── resources
        ├── emp.txt                     ★新建：员工数据（10 条，每行一个员工）
        └── static
            ├── emp.html                ★新建：前端页面
            └── avatar.svg              ★新建：头像占位图
```

请求流程

```
浏览器 ──① GET /emp.html──────▶ Tomcat 返回 static/emp.html
浏览器 ──② fetch /emps/list───▶ EmpController
                                 ③ 读 emp.txt → 逐行 split(",") → new Emp(...) → 过滤 → List<Emp>
浏览器 ◀─④ JSON 数组───────────  Jackson 自动转 JSON
        ⑤ JS 把 JSON 渲染成表格
```





##### 文件说明

1、resources/static/emp.html：放在 static 目录下，SpringBoot 会自动把它当作静态资源，所以可以直接访问 `http://localhost:8080/emp.html`。

- 页面加载后，JS 用 fetch('/emps/list') 发 ajax 请求。
- 拿到 JSON 后，渲染成表格。性别 1/2 和职位 1~5 在前端翻译成文字。
- 点「查询」会带上姓名、性别、职位参数，点「清空」会重置条件。

```html
<script>
// ① 发 ajax 请求
async function search() {
    const params = new URLSearchParams();      // 拼接 name/gender/job 查询参数
    const resp = await fetch('/emps/list?' + params.toString());
    const emps = await resp.json();            // 解析 JSON
    render(emps);
}
    
。。。
</script>
```



2、resources/emp.txt：数据文件，每行格式为 id,姓名,头像,性别,职位,入职日期,更新时间。

```
id,姓名,头像,性别,职位,入职日期,更新时间
1,谢逊,/avatar.svg,1,1,2023-06-09,2025-04-11T08:59:41

...
```



3、pojo/Emp.java：用 record 定义，字段对应 emp.txt 的每一列。Jackson 会把它序列化成 {"id":1,"name":"谢逊",...}。

```java
/**
 * 员工实体。record 会自动生成构造器和 getter，Jackson 序列化为 JSON 时字段名即属性名。
 * gender: 1 男, 2 女
 * job: 1 班主任, 2 学工主管, 3 讲师, 4 咨询师, 5 教研主管
 */
public record Emp(Integer id,
                  String name,
                  String image,
                  Integer gender,
                  Integer job,
                  String entrydate,
                  String updatetime) {
}
```



4、controller/EmpController.java：@RestController 加 @RequestMapping("/emps") 加 @GetMapping("/list")，对应路径 /emps/list。

- 用 ClassPathResource 读取 emp.txt，指定 UTF-8 以免中文乱码。
- 每行按逗号拆分，封装成 Emp，再按可选参数 name、gender、job 过滤。
- 返回 List<Emp>，由 SpringBoot 自动转成 JSON。

```java
@RestController                      // 返回值直接作为响应体（对象 → JSON）
@RequestMapping("/emps")             // 类级别路径
public class EmpController {

    @GetMapping("/list")             // 完整路径 /emps/list
    public List<Emp> list(String name, Integer gender, Integer job) throws IOException {
        List<Emp> result = new ArrayList<>();

        // ① 读取 classpath 下的 emp.txt，指定 UTF-8
        ClassPathResource resource = new ClassPathResource("emp.txt");
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(resource.getInputStream(), StandardCharsets.UTF_8))) {

            String line;
            while ((line = reader.readLine()) != null) {
                // ② 一行 → 一个 Emp
                String[] a = line.trim().split(",");
                Emp emp = new Emp(Integer.parseInt(a[0]), a[1], a[2],
                        Integer.parseInt(a[3]), Integer.parseInt(a[4]), a[5], a[6]);

                // ③ 条件过滤（参数为空则不过滤）
                if (name != null && !name.isBlank() && !emp.name().contains(name.trim())) continue;
                if (gender != null && !gender.equals(emp.gender())) continue;
                if (job != null && !job.equals(emp.job())) continue;

                result.add(emp);
            }
        }
        return result;               // ④ SpringBoot 自动转 JSON
    }
}
```



5、static/avatar.svg：所有员工共用的头像占位图。

```
src/main/resources/static/avatar.svg → http://localhost:8080/avatar.svg
```





##### 运行

运行 QuickStartApp.main()。

打开 `http://localhost:8080/emp.html`。

也可以直接访问 `http://localhost:8080/emps/list` 查看 JSON。





#### 三层架构

Controller 控制层：接收前端发来的请求，把请求交给 Service 处理，最后把结果响应给前端。

Service 业务逻辑层：处理具体业务，如数据的转换、过滤、校验、组合等。

Dao 数据访问层（持久层）：只负责对数据做增、删、改、查。





##### 请求全流程

Controller → Service → Dao → Service → Controller

![image-20261206163344044](./assets/image-20261206163344044.png)

![image-20261206163407041](./assets/image-20261206163407041.png)

![image-20261206163422494](./assets/image-20261206163422494.png)

![image-20261206163449789](./assets/image-20261206163449789.png)

![image-20261206163606209](./assets/image-20261206163606209.png)

![image-20261206163618138](./assets/image-20261206163618138.png)





##### 项目结构

启动类

![image-20261206165747510](./assets/image-20261206165747510.png)

控制层

![image-20261206165828434](./assets/image-20261206165828434.png)



Service层接口

![image-20261206165913104](./assets/image-20261206165913104.png)

Service层实现

![image-20261206170112777](./assets/image-20261206170112777.png)



数据访问层接口

![image-20261206170431562](./assets/image-20261206170431562.png)

数据访问层实现

![image-20261206170445027](./assets/image-20261206170445027.png)



数据源

![image-20261206170517804](./assets/image-20261206170517804.png)





##### 耦合问题

变更1：只修改数据读取方式

只需要修改数据读取类EmpDaoImpl内部的逻辑

不影响 Service 层。Service 只通过 `EmpDao` 接口的 `list()` 方法拿数据，Dao 内部怎么实现它并不关心。这是分层带来的好处。



变更2：换一套数据读取方式，比如读的数据库不同了。

server层也需要修改

![image-20261206171156123](./assets/image-20261206171156123.png)





#### Spring IOC & DI

IOC 控制反转：对象的创建与管理权，由程序员“反转”给容器

Bean：由 IOC 容器创建和管理的对象

DI 依赖注入：容器在运行时，把对象依赖的其他 Bean 提供给它



##### 问题

在之前的三层结构里，“用谁”和“怎么创建”，都由使用方自己说了算

![image-20261206173053389](./assets/image-20261206173053389.png)

Service 需要自己 `new EmpDaoImpl()`

这叫**层间耦合**。Service 本该只关心“我要一个能查员工的 Dao”，却连“具体是哪个类”也要自己决定。

如果换一套`EmpDaoImpl2()`进行实现

![image-20261206173429720](./assets/image-20261206173429720.png)





##### IOC 心智模型

把创建对象的控制权交出去

没有容器，自己new

![image-20261206175625026](./assets/image-20261206175625026.png)



 @Service 的作用是告诉 Spring的 IOC容器："启动时帮我 new EmpServiceImpl()，然后送过来。

在自己的文件里不用不再去 new 需要的对象了，而是交给 Spring容器去 new。

![image-20261206175656797](./assets/image-20261206175656797.png)





##### 容器启动

启动 → 扫描 → 实例化 → 注入 → 就绪

![image-20261206180510528](./assets/image-20261206180510528.png)

QuickStartApp.java

执行 `SpringApplication.run(...)`，创建 IOC 容器。此时容器是空的，类都只是磁盘上的源码。

```
SpringApplication.run(QuickStartApp.class, args);
```





![image-20261206180521857](./assets/image-20261206180521857.png)

组件扫描

容器扫描启动类所在包及子包，找出带有 `@Component` 系列注解的类。`Emp` 没有注解，会被跳过。

```
发现：EmpController  (@RestController)
发现：EmpServiceImpl (@Service)
发现：EmpDaoImpl     (@Repository)
跳过：Emp
```





![image-20261206180543598](./assets/image-20261206180543598.png)

创建 Bean

容器替程序员 `new` 出对象，以“Bean 名 → 对象”的形式存起来。此时字段还是 `null`。

```
empController   = new EmpController()
empServiceImpl  = new EmpServiceImpl()
empDaoImpl      = new EmpDaoImpl()
// 字段 empService / empDao 目前仍是 null
```





![image-20261206181921304](./assets/image-20261206181921304.png)

依赖注入 (DI)

容器检查 `@Autowired` 字段，按**类型**找到对应 Bean 并填进去。

```
empController.empService  = empServiceImpl
empServiceImpl.empDao     = empDaoImpl
```





![image-20261206182551963](./assets/image-20261206182551963.png)

可以接请求

所有 Bean 已就位、线都接好。请求到来时，直接使用现成对象，不再有任何 `new`。

```
GET /emps/list
  → empController.list()
  → empService.list()
  → empDao.list()
```





##### 声明Bean

怎么让一个类成为 Bean？

![image-20261206182958970](./assets/image-20261206182958970.png)

@Component　通用声明注解。类不属于三层中的任何一层（如工具类、配置类）时使用。其余三个注解都是它的“语义化”版本。

@Controller　标识控制层的类。功能上等同 @Component，更清楚地表明这是接收请求的类。

@Service　标识业务逻辑层的类，如 `EmpServiceImpl`。

@Repository　标识数据访问层的类，如 `EmpDaoImpl`。

@RestController　= `@Controller` + `@ResponseBody`。既声明了 Bean，又让方法返回值直接作为响应体（JSON）。



类 `EmpServiceImpl` 的默认 Bean 名：`empServiceImpl`

可以自定义：`@Service("DataRead")` → Bean 名变为 `DataRead`





##### 组件扫描

Spring Boot 默认只扫描启动类所在的包及其子包。



启动类 QuickStartApp 所在包：com.itheima

![image-20261206183430383](./assets/image-20261206183430383.png)



启动类 QuickStartApp 所在包：com.itheima.controller

![image-20261206183546480](./assets/image-20261206183546480.png)



启动类 QuickStartApp 所在包：com.itheima.dao.impl

![image-20261206183727059](./assets/image-20261206183727059.png)



Bean 必须同时满足两个条件，① 类上有声明注解，② 位于扫描范围内。





##### DI与冲突

注入时，容器拿字段的**类型**去 Bean 池里找。

`@Autowired` 是 Spring 的自动注入（依赖注入，DI）注解，加上`@Autowired` 后，Spring 容器会自动从 Bean 池里找一个匹配的对象，赋给它。



池里的 EmpDao 类型 Bean，一个都没有

![image-20261207005857161](./assets/image-20261207005857161.png)



池里的 EmpDao 类型 Bean，一个

![image-20261207010901470](./assets/image-20261207010901470.png)



池里的 EmpDao 类型 Bean，两个，出现冲突，不知道选谁

![image-20261207010932666](./assets/image-20261207010932666.png)



`@Primary`给其中一个Bean打上首选标签

![image-20261207232317992](./assets/image-20261207232317992.png)



`@Qualifier("名")`在注入处按名字指定要注入的依赖对象

![image-20261207232810253](./assets/image-20261207232810253.png)



`@Resource(name="名")`，直接按名字找。前面两种方式都要先筛选一遍类型

![image-20261207233000628](./assets/image-20261207233000628.png)



让字段名等于 Bean 名

![image-20261207233330387](./assets/image-20261207233330387.png)





##### 实际代码改造

Controller 控制层

取消类的引用，自己不在new，不保存实现类

<img src="./assets/image-20261209110155841.png" alt="image-20261209110155841" style="zoom: 67%;" />

给字段加 `@Autowired`

<img src="./assets/image-20261209110210302.png" alt="image-20261209110210302" style="zoom:67%;" />



Service 业务层

不在引入类并new出来

<img src="./assets/image-20261209110740310.png" alt="image-20261209110740310" style="zoom:67%;" />

在当前文件负责业务的 类上加 `@Service`：声明成 Bean，字段加 `@Autowired`

<img src="./assets/image-20261209110854595.png" alt="image-20261209110854595" style="zoom:67%;" />



Repository数据访问层

类上加 `@Repository`：声明成 Bean

依赖链最末端，不依赖别的Bean

以后该文件中的类换成 `EmpDaoImpl2`，Service层一行代码都不用改。（只要该文件中只有一个类是EmpDao）的实现类

<img src="./assets/image-20261209111656821.png" alt="image-20261209111656821" style="zoom:67%;" />







