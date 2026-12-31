

### 环境

Java：源码（`.java`）→ 编译成字节码（`.class`）→ JVM（Java 虚拟机） 解释执行字节码 →（热点代码）JIT 编译成机器码 → CPU 直接执行





#### 安装JDK

JDK（Java Development Kit：Java开发者工具包) 是开发Java程序的基石，必须安装JDK才能开发Java代码



1、下载的jdk-21

2、添加环境变量，变量名JAVA_HOME，变量值为 JDK安装路径

<img src="./assets/image-20261117225552294.png" alt="image-20261117225552294" style="zoom:50%;" />



3、添加环境变量，在环境变量`path`中追加一个值 `%JAVA_HOME%\bin`

<img src="./assets/image-20261117225633317.png" alt="image-20261117225633317" style="zoom:50%;" />



4、验证配置：打开新CMD，输入 `java -version` ，显示版本信息即成功

![image-20261117225703340](./assets/image-20261117225703340.png)





#### 安装IDEA

2026.4.1版本的idea,默认集成JDK26, 生成的主方法不适配JDK21, 我们可以通过如下操作修改

<img src="./assets/image-20261117230807684.png" alt="image-20261117230807684" style="zoom: 25%;" />

<img src="./assets/image-20261117230824318.png" alt="image-20261117230824318" style="zoom: 50%;" />

<img src="./assets/image-20261117230839286.png" alt="image-20261117230839286" style="zoom:50%;" />





#### IDEA快捷键

| 快捷键                            | 功能效果               |
| --------------------------------- | ---------------------- |
| Ctrl+C　Ctrl+V　Ctrl+X            | 复制　粘贴　剪切       |
| Ctrl+Z　Ctrl+Y                    | 撤销　反撤销           |
| main/psvm、sout、…                | 快速键入相关代码       |
| Ctrl + D                          | 复制当前行数据到下一行 |
| Ctrl + ALT + L                    | 格式化代码             |
| ALT + SHIFT + ↑ , ALT + SHIFT + ↓ | 上下移动当前代码       |
| Ctrl + / , Ctrl + Shift + /       | 单行注释，多行注释     |





#### 项目结构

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





#### 运行程序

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

<img src="./assets/image-20261118091729000.png" alt="image-20261118091729000" style="zoom:67%;" />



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

用同样的方法名实现”相似功能“（"计算两个数的和" "计算三个数的和”），减少记忆多个方法名的成本。



比如 JDK 提供的`print()`方法，调用方法的时候，Java虚拟机根据传入参数的不同来区分同名的方法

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

    //以下全是add方法
    // 2个double数相加
    public static double add(double a, double b) {
        return a + b;
    }

    // 2个int数相加
    public static int add(int a, int b) {
        return a + b;
    }

    // 3个int数相加
    public static int add(int a, int b, int c) {
        return a + b + c;
    }
    
	// 4个int数相加
    public static int add(int a, int b, int c, int d) {
        return a + b + c + d;
    }
}
```







#### 静态 / 实例方法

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
```

```Java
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
```

```Java
String(byte[] bytes) //将字节数组转换成字符串
byte[] arr = {97, 98, 99};
String s3 = new String(arr);// abc , 功能性构造, 可以将字节数组转换成字符串
```

```Java
String(char[] value) //将字符数组转换成字符串
char[] arr1 = {'a', 'b', 'c'};
String s4 = new String(arr1);// "abc" 功能性构造, 可以将字符数组转换成字符串
```



StringBuilder

也是字符串处理类

String对象一旦创建，内容就固定了；StringBuilder对象创建后，内容可以直接在原对象上修改



StringBuilder：在原对象上修改

```Java
StringBuilder sb = new StringBuilder("abc");
StringBuilder oldSb = sb;             // 记住原来的对象
sb.append("d");                       // 不需要写 sb = ...
System.out.println(oldSb);            // abcd  原对象的内容变了
System.out.println(oldSb == sb);      // true  还是同一个对象
```

在循环拼接时，在原对象上修改最为有用

```Java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);                     // 一直复用同一个 builder
}
String result = sb.toString();        // 最后才生成 String
```

如果在循环里写 `s = s + i`，每一轮都会创建新字符串并复制已有内容，循环次数多时会明显变慢。



String：拼接产生只会新对象

```java
String s = "abc";
String old = s;                       // 记住原来的对象
s = s + "d";
System.out.println(old);              // abc   原对象没变
System.out.println(s);                // abcd
System.out.println(old == s);         // false 已经不是同一个对象
```

















## 面向对象







### 骨架

接口：相当于合同，规定类需要有什么属性，必须实现哪些方法。

抽象类：半成品图纸，留有空白，类里面可以声明抽象方法（不用写方法体），不能new。

具体类：完整图纸，每个方法必须用代码完整实现，可以 new 出对象。



![image-20261228094721812](./assets/image-20261228094721812.png)

编译期：javac把.java源代码翻译成.class字节码的阶段，语法错误和类型错误在这个时候报出。

运行期：JVM 执行字节码的阶段。对象在这时创建，方法在这时真正执行。

编译器就像一张纸，运行期是一个过程

<img src="./assets/image-20261229205156092.png" alt="image-20261229205156092" style="zoom:67%;" />



Java设计核心思路

先签合同，再干活：每个变量都必须先声明类型。类型就是合同，编译器是质检员：类不符合合同，代码直接编译不过。

依赖合同，不依赖具体的人：代码只认接口，不认具体实现类。实现可以随时替换，调用方一行都不用改。

 一切都是对象：数据是对象，集合是对象，连“一段行为”（排序规则、过滤条件）也要装进对象里传递。→ 所以才有匿名内部类、Lambda、函数式接口。





### 类与对象



类 class

用 class 声明的一种类型，定义了这类对象拥有哪些数据（字段）和行为（方法）



对象（实例）

运行期按某个类创建出来的实体（通常用 new），存放在堆中，有自己的一份实例字段值。



引用变量

类型为引用类型（类、接口、数组等）的变量，它的值是某个对象的引用，或者 null（不指向任何对象）。



垃圾回收GC

JVM自动回收 "不可达" 对象所占内存的机制。不可达指程序中已经没有任何途径能够访问到它。





#### 语法

Student.java —— 一张完整的图纸

```Java
public class Student {
    // ① static 字段：印在图纸上，所有对象共享一份（Student.count）
    private static int count = 0;

    // ② 实例字段：每台“电视”各有一份。private = 藏在外壳里面
    private String name;
    private int age;

    // ③ 构造器：出厂设置。与类同名、没有返回值，new 的时候自动调用
    public Student(String name, int age) {
        this.name = name;       // this = “我这台对象自己”
        this.age = age;
        count++;
    }

    // ④ 实例方法：面板上的按钮，操作的是“这台对象”的数据
    public void setName(String name) {
        if (name == null || name.isBlank()) {   // 封装的意义：在入口处把关
            throw new IllegalArgumentException("姓名不能为空");
        }
        this.name = name;
    }
    public String getName() { return name; }

    // ⑤ static 方法：属于图纸本身，不需要任何对象就能调用
    public static int getCount() { return count; }
}
```



对比

类 class = 电视机的设计图纸（只有一份，写在代码里）。

对象 object = 按图纸在工厂（堆内存）里造出来的一台台电视，每台有自己的频道、音量（字段值）。

引用变量 = 遥控器。`Student s1` 只是买了个遥控器；`= new Student()` 才是造了一台电视并让遥控器对准它。

多个遥控器可以对准同一台电视





#### 内存

注意，对于每个加载进来的类，堆里都会有一个代表它的`Class`对象。类结构信息和方法字节码都在元空间中，代表最右侧的图纸区。



例子如下，Student 类代码在最底部

![image-20261221163320820](./assets/image-20261221163320820.png)



**new** 在堆里按 Student 图纸造了一个对象（地址 0x1A），构造器设置 name/age 并让 count+1；然后 **=** 把**地址**交给遥控器 s1。s1 里存的是地址，不是对象本身。

count是静态字段，所有对象共享，所以不放在堆中的对象里。

![image-20261221164352107](./assets/image-20261221164352107.png)



又 new 了一次 → 堆里出现第二台“电视”。两个对象各有自己的 name/age，但 **static count 只有一份**，印在图纸上，现在是 2。

![image-20261221164623944](./assets/image-20261221164623944.png)



s3复制了s1的地址。现在两个遥控器对准同一台电视（指向同一个对象），堆里仍然只有 2 个对象。

![image-20261221164820639](./assets/image-20261221164820639.png)



通过 s3 按下 setName 按钮——改的是 0x1A 这个对象本身的属性值。

![image-20261221165540735](./assets/image-20261221165540735.png)



控制台输出：张三丰。通过 s1 去看，名字也变了，因为 s1 和 s3 指向同一个对象。

![image-20261221165732623](./assets/image-20261221165732623.png)



s2 = null：遥控器 s2 不再对准任何东西。0x2B 对象没有任何遥控器指向了，成了垃圾，GC 会在某个时刻自动回收它。

