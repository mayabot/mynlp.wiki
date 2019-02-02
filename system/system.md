# 系统架构与系统设置

## 模块划分
源码采用Gradle进行构建，各子系统分成多个模块。

模块（artifactId） | 功能描述
------------ | -------------
mynlp-core | 基础功能 Guice、logger、资源、基础数据结构和算法
mynlp-segment | 中文分词
mynlp-pinyin | 文字转拼音
mynlp-transform | 繁简体互转
mynlp-classification | 文本分类
mynlp-summary | 文本摘要
mynlp-perceptron | 感知机
mynlp-cli | 命令行程序
mynlp-lucene | lucene分词器接口实现
mynlp-newword | 新词发现

## Guice容器
其他NLP开源工具中大部分采用static对象来处理单例对象,了解IOC(控制反转)容器的工程师知道这样存在
很多问题，这里不一一列举。mynlp选择guice--轻量级、高性能IOC容器作为整个系统的底层核心(elasticsearch也是
采用guice作为IOC容器)。有了Guice之后我们可以解决单例、服务依赖、延迟加载、解构、面向接口编程了。

那么Guice的使用还是非常简单的，mynlp中主要使用了它Just In Time的特性。过程非常简单，Guice的容器就像一个盒子，每当我调用
getInstance方法是，传入一个Class，那么返回一个注入好的对象给我。
如果Class被@Singleton注解，那么表明这个Class是单例，只在第一次请求时创建对象。无论是否单例，
只有你Class只存在一个构造函数或者@Inject注解的构造函数，Guice都会自动把这些依赖注入进来。
Guice的文档描述很详细，具体可以去[Guice的Wiki](https://github.com/google/guice/wiki/Bindings)去了解。
Mynlp启动之初，创建了一个空的Guice容器对象(Injector)，其他的复杂对象都是延迟加载的。

## 主要接口和类

### Mynlp
包含了Guice容器和MynlpEnv。

Mynlp对象全局唯一，你可以通过静态方法Mynlps.get()获得该对象。通过Mynlp可以获得系统中任意的组件对象。

Mynlp的`getInstance`方法可以获得系统容器内各种对象，同guice。

>Mynlps.instanceOf()是快捷调用方法。


#### 从Mynlp创建和访问对象示例

例如获取系统默认的核心词典单例对象
```java
CoreDictionary coreDictionary = Mynlps.instanceOf(CoreDictionary.class);
```

假设你有一个类
```java
class Foo{
    public YouClass(CoreDictionary coreDictionary){
        //...
    }
}
```
你可以通过Guice来创建你的Foo对象
```java
Foo coreDictionary = Mynlps.instanceOf(Foo.class);
```
构造函数的CoreDictionary会被自动传递进来。当然你每次调用getInstance都会创建一个新的
Foo对象，因为你没有声明它是单例。

### MynlpEnv
该类主要关注Mynlp运行的环境。它解决如何从环境中加载资源文件和一些系统配置(Settings)。

    mynlp-core中提供IOC、资源加载、系统配置、日志、通用数据结构。为其他模块提供底层支持，core中提供的
    数据结构，处理在NLP项目中可以使用，您也可以在项目中独立使用，只需要引入`mynlp-core`这一个jar即可，

## 系统设置
mynlp系统级别需要设置的地方不多

**DataDir**

DataDir是数据目录，mynlp存放资源文件的目录，默认位置是`~/.mynlp.data/`,也就是系统当前用户目录下的`.mynlp.data`。

修改dataDir位置的方法有

1. 在系统运行之初调用 Mynlps.setDataDir("/foo.dir");
2. 设置JVM系统属性`mynlp.data.dir`,如 -Dmynlp.data.dir=/foo.dir
3. mynlp.properties配置文件中设定`data.dir`属性。

**CacheDir**

CacheDir是缓存文件目录，默认在${DataDir}/caches。
修改默认位置的方法是，mynlp.properties配置文件中设定`cache.dir`属性。

>DataDir和CacheDir这两个文件夹的位置，一般默认设置即可，无需配置。


### API设置

Mynlp对象的创建是整个系统运行的起始点，Mynlp对象创建是由MynlpBuilder完成的。当系统中第一次调用
Mynlps.get()时，系统自动创建一个唯一的Mynlp对象。

Mynlps.install方法可以让你控制MynlpBuilder创建的过程，install方法的调用需要在系统运行之初(Mynlps.get之前)运行，
且只能调用一次。

```java
Mynlps.install(new Consumer<MynlpBuilder>() {
            @Override
            public void accept(MynlpBuilder builder) {
                builder.set("key","value"); //系统配置
                builder.setDataDir("xx"); //数据目录
                builder.setCacheDir("xx"); //缓存目录
                builder.addResourceFactory(rf);//自定义资源工厂
                builder.bind(clazz,obj);//Guice接口，向Guice注入一个对象依赖。
            }
        });
```

### mynlp.properties 配置文件位置
虽然我非常不喜欢配置文件，因为会给新手、复杂环境中遇到各种各样的麻烦，但是还是保留补充的配置方式。
配置文件的位置，从如下位置按顺序优先加载：
1. ${work dir}/mynlp.properties
2. classpath: mynlp.properties
3. ~/mynlp.properties
