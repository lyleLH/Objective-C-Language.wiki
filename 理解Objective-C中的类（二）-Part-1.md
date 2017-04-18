
## Part 1 Objective-C 中的类 
#### 类的定义和简单解释
>在面向对象程序设计，类（英语：class）是一种面向对象计算机编程语言的构造，是创建对象的蓝图，描述了所创建的对象共同的属性和方法。
>
>类的更严格的定义是由某种特定的元数据所组成的内聚的包，它描述了一些对象的行为规则，而这些对象就被称为该类的实例。

简单解释一下以上文字描述：

- 类作为一种聚合体，不仅仅聚合了数据，同时也聚合了一些方法在其内部
- 这些方法就是这个类的实例对象所拥有的行为规则

**注意**第二条，类聚合的一些方法，就是这个类的实例对象所拥有的规则，再简明一点：

- 类的内部聚合了**实例方法**

**对的，类的内部拥有的方法都是实例方法，都是`-`号开头所定义的方法**

你心中一定会有疑惑,因为平时用过类似以下使用类名调用的方法，例如:

```
...[NSObject alloc]...

```

以及

```
NSString * srr = [NSString stringWithFormat:@"%@",someStringObeject];

```

不要着急，后面会讲到。


### 一个基本的Objective-C类的表示：
>下面继续以前一篇文章中讲到的类为例子看一下OC中一个具体的类

`MTTStudent.h`

```
#import <Foundation/Foundation.h>

@interface MTTStudent : NSObject {
    @public
    NSString *_name;
    NSUInteger _age;
    CGFloat _height;
}


@end

```
（实例变量属于 **OC2.0以前**的写法，2.0之后大多数使用属性，2.0兼容以前的版本）

##### 解释一下以上代码：

- `MTTStudent`类继承自`NSObject `,大家都知道`NSObject `类是所有OC对象的根类

- `{}`内是该类的**实例变量**，也可以称为`成员变量`

- `@public`关键字是对以下将要定义的实例变量的是在该类外部的访问限制修饰，默认是`@protected`，还有一个`@private`，从字面上不难看出其含义


##### 接下来看看他的基本用法:

```
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // insert code here...
        MTTStudent * Kangkang = [[MTTStudent alloc] init];
        Kangkang->_age = 25;//实例变量age声明的时候是public，可在外部直接访问的
    }
    return 0;
}
```
- 使用`MTTStudent *`生命了一个对象`Kangkang`,并对其进行初始化

- 访问`Kangkang`对象的成员变量`age`，为其赋值为25


其中`Kangkang->_age = 25;`这一熟悉的语句，和结构体变量的访问如出一辙

但是，这里你需要细心一点，这是一个**缩写**，**缩写**，**缩写**实际的代码可以是:
```
（* &kangkang）->_age = 25;
```

所以`Kangkang`这个变量是指向一块某个地址的存放了某种结构数据的的一个指针变量，这种**引用类型**几乎覆盖类所有OC对象

**所以基本上在OC中你使用的每一个对象都是在操作指针**

### 类的实例方法

但是OC对象有一些比结构体多出来的特性，接下来将以上代码替换为下面的代码:

`MTTStudent.h`中

```
#import <Foundation/Foundation.h>

@interface MTTStudent : NSObject {
    @public
    NSString *_name;
    NSUInteger _age;
    CGFloat _height;
}

- (void)writeArticles;

@end

```
`MTTStudent.m`中

```
#import "MTTStudent.h"

@implementation MTTStudent

- (void)writeArticles {
    NSLog(@"feel good,feel high");
}

@end

```

以上代码，在`MTTStudent.h`中声明了一个方法`- (void)writeArticles;`，这是在 C 结构体中所没有的

**这个就很熟悉，使用一个该类的实例可以调用实例方法**

（但是如果要讲仅仅就这些，我就没有必要BB了，请看Part2）