![image-20261221165814383](./assets/image-20261221165814383.png)



声明了遥控器 s4，值是 null——它没有对准任何电视。

![image-20261221170008794](./assets/image-20261221170008794.png)



NullPointerException：对着空气按遥控器。变量是null却被调用了方法。

![image-20261221170031126](./assets/image-20261221170031126.png)







### 接口

接口 interface

用 `interface` 声明的一种引用类型，主要声明一组抽象方法，描述实现者必须具备的能力。



实现类

用 `implements` 声明实现某个接口的类。



抽象方法

只有声明、没有方法体的方法。



公司招聘不会写“我们要张三”，而是写岗位说明书：“会收款、会退款”。任何人只要签了这份说明书（implements）并做到这些事，就能上岗。

接口，合同：只有方法签名

```Java
public interface Payer {
    boolean pay(long cents);    // 默认就是 public abstract
    boolean refund(long cents);
}
```

实现类，签合同的具体员工

```Java
public class AlipayPayer implements Payer {
    public boolean pay(long cents) {
        // 调支付宝 SDK 收款
        return true;
    }

    public boolean refund(long cents) {
        // 退回支付宝账户
        return true;
    }
}
```

方法`OrderService(Payer payer) {... }`，传入的参数只能是用`implements Payer`声明的实现类

![image-20261221172935287](./assets/image-20261221172935287.png)





#### 心智模型

可以如此这般想象：AlipayPayer执行方法`payer.pay(100)`，调用穿过接口

<img src="./assets/image-20261229201210718.png" alt="image-20261229201210718" style="zoom:67%;" />

WechatPayer执行`payer.pay(100)`方法同样

<img src="./assets/image-20261229201332574.png" alt="image-20261229201332574" style="zoom:67%;" />

不实现推看方案直接编译报错：

<img src="./assets/image-20261229201424060.png" alt="image-20261229201424060" style="zoom:67%;" />





#### 有无区别

每个支付类各写各的方法，里面的方法名也不统一

```Java
class AlipayPayer { void aliPay(long c);   void aliRefund(long c);   }
class WechatPayer { void wxPay(long c);    void wxRefund(long c);    }
class BankPayer   { void transfer(long c); void reverse(long c);     }
class UnionPayer  { void unionPay(long c); void unionRefund(long c); }  // ← 新增
```

每种Service都得认识所有的支付类里的方法，下单服务类里要写所有支付方式的Pay方法，退款服务类同理

```Java
class OrderService {
    void checkout(String type, long cents) {
        switch (type) {
            case "alipay" -> new AlipayPayer().aliPay(cents);
            case "wechat" -> new WechatPayer().wxPay(cents);
            case "bank"   -> new BankPayer().transfer(cents);
            case "union"  -> new UnionPayer().unionPay(cents);     // ← 要改
        }
    }
}

class RefundService {
    void cancel(String type, long cents) {
        switch (type) {
            case "alipay" -> new AlipayPayer().aliRefund(cents);
            case "wechat" -> new WechatPayer().wxRefund(cents);
            case "bank"   -> new BankPayer().reverse(cents);
            case "union"  -> new UnionPayer().unionRefund(cents);  // ← 又要改
        }
    }
}

class VipService {
    void openVip(String type) {
        switch (type) {
            case "alipay" -> new AlipayPayer().aliPay(19900);
            case "wechat" -> new WechatPayer().wxPay(19900);
            case "bank"   -> new BankPayer().transfer(19900);
            case "union"  -> new UnionPayer().unionPay(19900);     // ← 还要改
        }
    }
}
```

<img src="./assets/image-20261229204202580.png" alt="image-20261229204202580" style="zoom:67%;" />



如果有接口，就相当于制定了一个共同的标准，所有的支付方式类都可以按照Pay接口定义的规则进行实现

```Java
interface Payer {
    void pay(long cents);
    void refund(long cents);
}

class AlipayPayer implements Payer { /* pay、refund：调支付宝 */ }
class WechatPayer implements Payer { /* pay、refund：调微信 */ }
class BankPayer   implements Payer { /* pay、refund：调银行 */ }
class UnionPayer  implements Payer { /* pay、refund：调银联 */ }   // ← 新增
```

服务类就只需要认符合Pay接口的实现类即可

```Java
class OrderService {
    void checkout(Payer payer, long cents) { payer.pay(cents); }
}

class RefundService {
    void cancel(Payer payer, long cents)   { payer.refund(cents); }
}

class VipService {
    void openVip(Payer payer)              { payer.pay(19900); }
}
```

<img src="./assets/image-20261229204959543.png" alt="image-20261229204959543" style="zoom:67%;" />







### 多态

沿用上述例子，完整的语法：`声明类型 变量名 = new 实际类型();`



声明类型、实际类型

声明变量时写的类型，编译器据此检查能调用什么。实际类型是 new 后面接的类，决定了方法具体实现用的代码。



重写 override

子类或者实现类为继承过来的方法重新写一份代码，覆盖之前的实现方式。



多态

由于该性质，实际类型只需要是声明类型的子类就行，只不过new出来的对象只能使用声明类型里规定的方法

```Java
List<Integer> list   =   new ArrayList<>();
// 声明类型 List             实际类型 ArrayList

// 变量 list ───指向───▶ 堆中的 ArrayList 对象
```



下面的例子展示不同声明类型和实际类型的兼容性，以及不同声明类型导致可用方法不同的区别

声明类型`Object`只提供了`toString()`方法，不管实际类型是哪种

![image-20261223112420062](./assets/image-20261223112420062.png)

![image-20261223112755494](./assets/image-20261223112755494.png)



声明类型换成`Collection<Integer>`，实际类型可使用的方法多了三种

![image-20261223112911632](./assets/image-20261223112911632.png)



声明类型换成`List<Integer>`，实际类型可使用的方法又多了两种。

写法含义：“我只打算用接口列表上的功能（add / get / size / 遍历），至于具体是谁来实现，现在是选用ArrayList，将来想换成 `LinkedList` 或 `CopyOnWriteArrayList`，只改右边这一处。”

![image-20261223113212646](./assets/image-20261223113212646.png)



实际类型换成`HashSet<Integer>`，就会出现不兼容的类型：`HashSet<Integer>` 无法转换为 `List<Integer>`，

![image-20261223113903082](./assets/image-20261223113903082.png)

换成`Set<Integer>`就可以了

![image-20261223113825030](./assets/image-20261223113825030.png)

正好对应了集合的继承关系图，实际类型`HashSet`继承自蓝色接口`Set<E>`

<img src="./assets/image-20261223113646868.png" alt="image-20261223113646868" style="zoom: 80%;" />





### 继承 / 抽象类 / 组合



#### 继承

继承 extend

在已有类（父类）的基础上定义要给新类（子类）。子类可以继承父类中可访问的字段和方法，可以新增成员或重写方法。

```java
public 子类 extends 父类 {
}
```



super

子类中用来访问父类部分的关键字：`super(...)`调用父类构造器，`super.方法()`调用父类版本的方法





#### 抽象类

抽象类 abstract

用abstract声明、不能直接实例化的类。可以有字段、构造器、已实现的方法和抽象方法，非抽象子类必须实现所有抽象方法。



final

不可再改，修饰类则不能被继承，修饰方法则不能被重写，修饰变量则只能赋值一次。



模板方法

一种设计模式，父类在方法里固定步骤顺序，把其中某些步骤交给子类实现



抽象父类定流程

```Java
public abstract class Animal {
    protected String name;
    public Animal(String name) { this.name = name; }

    // 固定流程：所有动物的一天都是这样（final：子类不许改流程）
    public final void dailyRoutine() {
        wakeUp();
        speak();          // ← 空白步骤，每种动物不一样
        eat();
    }
    private void wakeUp() { System.out.println(name + " 醒了"); }
    public void eat()     { System.out.println(name + " 吃东西"); }

    public abstract void speak();   // 抽象方法：只有声明，没有方法体
}
```

子类填空白

```Java
public class Dog extends Animal {
    public Dog(String name) { super(name); }   // super(...)：先把父类那部分初始化
    @Override public void speak() { System.out.println("汪汪！"); }     // 重写父类的抽象方法
    public void fetch() { System.out.println(name + " 去捡球"); }
}
```

```Java
public class Cat extends Animal {
    public Cat(String name) { super(name); }
    @Override public void speak() { System.out.println("喵~"); }
    @Override public void eat()   { System.out.println(name + " 挑剔地吃了两口"); }  // 重写父类已有方法
}
```



对比：

class普通类：每个步骤都画好了，可以直接new。

abstract class 抽象类：半成品图纸，通用流程已经写好，通常留几个“空白流程”（抽象方法）让子类填。只要声明为abstract就不能new，即使一个空白都没有。

interface：纯合同，一个步骤都不画，只列出必须会做的事。





#### 组合

继承的缺陷：能力被一次性绑死，父类一改，子类都要受影响。



组合

