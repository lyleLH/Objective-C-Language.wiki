
>面对对象编程的核心细想是讲程序看成是各种类和其实例的相互作用关系

我们暂时不考虑它与其它类或者实例的作用关系，先孤立地来研究一个类。

类是数据和方法的聚合体，在前一篇我已经讲述了实例变量和属性的一些细节。

下面会讲一讲**方法**，也就是Objective-C的消息转发机制，这一块是Runtime的主要内容。

同时我们听闻过OC的动态性表现在，直到运行时才作出各种各样的决定，包括对类的实例变量的处理和方法的调用，而这些都是基于Runtime。

但是我们只知道这一结论，而不知其来龙去脉和细节。
## 主要的问题
官方文档上对runtime的生动解释：

>Objective-C programs interact with the runtime system at three distinct levels: through Objective-C source code; through methods defined in the NSObject class of the Foundation framework; and through direct calls to runtime functions.

上述文字所揭示的问题可以更直接一点：Objective-C程序的实例是怎么调用方法的？

### 如何调用方法？
#### Objective-C 源代码
使用OC的语法给`bird`对象发送`fly`消息

```
[bird fly];

```
#### NSObject 根类所实现的方法
基本上所有的实例，其所属类的根类都是`NSObject`，可以使用`performSelector`系列方法

```
[self.navigationController performSelector:@selector(popViewControllerAnimated:) withObject:@YES afterDelay:0.5];
```

#### Runtime API

采用runtime提供的消息发送的纯C函数`objc_msgSend `

```
objc_msgSend(bird, @selector(fly))
```

给出以上解释和示例之后相信你对上述的三个层次的表述已经有所了解，我们可以得出一个粗暴的假设：

	任何OC语法的实现都有对应的runtime API的实现来与之对应
	
所以，我们可以自己定义一下 OC Runtime:

**OC的所有代码在运行时最终转化为调用纯C实现的Runtime API**

再细说一下：

```
[bird fly];

```

编译时的含义：确定了向`bird`对象发送`fly`消息

运行时的含义: 确定了`bird`对象要正确**处理**`fly`消息

这里的 ** "处理" ** 二字有更加丰富的含义，我们要弄清楚的是，运行时runtime是**如何处理**消息发送的？

这个问题要把从源代码到可执行文件再到运行时的各个时期楚操作系统上进行了哪些处理弄清楚了之后再来解释。



## Objective-C代码的编译和执行

### 编译过程

#### 编译器和它的作用：
>编译器将原始程序（Source program）作为输入，翻译产生使用目标语言（Target language）的等价程序。

源代码一般为高阶语言（High-level language），如Pascal、C、C++、C# 、Java等，而目标语言则是汇编语言或目标机器的目标代码（Object code），有时也称作机器代码（Machine code）。

#### 现代编译器的主要工作流程如下：

 → 源代码（source code）
 
 → 预处理器（preprocessor）
 
 → 编译器（compiler）
 
 → 汇编程序（assembler）
 
 → 目标代码（object code）
 
 → 链接器（Linker）
 
 → 可执行文件（executables）
 
 → 打包给电脑运行



>前面已经提到过C++是一门静态语言，某个方法必定属于一个类，而且在编译时（compile time）就已经紧密绑定，如果你调用某个类没有的定义的方法，会报出编译错误。

>但是Objective-C不会，它动态性的表现在于，编译期间不会将对象和消息进行绑定，而是等到运行期间去确定调用对象的某一个方法。

运行时系统的定义暂时没有特别严格细致的定义，你可以将它理解为一套Objective-C 语言所运行于之上的操作系统