一个类把另一个类的对象作为自己的字段，通过调用它来完成功能（has-a 关系）。把调用转交这个字段的做法叫做委托。



组合，能力像零件一样装配

```Java
// 1. 把“会变化的能力”抽成接口（合同）
interface FlyBehavior { void fly(); }
class Wings  implements FlyBehavior { public void fly() { System.out.println("扑腾翅膀飞"); } }
class Rocket implements FlyBehavior { public void fly() { System.out.println("🚀 火箭推进"); } }
class NoFly  implements FlyBehavior { public void fly() { } }

// 2. 鸭子“有一个”飞行能力（has-a），而不是“是一种”会飞的东西
class Duck {
    private final FlyBehavior flyBehavior;          // 依赖的是接口！
    Duck(FlyBehavior flyBehavior) { this.flyBehavior = flyBehavior; }
    void performFly() { flyBehavior.fly(); }        // 委托给零件去做
}

// 3. 像拼乐高一样装配
Duck mallard = new Duck(new Wings());  // 绿头鸭（正常飞）
Duck rubber  = new Duck(new NoFly());  // 橡皮鸭（不会飞）
Duck robot   = new Duck(new Rocket());  // 机器鸭（火箭飞行）
```

三种鸭子，同一种Duck类，所持方法不同

<img src="./assets/image-20261230100020979.png" alt="image-20261230100020979" style="zoom:67%;" />

等到用的时候接入不同的方法

<img src="./assets/image-20261230095933807.png" alt="image-20261230095933807" style="zoom:67%;" />



继承，能力父类被打包绑死

```Java
class Duck {
    void fly()   { System.out.println("扑腾翅膀飞"); }
    void quack() { System.out.println("嘎嘎"); }
}

// 橡皮鸭
class RubberDuck extends Duck {
    @Override void fly() { /* 不会飞……只能留空？抛异常？ */ }
    @Override void quack() { System.out.println("吱吱"); }
}
```





### 泛型



泛型

定义类、接口或方法时，用类型参数替代具体类型，像函数参数一样，使用时再指定。



类型参数 / 类型实参

`class Box<T>` 中的 `T` 是类型参数（占位符）；`Box<String>` 中填入的 `String` 是类型实参，只能是引用类型。

写类的人：`class Box<T>` = “这是一个装 ___ 的盒子📦”，T 是留给使用者的空格。

用类的人：`Box<Apple>` = 填上空格，给盒子贴上“只装苹果”的标签🏷️。



有泛型，不符合规范的数据无法被添加进来

<img src="./assets/image-20261223171306771.png" alt="image-20261223171306771" style="zoom:67%;" />

<img src="./assets/image-20261223171319339.png" alt="image-20261223171319339" style="zoom:67%;" />



没泛型，所有的类型都能被添加进来，后续进行遍历求和的时候就会出错

<img src="./assets/image-20261223171554102.png" alt="image-20261223171554102" style="zoom:67%;" />





#### 泛型写法

带泛型的类 / 带泛型的接口 / 带泛型的方法

```Java
// 泛型类：T 是图纸上的空格
public class Box<T> {
    private T item;
    public void put(T item) { this.item = item; }
    public T get() { return item; }
}
Box<String> b = new Box<>();     // 填空：T = String
b.put("hi");
String s = b.get();              // 不用强转

// 泛型接口：JDK 里的 List 就是这么定义的
public interface List<E> { boolean add(E e); E get(int index); /* ... */ }

// 泛型方法：<T> 写在返回值前面，表示“这个方法自带一个空格”
public static <T> T first(List<T> list) { return list.get(0); }
Integer n = first(List.of(3, 1, 2));    // 编译器自动推断 T = Integer
```

泛型方法解析

- `<T>`：“先打个招呼，下面的 `T` 是占位符，具体是什么类型，调用时再说。”
- 返回值 `T`：“我还你一个 T，和列表里装的是同一种。”
- `List<T>`：“给我一个列表，里面装的都是 T。”





复杂泛型签名

| `List<UserVO>`              | 一列 UserVO                                             |
| --------------------------- | ------------------------------------------------------- |
| `Map<String, Integer>`      | 一张表：键是 String，值是 Integer（如 单词 → 出现次数） |
| `Map<Long, List<Order>>`    | 一张表：键是用户 id，值是“这个用户的一列订单”           |
| `Result<PageInfo<UserVO>>`  | 统一返回结果，里面装着分页信息，分页里装着一列 UserVO   |
| `Optional<User>`            | 一个“可能装着 User、也可能是空”的盒子                   |
| `Function<String, Integer>` | 一个动作：输入 String，输出 Integer（§8）               |





### 包装类

为什么是 `List<Integer>` 而不是 `List<int>`？

因为泛型的空格只能填引用类型（遥控器能对准的东西）。所以每种基本类型都配了一个包装类：`Integer Long Double Boolean Character…`



基本类型

Java 内置的 8 种类型，变量直接保存值本身，不是对象，不能为 `null`。

8 种基本类型（`byte short int long float double char boolean`）不是对象，值直接放在变量里，没有遥控器、没有方法，速度快。



引用类型

类、接口、数组、enum、record 等类型，变量保存的是对象的引用。



**包装类**

与每个基本类型一一对应的类（如 `int` ↔ `Integer`），把基本类型的值封装成对象。



装箱 / 拆箱

基本类型转成包装类叫装箱，反过来叫拆箱；编译器会在需要时自动插入转换。



编译器自动装箱 / 拆箱

```Java
List<Integer> nums = new ArrayList<>();
nums.add(5);                 // 自动装箱：5 → Integer.valueOf(5)
int x = nums.get(0);         // 自动拆箱：Integer → int

// ⚠️ 坑 1：Integer 是对象，== 比较的是“是不是同一个盒子”
Integer a = 1000, b = 1000;
System.out.println(a == b);       // false！（-128~127 有缓存，碰巧会是 true，更迷惑）
System.out.println(a.equals(b));  // true —— 比较对象内容永远用 equals

// ⚠️ 坑 2：盒子可能是空的
Integer maybe = null;
int y = maybe;               // 💥 NullPointerException：拆一个空盒子
```



`<? extends T>` 和 `<? super T>`

根据继承树关系，限制元素类型，extends向下兼容类型，super向上兼容类型

有继承树如下：

```
Object
  └── Animal
        ├── Dog
        └── Cat
```

| 写法                     | 元素类型限制                                | 取出来是 |
| ------------------------ | ------------------------------------------- | -------- |
| `List<? extends Animal>` | `List<Animal>`、`List<Dog>`、`List<Cat>`    | `Animal` |
| `List<? super Dog>`      | `List<Dog>`、`List<Animal>`、`List<Object>` | `Object` |

实现类集合、里面元素的类（class），被限制为Animal类的子类

```Java
List<? extends Animal> a;
a = new ArrayList<Dog>();      // ✅
a = new LinkedList<Cat>();     // ✅ 实现类随便换
a = new ArrayList<Object>();   // ❌ 元素类型超出范围
```

这里被限制为Dog类的父类

```Java
List<? super Dog> list = new ArrayList<Animal>();  // 列表类型：Dog 或更高层
Object o = list.get(0);          // 取出来只能保证是 Object
```





### 集合

“接口 + 实现类” 的容器家族



数组：长度固定、元素类型相同、按下标访问的对象。

集合框架：`java.util`中用来存放和操作一组对象的接口、实现类和工具方法



|          | 数组 `int[]`                             | 集合（如 `ArrayList`）                     |
| :------- | :--------------------------------------- | ------------------------------------------ |
| 是什么   | 语言内建的最原始结构：一排固定数量的格子 | JDK 用普通 Java 类写出来的**“智能容器”库** |
| 长度     | new 的时候定死，不能变                   | 自动增长                                   |
| 能力     | 只有 `arr[i]` 和 `length`                | add / remove / contains / sort / stream …  |
| 能装什么 | 基本类型和对象都行                       | 只能装对象（所以要包装类）                 |
| 常见场景 | 底层、算法、`main(String[] args)`        | 业务代码里几乎全用集合                     |



集合实现类的名字：底层结构 + 接口名

Array + List = 用数组实现的列表

Linked + List = 用链表实现的列表

Hash + Set = 用哈希表实现的集合

`Tree`+`Map` = 用红黑树实现的映射表

后半截（接口）告诉“能怎么用”，前半截告诉“底层怎么存、性能特点是什么”。





#### 家族树

![image-20261224155334729](./assets/image-20261224155334729.png)

单列和双列

![image-20261224161239920](./assets/image-20261224161239920.png)





#### 接口：List、Set、Queue / Deque、Map



List：一排带编号的座位，同一个人可以占两个座位；中间插队，后面的人全部挪号。

<img src="./assets/image-20261224160311958.png" alt="image-20261224160311958" style="zoom:67%;" />



Set：一个门口有保安的圈子，唯一。

没有座位号，只能问“在不在里面”。

<img src="./assets/image-20261224160428250.png" alt="image-20261224160428250" style="zoom:67%;" />



Queue / Deque：一根管子，端口。不关心中间，只关心“下一个出来的是谁”。Deque 两头都能进出：同端进出是**栈**，一端进另一端出是**队列**。

<img src="./assets/image-20261224160810825.png" alt="image-20261224160810825" style="zoom:67%;" />



双列：Map 是一本可以按词条直接翻到的字典。永远从**键**出发找值。同一个键再 `put`，不是多一行，而是换掉右边。

<img src="./assets/image-20261224161652452.png" alt="image-20261224161652452" style="zoom:67%;" />

Map 想遍历，就先变成单列——竖着切左边（`Set<K>`）、竖着切右边（`Collection<V>`）、或横着一行行切（`Set<Map.Entry<K,V>>`）。

<img src="./assets/image-20261224161711541.png" alt="image-20261224161711541" style="zoom:67%;" />

<img src="./assets/image-20261224161757456.png" alt="image-20261224161757456" style="zoom:67%;" />

<img src="./assets/image-20261224162125582.png" alt="image-20261224162125582" style="zoom:67%;" />













### enum

枚举 enum：固定几个对象，类自己把对象全造好，别人只能拿，不能 new。

enum 是缩写版本的 class，写几行，编译器在背后补成一个完整的类。

![image-20261224165551008](./assets/image-20261224165551008.png)

左侧实际写的，右侧等效代码

> PAID(1, "已支付")不是方法，而是造一个对象，起名叫 PAID，构造参数是1和 已支付。

第一次用到 OrderStatus：类初始化，构造器执行 3 次，造出 3 个对象，分别挂在 3 个静态字段上。此后不会再造。

<img src="./../../知识/assets/image-20261224170239985.png" alt="image-20261224170239985" style="zoom: 67%;" />



之后执行：

```Java
OrderStatus s = OrderStatus.PAID;
s.getDesc();                // "已支付"
```

把 PAID 字段里保存的**引用**复制给 s。然后就能用声明类`OrderStatus`提供的`getDesc()`方法

<img src="./assets/image-20261224170338722.png" alt="image-20261224170338722" style="zoom:67%;" />





### record

记录类 record：一种装数据的对象，想 new 几个都行，造好后字段不能换。

record 是缩写版本的 class，写几行，编译器在背后补成一个完整的类。实际上就是语法糖

![image-20261224170726283](./assets/image-20261224170726283.png)

左侧实际写，右侧等效对照



唯一的 UserDTO 类继承 Record 类，括号里面声明了这个Record中有哪些方法。

```Java
var a = new UserDTO(1L, "张三");
var b = new UserDTO(1L, "张三");
a.name();       // "张三"（不是 getName()）
a.equals(b);    // true  内容一样，equals比的是内容
a == b;         // false “==”比的是地址是否一致
```







### Lambda

> **痛点：**Java 的规矩是“一切皆对象”，方法不能脱离对象单独存在。那如果我想把“按年龄排序”这个规则传给 `sort()` 呢？只能把规则装进一个对象里传过去——于是要写接口、写实现类、再 new……为了一行比较逻辑，写了七八行仪式代码。

Lambda可以让开发者把一段规则、当作参数传递sort方法，让sort方法在需要的时候调用

```Java
users.sort((a, b) -> Integer.compare(a.getAge(), b.getAge()));
```



以集合List为例，`sort` 是 `List` 自带的方法，必须接收一个实现了 `Comparator` 接口的对象，`Comparator` 接口的核心只有这一个需要实现的方法：

```java
public interface Comparator<T> {
 int compare(T a, T b);
 // 其余是 default 和 static 方法，不用你实现
}
```

这里定义一个users列表

```Java
List<User> users;

// sort 的声明（简化版）
void sort(Comparator<User> c);
```



没有Lambda时候，如果要使用sort方法，就要给方法里面传进去一个对象：

1、传一个对象进去

声明一个类，名叫`AgeComparator`，实现`Comparator`接口，`<User>`表示比较的对象是 User，@Override告诉编译“这个方法是在实现父类型的方法”。

`compare`方法接收两个 User，返回一个整数。最后通过`new AgeComparator()`创建一个比较器对象，`sort`按照比较器返回的值排序。

```Java
class AgeComparator implements Comparator<User> {
    @Override
    public int compare(User a, User b) {
        return Integer.compare(a.getAge(), b.getAge());
    }
}
users.sort(new AgeComparator());
```

2、用匿名类

通过内部匿名类当场创造一个实现了`Comparator<User>`的对象，比较规则写在大括号里。这个类只用这一次，所以不给它起名字。

```java
users.sort(new Comparator<User>() {
    @Override
    public int compare(User a, User b) { ... }
})
```





### Stream

对一个数据源（如集合）的元素做一连串处理的对象。



中间操作

`filter / map / sorted` 等返回新 Stream 的操作，只登记步骤，不立即执行。

终结操作

`toList / collect / count / forEach` 等触发整条流水线执行、得出结果或产生效果的操作。



```java
List<String> result = names.stream()
        .filter(s -> s.length() > 3)     // 筛：只要长度 > 3 的
        .map(String::toUpperCase)        // 变：转大写
        .sorted()                        // 排：字母顺序
        .toList();                       // 装箱：收集成 List（Java 16+）
```

![image-20261225132917417](./assets/image-20261225132917417.png)





### 注解

Spring Boot 代码里 `@` 满天飞。注解自己什么都不做，谁读它，谁干活。

> 有些信息不是程序逻辑，而是给工具看的：“这个方法是重写父类的吗？” “这个类要交给 Spring 管理吗？” “这个方法要处理哪个 URL?”。早些年这些信息写在一大堆xml文件里，代码和配置两头跑，改一个类名要改两处。



定义：用 `@` 附加在类、方法、字段、参数等代码元素上的元数据（描述代码的数据）。它本身不执行任何逻辑，要由编译器、注解处理器读取后才执行作用。



在Spring Boot中，@Service 只是在类上写了 “我是个服务” ，真的去 new 这个类的，是启动时扫描到这张便利贴的 Spring。去掉 Spring，这张便利贴就毫无作用。



Lombok 注解：写一行标记，编译时长出一片代码

<img src="./assets/image-20261225135122547.png" alt="image-20261225135122547"  />

javac + Lombok 处理器、看到注解，就往语法树里补方法。

`@Data` 生成的是一个“数据对象”几乎都要写的样板方法，分四组：

| 方法                      | 作用                           |
| ------------------------- | ------------------------------ |
| `getXxx()`                | 从类外**读取**私有字段         |
| `setXxx()`                | 从类外**修改**私有字段         |
| `equals()` / `hashCode()` | 按**内容**判断两个对象是否相同 |
| `toString()`              | 把对象打印成**可读文字**       |



还有一种元注解，用来修饰注解的注解

```Java
@Target(ElementType.METHOD)              // 便利贴能贴在哪：方法上
@Retention(RetentionPolicy.RUNTIME)      // 便利贴保留到什么时候：运行时（框架才能通过反射读到）
public @interface LogTime {
    String value() default "";           // 便利贴上可以写的“栏位”
}

@LogTime("查询用户")                       // 使用：只有一个 value 栏位时可以省略 value=
public List<User> list() { ... }
// 然后需要有代码（比如 Spring AOP 切面）去读取 @LogTime 并真正计时——否则它什么也不做
```





### 定义表

| 术语                   | 定义                                                         |
| :--------------------- | :----------------------------------------------------------- |
| 类型                   | 规定一个值是什么、能对它做哪些操作。编译器根据类型检查赋值和方法调用是否合法。 |
| 编译期                 | `javac` 把 `.java` 源代码翻译成 `.class` 字节码的阶段，语法错误和类型错误在这时报出。 |
| 运行期                 | JVM 执行字节码的阶段。对象在这时创建，方法在这时真正执行。   |
| 堆与栈                 | 堆是存放对象的内存区域；栈保存每次方法调用的局部变量（基本类型的值，或对象的引用）。 |
| 类 class               | 用 `class` 声明的一种类型，定义了这类对象拥有哪些数据（字段）和行为（方法）。 |
| 对象（实例）           | 运行期按某个类创建出来的实体（通常用 `new`），存放在堆中，有自己的一份实例字段值。 |
| 引用变量               | 类型为引用类型（类、接口、数组等）的变量，它的值是某个对象的引用，或者 `null`（不指向任何对象）。 |
| 垃圾回收 GC            | JVM 自动回收“不可达”对象所占内存的机制。不可达指程序中已经没有任何途径能访问到它。 |
| 字段                   | 声明在类里、方法外的变量。实例字段每个对象各有一份。         |
| 方法                   | 声明在类或接口中、可以被调用的一段代码，由返回类型、方法名、参数列表和方法体组成。 |
| 方法签名               | 方法名 + 参数类型列表。返回类型不属于签名。                  |
| 构造器                 | 与类同名、没有返回类型的特殊成员，`new` 时调用，用来初始化对象。一个构造器都不写时，编译器会补一个无参构造器。 |
| this                   | 在实例方法或构造器中，指向“当前这个对象”的引用。             |
| static                 | 表示成员属于类本身，而不属于某个对象。static 方法里没有 `this`。 |
| 封装                   | 把数据和操作数据的方法放在同一个类里，并限制外部直接访问内部状态，只能通过公开的方法交互。 |
| 访问修饰符             | 控制类和成员在哪里可见的关键字：`public`（任何地方）、`protected`（同包及子类）、不写（仅同包）、`private`（仅本类内部）。 |
| 重载 overload          | 同一个类中（包括继承来的方法），多个方法名字相同、参数列表不同（个数、类型或顺序）。调用哪一个，在编译期根据实参的声明类型决定。只有返回类型不同不算重载，会编译报错。 |
| 接口 interface         | 用 `interface` 声明的一种引用类型，主要声明一组抽象方法，描述实现者必须具备的能力。它还可以包含常量以及 default / static / private 方法；没有实例字段和构造器，不能直接 `new`。 |
| 实现类                 | 用 `implements` 声明实现某个接口的类。如果它不是抽象类，就必须实现接口中所有的抽象方法。 |
| 抽象方法               | 只有声明、没有方法体的方法，由子类或实现类提供实现。         |
| 声明类型 / 实际类型    | 声明类型是变量声明时写的类型，编译器据此检查能调用什么。实际类型是变量当前所指对象的类，运行期据此决定执行哪份实现。 |
| 重写 override          | 子类或实现类为继承来的实例方法提供自己的实现：方法名和参数列表相同，返回类型相同或是其子类型，访问权限不能更严。`private`、`static`、`final` 方法不能被重写。 |
| 多态                   | （运行时多态）同一声明类型的引用指向不同类的对象时，调用同一个实例方法，会执行各对象实际类型的实现。前提：继承或接口实现 + 方法重写 + 父类型引用指向子类型对象。字段和 static 方法没有多态。 |
| 向上转型               | 把子类型的引用当作父类型（或接口类型）使用。自动完成，总是安全的。 |
| 向下转型               | 把父类型的引用转回子类型，必须写 `(子类型)`。对象的实际类型不匹配时，运行期抛 `ClassCastException`。 |
| 继承 extends           | 在已有类（父类）的基础上定义新类（子类）。子类继承父类中可访问的字段和方法，可以新增成员或重写方法，子类对象可以当作父类类型使用。构造器不会被继承；父类的 `private` 成员子类代码不能直接访问。一个类只能有一个直接父类，不写 `extends` 时默认继承 `Object`。 |
| super                  | 子类中用来访问父类部分的关键字：`super(...)` 调用父类构造器，`super.方法()` 调用父类版本的方法。 |
| 抽象类 abstract        | 用 `abstract` 声明、不能直接实例化的类。可以有字段、构造器、已实现的方法和抽象方法；非抽象子类必须实现所有抽象方法。 |
| final                  | “不可再改”：修饰类则不能被继承，修饰方法则不能被重写，修饰变量则只能赋值一次。 |
| 模板方法               | 一种设计模式：父类在一个方法里固定步骤顺序，把其中某些步骤交给子类实现。 |
| 组合                   | 一个类把另一个类型的对象作为自己的字段，通过调用它来完成功能（has-a 关系）。把调用转交给这个字段的做法叫委托。 |
| 泛型                   | 定义类、接口或方法时，用类型参数代替具体类型，使用时再指定。编译器据此做类型检查。 |
| 类型参数 / 类型实参    | `class Box<T>` 中的 `T` 是类型参数（占位符）；`Box<String>` 中填入的 `String` 是类型实参，只能是引用类型。 |
| 基本类型               | Java 内置的 8 种类型，变量直接保存值本身，不是对象，不能为 `null`。 |
| 引用类型               | 类、接口、数组、enum、record 等类型，变量保存的是对象的引用。 |
| 包装类                 | 与每个基本类型一一对应的类（如 `int` ↔ `Integer`），把基本类型的值封装成对象。 |
| 装箱 / 拆箱            | 基本类型转成包装类叫装箱，反过来叫拆箱；编译器会在需要时自动插入转换。 |
| 通配符 ?               | 表示“某个未知的类型实参”。`? extends T` 限定为 T 或其子类型，`? super T` 限定为 T 或其父类型。 |
| 类型擦除               | 编译器做完检查后，把类型参数替换成它的上界（默认 `Object`），并在需要处插入强转；运行期的对象不记录类型实参。 |
| 数组                   | 长度固定、元素类型相同、按下标访问的对象。                   |
| 集合框架               | `java.util` 中用来存放和操作一组对象的接口、实现类和工具方法。 |
| Iterable               | 能提供迭代器（逐个取出元素的对象）的类型，实现它就能用增强 for 遍历。 |
| Collection             | 单列集合的根接口，表示一组元素。                             |
| List                   | 元素有先后顺序、允许重复、可按下标访问的集合。               |
| Set                    | 不包含重复元素的集合。是否重复一般按 `equals` 判断，`TreeSet` 按比较结果判断。 |
| Queue / Deque          | 按特定顺序进出元素的队列；Deque 两端都能进出，也可当栈用。   |
| Map                    | 保存“键 → 值”映射的结构，键不重复，每个键最多对应一个值。    |
| equals / hashCode 约定 | `equals` 相等的两个对象，`hashCode` 必须相等；反过来不要求。哈希类集合依赖这条约定。 |
| 枚举 enum              | 一种特殊的类，它的实例就是声明里列出的那几个常量，数量固定，外部不能创建新实例。 |
| 记录类 record          | Java 16 起的一种特殊类，用来承载数据：声明组件后，编译器生成 `private final` 字段、全参构造器、访问方法、`equals / hashCode / toString`。它不能继承其他类。注意是浅不可变：字段不能重新赋值，但字段指向的对象（如 List）内容仍可能被修改。 |
| 函数式接口             | 只有一个抽象方法的接口（default、static 方法不计，与 `Object` 公共方法同名同参的也不计）。 |
| Lambda 表达式          | 用 `参数 -> 方法体` 直接写出函数式接口那个抽象方法的实现，结果是一个实现了该接口的对象。它用到的外部局部变量必须是 final 或赋值后不再改变的。 |
| 匿名内部类             | 没有名字的类：在一个 `new` 表达式里同时声明类（实现某接口或继承某类）并创建它的对象。 |
| 方法引用 ::            | 当 Lambda 只是调用一个现成的方法或构造器时的简写，如 `User::getAge`。 |
| Stream                 | 对一个数据源（如集合）的元素做一连串处理的对象。它本身不存储数据，只能消费一次。 |
| 中间操作               | `filter / map / sorted` 等返回新 Stream 的操作，只登记步骤，不立即执行。 |
| 终结操作               | `toList / collect / count / forEach` 等触发整条流水线执行、得出结果或产生效果的操作。 |
| Optional               | 一个容器对象，要么包含一个非 `null` 的值，要么为空。         |
| 注解 annotation        | 用 `@` 附加在类、方法、字段、参数等代码元素上的元数据（描述代码的数据）。它本身不执行任何逻辑，要由编译器、注解处理器或运行期代码读取后才起作用。 |
| 注解处理器             | 在编译阶段读取注解的程序，可以据此检查代码或生成代码。       |
| 反射                   | 程序在运行期查看类的信息（字段、方法、注解），并动态创建对象、调用方法的机制。 |
| Bean                   | 由 Spring 容器创建、装配和管理的对象。                       |
| 控制反转 IoC           | 对象的创建和依赖关系由框架（容器）控制，而不是由业务代码自己控制。 |
| 依赖注入 DI            | 实现 IoC 的方式：对象需要的依赖由外部传入（构造器、setter 或字段），而不是自己 `new`。 |
| 元注解                 | 用来修饰注解的注解。`@Target` 规定能贴在哪里，`@Retention` 规定保留到源码、class 文件还是运行期。 |





















##  package、import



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





## 权限修饰符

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





























## 异常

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







## Maven

Maven是一款用于构建和管理Java项目的工具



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





### 安装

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





### 手动使用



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











##### 手动引入依赖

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





### jar包

jar (Java ARchive) 本质上是一个zip压缩包，里面装着编译后的 .class 文件（以及配置文件、图片资源等）。可以把后缀改成 .zip 解压查看。

可执行jar，Java的后端jar运行后，会启动一个服务端监听端口。

<img src="./assets/image-20261123153630951.png" alt="image-20261123153630951" style="zoom: 50%;" />

war（Web ARchive）也是 zip 包，装的是 Web 应用，需要放进外部 Tomcat 等服务器里运行。现在 Spring Boot 通常直接打 jar。



库jar：可以用Maven，执行 mvn package，会自动把项目打包成jar包，类似前端npm build。库jar可以被其他的Java项目直接引用并使用。







### Maven只做三件事

提供一份说明书：写明Java项目的坐标，所需依赖，需要哪些构件配置

下载所需的依赖

把代码变成可用的jar包



<img src="./assets/image-20261218102723251.png" alt="image-20261218102723251" style="zoom:67%;" />

图中的 ”怎么造“，指的是如何构件(build)项目，就是把源码做成可交付产物。也就是后面的 java → class → jar





### 构件工具意义

前端打包是把代码压缩合并成浏览器能运行的 html / css / js；Java 打包是把源码编译成 JVM 能运行的字节码（.class），再压缩成 jar。



两者的目的相同：开发时用工具，部署时只交付产物。

- **工具**：IDE、Vue 组件、`.java` 源码、编译器、打包器、测试框架。它们让开发者写得顺、改得快，用完就退场。
- **产物**：`dist/`（html/css/js）或 `app.jar`。这是机器能直接跑的最终成品。

![image-20261218110009534](./assets/image-20261218110009534.png)







### Maven功能地图（ ① ② ③）

![image-20261218110558906](./assets/image-20261218110558906.png)

> 在Maven里，所有的东西都是构件（artifact），lombok、Spring 是，你自己的项目打出来的 jar 也是。你的项目一边按坐标消费别人的 jar，一边产出自己的 jar。坐标、仓库、install、`<parent>` 本质上都是「按坐标去仓库找东西」。

“构件”是 artifact 的中文译法，指 Maven 管理的一个带“坐标”的、可被引用的产物，通常就是一个 jar 包。







### Maven项目结构

约定的目录结构：

<img src="./assets/image-20261218143513559.png" alt="image-20261218143513559" style="zoom:67%;" />

> 约定优于配置
> 目录是固定的，所以 pom.xml 里不用写「源码在哪」「产物放哪」。Maven 默认就知道。



Java项目层次：`project → module → package → class →（运行时）对象`。

Maven 只管其中 module 层：

<img src="./assets/image-20261218144122435.png" alt="image-20261218144122435" style="zoom:67%;" />

在 Maven 眼里，一个模块 = 一个 pom.xml = 一个坐标 = 一个 jar。





###  pom.xml 拆解

以一个典型的 Spring Boot 项目 pom 为例。

文件头

![image-20261218145951942](./assets/image-20261218145951942.png)

`<parent>`

![image-20261218150205121](./assets/image-20261218150205121.png)

项目坐标

![image-20261218150323063](./assets/image-20261218150323063.png)

`<packaging>`

![image-20261218150436222](./assets/image-20261218150436222.png)

`<properties>` 属性

![image-20261218150805184](./assets/image-20261218150805184.png)

`<dependencies>`依赖

![image-20261218151256701](./assets/image-20261218151256701.png)

`</build>`

![image-20261218151733992](./assets/image-20261218151733992.png)



pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
    </parent>
    <groupId>com.itheima</groupId>
    <artifactId>demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    <properties>
        <java.version>21</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```





### ① 依赖管理



#### 坐标

jar 在 Maven 世界里的唯一地址

![image-20261218154246901](./assets/image-20261218154246901.png)

| 部分       | 含义                                    |
| :--------- | :-------------------------------------- |
| groupId    | 组织，通常是域名倒写                    |
| artifactId | 项目 / 库的名字                         |
| version    | 版本；带 `-SNAPSHOT` 表示开发中的快照版 |





#### 仓库查找

Maven怎么拿到jar



拿本地仓库有的依赖，lombok

![image-20261218154526141](./assets/image-20261218154526141.png)



拿本地仓库没有的依赖，fastjson

![image-20261218154631052](./assets/image-20261218154631052.png)



依赖坐标写错

![image-20261218154844922](./assets/image-20261218154844922.png)





#### classpath

Java找类的清单。

javac（编译）和 JVM（运行）找类时，只在 classpath 这张清单上找。Maven 依赖管理的最终结果，就是生成这张清单。

![image-20261218160508666](./assets/image-20261218160508666.png)

IDEA 左侧项目树里的 **External Libraries** 显示的就是这张清单。

<img src="./assets/image-20261218160711156.png" alt="image-20261218160711156" style="zoom:50%;" />





#### 使用依赖

和前端一样：在代码里 import jar 中的类，然后直接用。 区别只在于 Java 靠 classpath 找到它，而不是靠 `node_modules` 目录。

```Java
import com.google.gson.Gson;                 // 这个类在 gson.jar 里

public class Demo {
    public static void main(String[] args) {
        String json = new Gson().toJson(java.util.List.of(1, 2, 3));
        System.out.println(json);            // [1,2,3]
    }
}
```



```
① pom.xml 声明依赖
        ↓
② Maven 下载 jar 到 ~/.m2/repository（已有就不再下载）
        ↓
③ Maven / IDEA 把这些 jar 的路径拼成 classpath
        ↓
④ 编译：javac -cp gson.jar Demo.java
   检查 Gson 类和 toJson 方法是否存在
        ↓
⑤ 运行：java -cp "gson.jar;." Demo
   JVM 用到 Gson 时，才从 jar 里读出 Gson.class 加载进内存
```

jar 不需要解压，也不会复制进源码目录，JVM 可以直接从 jar 里读取类。平时点运行按钮，IDEA 已经替你拼好了 `-cp`





#### 依赖传递与冲突



依赖传递：你声明了 A，A 的 pom 里声明了 B，Maven 就自动把 B 也拉进来。这就是 Spring Boot starter 写一行就能用的原因。

![image-20261218161125324](./assets/image-20261218161125324.png)

规则一：路径最短优先。同一个库出现多个版本时，层级浅的版本胜出。

![image-20261218161451535](./assets/image-20261218161451535.png)

规则二：层级相同时，在 pom 里先声明的胜出。

![image-20261218161520714](./assets/image-20261218161520714.png)

实战解法：直接依赖永远在第1层，路径最短。所以想指定哪个版本，就在自己的 pom 里直接声明它。

![image-20261218161713965](./assets/image-20261218161713965.png)



> 实战只需要两招：① 用 `mvn dependency:tree`（或 IDEA Maven 面板里展开 Dependencies）查看实际生效的是哪个版本；② 想要哪个版本，就在自己的 pom 里直接写上它（直接依赖路径最短，一定会被选中）。

<img src="./assets/image-20261218161759364.png" alt="image-20261218161759364" style="zoom: 67%;" />



#### scope范围 



compile（默认）：处处可用，并且会打进最终 jar。绝大多数依赖都是它，例如 spring-boot-starter-web、hutool。

![image-20261218202031374](./assets/image-20261218202031374.png)



provided：编译时要用，但运行时由别处提供或已经不需要，所以**不打进 jar**。例如 lombok（编译时已经把 getter/setter 生成好了）、servlet-api（外部 Tomcat 会提供）。

![image-20261218202108170](./assets/image-20261218202108170.png)



runtime：写代码时用不到（代码只面向 JDBC 接口编程），**运行时才需要**具体实现。典型例子：mysql-connector-j 数据库驱动。

![image-20261218202319819](./assets/image-20261218202319819.png)



test：只在 `src/test` 里能用，业务代码里 import 会报红，也不会打进 jar。例如 junit、spring-boot-starter-test。

![image-20261218202338254](./assets/image-20261218202338254.png)





#### 排除依赖

使用场景：想换成另一个实现（例如把 tomcat 换成 undertow），或者某个间接依赖和别的依赖冲突。

<img src="./assets/image-20261218203059596.png" alt="image-20261218203059596" style="zoom:67%;" />





### ② 构建



**生命周期**是一串固定顺序的阶段（相当于工序），**插件**是每道工序上真正干活的人。



mvn clean，清理target

<img src="./assets/image-20261218214445062.png" alt="image-20261218214445062" style="zoom:67%;" />



mvn compile，编译，target目录下输出了字节码

<img src="./assets/image-20261218214654606.png" alt="image-20261218214654606" style="zoom:67%;" />



mvn test，测试，target文件夹下多了测试文件

<img src="./assets/image-20261218215254470.png" alt="image-20261218215254470" style="zoom:67%;" />



mvn package，打包，target目录下多了一个jar包

<img src="./assets/image-20261218215326940.png" alt="image-20261218215326940" style="zoom:67%;" />



mvn install，把jar包装进本地仓库

<img src="./assets/image-20261218215621217.png" alt="image-20261218215621217" style="zoom:67%;" />





###  ③ 多模块

把 ① ② 扩展到 N 个模块



#### 关系图

真实项目通常会拆成多个模块。多模块只涉及三种关系：聚合（一起构件）、继承（共享配置）、模块间依赖



全部

<img src="./assets/image-20261218224247557.png" alt="image-20261218224247557" style="zoom:67%;" />

<img src="./assets/image-20261218225131863.png" alt="image-20261218225131863" style="zoom:67%;" />



`<modules>`标签里写子模块所在的文件夹名

<img src="./assets/image-20261218221205917.png" alt="image-20261218221205917" style="zoom:67%;" />



`<parent>`标签里写父模块坐标

<img src="./assets/image-20261218221249399.png" alt="image-20261218221249399" style="zoom:67%;" />



模块间依赖，子模块在`<dependencies>`标签中写其它模块的标签

<img src="./assets/image-20261218224155499.png" alt="image-20261218224155499" style="zoom:67%;" />







#### 代码配置

`<dependencies>`  —— 直接上菜

父 pom 里写的依赖，所有子模块自动拥有，子模块不需要写。



`<dependencyManagement>`  —— 价目表

只规定版本号，不会引入任何 jar。子模块自己写了坐标才会引入，并且可以不写 version，版本由父 pom 决定。`<dependencyManagement>` 里的 `<dependencies>` 只是"声明"，不会真正引入依赖。

![image-20261218225342813](./assets/image-20261218225342813.png)

![image-20261218225424039](./assets/image-20261218225424039.png)





### Maven改了什么

Maven 只在**开发和构建阶段**出现，程序在服务器上运行时它已经不参与了，这和 vite 不会被部署到服务器上一样。

![image-20261218225826374](./assets/image-20261218225826374.png)



![image-20261218225916851](./assets/image-20261218225916851.png)





### 常见命令

| 命令                            | 作用                               | 属于哪条主线 |
| :------------------------------ | :--------------------------------- | :----------- |
| `mvn -v`                        | 检查 Maven 和 JDK 是否装好         | 准备工具     |
| `mvn clean`                     | 删除 target/                       | ② 构建       |
| `mvn compile`                   | 只编译                             | ② 构建       |
| `mvn test`                      | 编译 + 运行测试                    | ② 构建       |
| `mvn clean package`             | 清理后重新打包（最常用）           | ② 构建       |
| `mvn clean package -DskipTests` | 打包但跳过测试                     | ② 构建       |
| `mvn install`                   | 打包并装进本地仓库，供其他项目依赖 | ② → 闭环     |
| `mvn dependency:tree`           | 查看依赖树和实际生效的版本         | ① 依赖       |























## Spring Boot



一个会自己组装对象，自己接待请求的工程



<img src="./assets/image-20261219171258472.png" alt="image-20261219171258472" style="zoom:67%;" />

Spring Boot 应用 = 一个装满对象的容器 + 一扇一直开着的门（Tomcat）。



开发者只需要写零件、贴标签；

造对象、连线、开门、收发 JSON，都是框架的事。



Spring 和 Spring Boot 

<img src="./assets/image-20261219204005579.png" alt="image-20261219204005579" style="zoom:67%;" />







### 1 动机

目标很朴素：浏览器访问 `http://localhost:8080/users`，返回用户列表的 JSON。

<img src="./assets/image-20261219203718551.png" alt="image-20261219203718551" style="zoom:67%;" />

<img src="./assets/image-20261219203739494.png" alt="image-20261219203739494" style="zoom:67%;" />







### 2 Spring boot 骨架



#### 启动期 

组装（只发生一次，约 1~2 秒）



① 扫描带注解的类，替你 new 出 Bean（User 没注解，不进容器）

② 自动配置：classpath 上有 Web 相关 jar → 自动造 Tomcat 等 Bean

③ 注入：把 Bean 传进需要它的 Bean 的构造器（连线）

④ Tomcat 开门，监听 8080 → 启动完成

![image-20261219211628035](./assets/image-20261219211628035.png)





#### 运行期

接请求（每个请求一次）

Tomcat → DispatcherServlet → Controller → Service → Repository，原路返回，对象变 JSON。

![image-20261219212032799](./assets/image-20261219212032799.png)

> 启动期把所有“干活的对象”都准备好，运行期只是**拿现成的对象调方法**。这就是为什么你的业务代码里看不到 `new UserService()`：new 发生在启动期，由容器完成。





### 3 贯穿全篇的demo

[SpringBoot完整可视化例子](./可视化交互/SpringBoot请求数据流转.html)

数据先存在内存里的 `Map` 中（相当于一个假数据库），不用装 MySQL 就能跑。



`userService → @S1` 的意思是：`UserController@C1` 这个对象的 `userService` 字段里，存着指向 `UserService@S1` 这个对象的引用。



Jackson 自己并不知道要把请求体JSON new 成一个 User 对象 @U5，是 Spring MVC 告诉它的，因为Controller方法里有过参数类型声明：

```Java
public User register(@RequestBody User user)
//                   ①            ②
```



项目目录

<img src="./assets/image-20261219213050640.png" alt="image-20261219213050640" style="zoom: 67%;" />



pom.xml

```xml
三个关键：继承 spring-boot-starter-parent（统一管版本）、引入 spring-boot-starter-webmvc（Web 全家桶）、spring-boot-maven-plugin（打可执行 jar）。
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.1.2</version>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```



application.yml 配置

<img src="./assets/image-20261219214918287.png" alt="image-20261219214918287" style="zoom:67%;" />

```yml
配置文件，Spring Boot 启动时自动读取。这里只写了端口（8080 本来就是默认值，写出来是为了让你看到“旋钮”在哪）。
server:
  port: 8080
```





### 4 启动期

一切从启动类的 `main` 方法开始。启动类上只有一个注解，但它相当于同时打开了三个开关：

```java
package com.example.demo;   // ← 根包：扫描从这里开始

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```



| `@SpringBootApplication` = 三个注解合体 |                                                              |
| :-------------------------------------- | ------------------------------------------------------------ |
| `@SpringBootConfiguration`              | 我自己也是一个配置类                                         |
| `@EnableAutoConfiguration`              | 开启自动配置：根据 classpath 上的 jar 自动造 Bean（[9](<>)） |
| `@ComponentScan`                        | 开启组件扫描：从**我所在的包**开始往下找带注解的类（[5](<#5 · IoC 与 DI>)） |



启动后，容器一步步被填满

调用`SpringApplication.run`方法

![image-20261220120615421](./assets/image-20261220120615421.png)



创建容器

![image-20261220120717922](./assets/image-20261220120717922.png)



收集图纸

![image-20261220120943175](./assets/image-20261220120943175.png)



造对象 + 注入

> 容器先收集“图纸”（哪些类要造成 Bean），再按依赖关系造对象：**被依赖的先造**（Repository → Service → Controller），所以从来不用操心创建顺序。每个 Bean 默认只造**一个**（单例），整个程序共用这一个对象。

![image-20261220130307304](./assets/image-20261220130307304.png)



main方法执行完毕，就绪

![image-20261220130839896](./assets/image-20261220130839896.png)





### 5 · IoC 与 DI

IoC 控制反转：“创建哪个对象、什么时候创建、用哪个实现”的控制权，从你的代码**反转**给了容器。它是一种思想。

DI 依赖注入：容器把一个 Bean 需要的其他 Bean 递给它（本教程通过构造器参数）。它是实现 IoC 的具体手段。

Bean：被容器创建和管理的对象。



控制反转的好处就两点：

1、省事，不用自己组装对象，先造谁、传给谁、造几个。

2、把 new 对象的权力交给框架，框架能替开发者做很多事情。

<img src="./assets/image-20261230172057785.png" alt="image-20261230172057785" style="zoom:67%;" />

<img src="./assets/image-20261230172117403.png" alt="image-20261230172117403" style="zoom:67%;" />





#### 声明 Bean 与扫描

怎么让一个类变成 Bean：必须同时满足：

- 类上有 `@Component` 系列注解
- 位于启动类所在包或其子包中。

![image-20261220133645646](./assets/image-20261220133645646.png)

> Bean 的名字默认是类名首字母小写：`UserService` → `userService`，`InMemoryUserRepository` → `inMemoryUserRepository`。



贴了标签还不够，类还必须在扫描范围内。

扫描范围 = 启动类所在的包及其所有子包。



下面测试把启动类放到项目不同的地方：

正常情况：启动类放到根包，com.example.demo

<img src="./assets/image-20261220134339117.png" alt="image-20261220134339117" style="zoom:67%;" />

**启动成功 ✔**

Controller、Service、Repository 三个 Bean 全部找到。OldTask 不在范围内，正好不会被误扫进来。



把启动类放到 Controller 包中

<img src="./assets/image-20261220135903788.png" alt="image-20261220135903788" style="zoom:67%;" />

只扫到了 UserController。造它的时候需要 UserService，但 service 包不在扫描范围，容器里没有这个 Bean：

```
Parameter 0 of constructor in com.example.demo.controller.UserController
required a bean of type 'com.example.demo.service.UserService'
that could not be found.
```



把启动类放到根包上一级：com.example

<img src="./assets/image-20261220140032551.png" alt="image-20261220140032551" style="zoom:67%;" />

**能启动，但不推荐**

范围太大，把别的模块的 `OldTask` 也扫进来变成了 Bean。项目一大，就容易混进不相干的类，甚至引发冲突。





#### 注入：按类型找

造 `UserService` 时，容器怎么知道构造器参数 `UserRepository` 该给谁？

**按类型找**：在所有 Bean 里找“是 `UserRepository` 类型的”，也就是实现了这个接口的类。

所以 Service 只需要说“我要一个能存取用户的东西”，不关心具体是哪个类。找的结果有三种可能：

![image-20261220140733806](./assets/image-20261220140733806.png)

实际项目里最常见的情况是“找到 1 个”：同一时间只让一个实现成为 Bean。

![image-20261220140952431](./assets/image-20261220140952431.png)

同时找到两个会报错

![image-20261220141052197](./assets/image-20261220141052197.png)

`@Primary`（谁是默认首选）

![image-20261220141103701](./assets/image-20261220141103701.png)

 `@Qualifier("名字")`（在使用处点名要哪个）用在确实需要多个实现同时存在的时候。

![image-20261220142657721](./assets/image-20261220142657721.png)





#### `@Autowired` 字段注入

看了认得即可

![image-20261220142855986](./assets/image-20261220142855986.png)







### 6 · 三层架构

一种需求变化，只改一个地方。

一个后端接口天然涉及三类完全不同的事：HTTP 收发、业务规则、数据存取。

它们变化的原因各不相同，所以拆成三层。



#### 每层的作用

![image-20261220221343664](./assets/image-20261220221343664.png)

![image-20261220221425051](./assets/image-20261220221425051.png)

![image-20261220221433319](./assets/image-20261220221433319.png)

![image-20261220221500110](./assets/image-20261220221500110.png)





#### 需求变了改哪层

![image-20261220221731713](./assets/image-20261220221731713.png)

![image-20261220221741880](./assets/image-20261220221741880.png)

![image-20261220221832843](./assets/image-20261220221832843.png)

![image-20261220221844268](./assets/image-20261220221844268.png)

![image-20261220221906330](./assets/image-20261220221906330.png)



如果三件事全写在一个 Controller 里

![image-20261220222002346](./assets/image-20261220222002346.png)





#### 依赖方向

![image-20261220223637788](./assets/image-20261220223637788.png)

这里的不能重名规则是存入数据库时，名称不能重复，这个判断一般在 Service层进行处理，如果跳过就容易触发这个错误。







### 7 · 运行期

一个请求的旅程：进去、穿过三层、变成 JSON 回来

启动完成后，程序就在等请求。

图里两个紫色节点是框架的：**Tomcat** 负责收发 HTTP；**DispatcherServlet** 是 Spring MVC 的“前台”，启动时把所有 `@GetMapping` / `@PostMapping` 收集成一张**路由表**（请求方法 + 路径 → 哪个 Bean 的哪个方法），请求来了查表转交。选一个请求发出去：



#### GET / users

![image-20261220224441735](./assets/image-20261220224441735.png)

从数据库中取到数据

![image-20261220224509342](./assets/image-20261220224509342.png)

数据以JSON形式返回

![image-20261220224546942](./assets/image-20261220224546942.png)





#### GET / users / 1

从数据库中渠道数据

![image-20261220224623494](./assets/image-20261220224623494.png)

数据以JSON形式返回

![image-20261220224746256](./assets/image-20261220224746256.png)





#### POST / users 王五

满足规则1，名字不能为空，并在数据库中查询是否有“王五”这个名字

![image-20261220225509483](./assets/image-20261220225509483.png)

重新回到server层判断，数据库中没有”王五“这个名字，通过不重名规则校验

![image-20261220225655859](./assets/image-20261220225655859.png)

将”王五“的记录存入数据库中

![image-20261220225727614](./assets/image-20261220225727614.png)

最后以json形式原样返回存入的数据信息

![image-20261220225826325](./assets/image-20261220225826325.png)

> 整个过程中，没有任何代码 new 过 Controller、Service 或 Repository，用的全是启动期造好的那一个 Bean；唯一被 new 的是 `User` 这个数据对象。
>
> 推论：一个 Bean 会被所有请求**同时**使用，所以不要在 Service 的普通字段里存“当前请求”的数据（比如当前登录用户），否则多个请求会互相覆盖。





### 8 · Controller 怎么写

Controller 解剖：每个注解在干什么

Controller 是和 HTTP 打交道的唯一地方，注解也最多。



#### @RestController

![image-20261220234636750](./assets/image-20261220234636750.png)





#### @RequestMapping

![image-20261220234713706](./assets/image-20261220234713706.png)





#### 构造器注入

![image-20261220234807024](./assets/image-20261220234807024.png)





#### @GetMapping

![image-20261220234845097](./assets/image-20261220234845097.png)





#### @GetMapping("/{id}") 

![image-20261220234937537](./assets/image-20261220234937537.png)





#### @PostMapping + @RequestBody

![image-20261220235047511](./assets/image-20261220235047511.png)





#### 其它参数接收

| 请求长这样                                      | 值在哪               | 用什么接                           | 写法                                |
| :---------------------------------------------- | :------------------- | :--------------------------------- | :---------------------------------- |
| `GET /users/1`                                  | 路径里               | `@PathVariable`                    | `getById(@PathVariable Long id)`    |
| `GET /users/search?name=张三`                   | 问号后面（查询参数） | `@RequestParam` 参数名一致时可省略 | `search(@RequestParam String name)` |
| `POST /users` 请求体 `{"name":"王五","age":22}` | 请求体（JSON）       | `@RequestBody`                     | `register(@RequestBody User user)`  |





#### 增删改查用哪个注解

同一个路径，用 HTTP 方法区分动作

| 操作 | 注解             | 例子                         |
| :--- | :--------------- | :--------------------------- |
| 查   | `@GetMapping`    | `GET /users`、`GET /users/1` |
| 增   | `@PostMapping`   | `POST /users`                |
| 改   | `@PutMapping`    | `PUT /users/1`               |
| 删   | `@DeleteMapping` | `DELETE /users/1`            |

这种“路径表示资源、HTTP 方法表示动作”的约定叫 RESTful 风格。

浏览器地址栏只能发 GET，测试 POST 要用 curl 或接口工具。

旧笔记里的 `@RequestMapping` 不限定方法，所有方法都接，现在一般只放在类上当路径前缀。





### 9 · starter · 自动配置

为什么加一行依赖，就“自动有了”Tomcat 和 JSON？

这是 Spring Boot 区别于 Spring 的核心。三个概念环环相扣：

<img src="./assets/image-20261221001834648.png" alt="image-20261221001834648" style="zoom:67%;" />

starter = 依赖套餐

pom 里写一个 starter，Maven 通过**依赖传递**带来一整组 jar（就是 Maven 里的依赖树）。`starter-webmvc` → Spring MVC + Tomcat + Jackson。



自动配置

启动时检查 classpath：“有 Tomcat 的类，而且你没自己配 → 我造一个默认的 Tomcat Bean”。条件不满足就不配。



application.yml = 调旋钮

自动配置用的都是默认值（端口 8080……）。想改，就在 yml 里写对应的键，不用写一行 Java 代码。







#### Web 开发（不连数据库）

命名规律：官方 starter 叫 `spring-boot-starter-xxx`，版本由 parent 管理，不用写；Spring Boot 3.x 的老项目里，Web starter 叫 `spring-boot-starter-web`，作用相同。

![image-20261221001914568](./assets/image-20261221001914568.png)

对应pom.xml里的这行配置

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    。。。

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        。。。
    </dependencies>

    。。。
</project>
```





#### 加 MyBatis 操作 MySQL

命名：第三方 starter 叫 `xxx-spring-boot-starter`，需要自己写 `<version>`。

![image-20261221002145257](./assets/image-20261221002145257.png)

换数据库只改一层。以 MyBatis 为例，改动清单是这样的：

![image-20261221002612299](./assets/image-20261221002612299.png)

MyBatis 的 `@Mapper` 接口不需要你写实现类，框架在启动时自动生成实现对象放进容器。

MyBatis 项目里这一层习惯叫 **Mapper**（`UserMapper`），它就是 Repository 层，只是名字不同。





#### 加 Redis 缓存

![image-20261221002233469](./assets/image-20261221002233469.png)





### 10 · 手动创建Springboot

一种是用 Spring Initializr：打开 `https://start.spring.io`（IDEA 里 New Project → Spring Boot 就是这个网站的界面）。选：Project `Maven` · Language `Java` · Spring Boot 选最新的正式版（不带 SNAPSHOT / M / RC 的）· Group `com.example` · Artifact `demo` · Packaging `Jar` · Java `21` · Dependencies 搜索 `Spring Web` 添加。点 Generate 下载 zip，解压后用 IDEA 打开。

另一种是如下的手动配置





#### 配置maven

之前操作，通过：打开 File → Settings → Build, Execution, Deployment → Build Tools → Maven，进行设置只在单个项目中有效。

全局设置可以对所有创建的项目生效。

通过File → New Projects Setup → Settings for New Projects...，这是 IDEA 里专门给新项目设置默认值的入口。

在打开的窗口里依次选择 Build, Execution, Deployment → Build Tools → Maven。

<img src="./assets/image-20261205141224074.png" alt="image-20261205141224074" style="zoom:67%;" />



创建新maven项目

<img src="./assets/image-20261205150341456.png" alt="image-20261205150341456" style="zoom:67%;" />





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









































