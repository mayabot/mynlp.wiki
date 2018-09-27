# Guice和系统设置


类`Mynlp`是整个系统的基础和出发点，它包含了一个Guice容器和MynlpEnv对象，接下来我们先介绍
Guice。

## Guice
guice是google开源的IOC容器工具，如果你使用过Spring，那么一定知道注入反转的概念。当习惯了
IOC的思想后，没有了IOC容器的支持，写稍微复杂的系统都会感觉非常的别扭。但是spring相对归于庞大，
在分词系统中显然不合适，所以我们选择了非常轻量且高速的Guice项目。另外Elasticsearch中也是使用了
Guice来组织系统中的对象的。

那么引入Guice主要解决什么问题呢？

在ansj和Hanlp项目中，对象之间的关系、全局单例等基本是靠`static`来解决，一方面导致内部代码的耦合，
另外一方面让用户使用受到限制，比如没法根据需求替换用户自定义词典的实现等。

现在IOC必不可少的，它的好处和必要性相信大家都已知晓。那么Guice的使用还是非常简单的，我们这这个
项目中主要使用了它Just In Time的特性。过程非常简单，Guice的容器就像一个盒子，每当我调用
getInstance方法是，传入一个Class，那么返回一个注入好的对象给我。
如果Class被@Singleton注解，那么表明这个Class是单例，只在第一次请求时创建对象。无论是否单例，
只有你Class只存在一个构造函数或者@Inject注解的构造函数，Guice都会自动把这些依赖注入进来。

Guice的文档描述很详细，具体可以去[Guice的Wiki](https://github.com/google/guice/wiki/Bindings)去了解。

Mynlp启动之初，创建了一个空的Guice容器对象(Injector)，其他的复杂对象都是延迟加载的。

## MynlpEnv
MynlpEnv代表一个系统运行环境，主要解决资源加载和数据文件加载路径路径的问题。
我们在[资源加载](Resouce)这一节详细介绍资源加载的内容。


## Mynlp
`Mynlp`是系统的起点。你可以通过Mynlps.get()方法获得Mynlp对象。

### 如何设置Mynlp对象
Mynlp是个单例，在Mynlps中进行访问管理。

在你JVM启动之初，那没有使用任何Mynlp中的其他功能之前，Mynlps.install方法可以对
Mynlp进行设置。

```java
 Mynlps.install(builder -> {
            builder.setDataDir("/opt/mynlpdata");
});
```

MynlpBuilder的方法 | 说明
--- | ---
setDataDir(String dataDir) | 设置Data目录，默认当前工作目录的data目录
setCacheDir(String cacheDir) | 设置缓存目录，默认 java.io.temp
set(String key, String value) | 设置配置项

Mynlp我们不打算使用任何形式的`配置文件`，因为我觉得配置文件是个糟糕的设计，用户经常不知道配置文件应该放在哪里？
配置文件里面到底有哪些配置项。所以在Mynlp里面通过API的方式去解决，让用户自己去决定如果配置系统。

### 从Mynlp访问对象
Mynlps代理了Guice的getInstance方法 `Mynlps.getInstance(Class<T> class)`就可以返回任意的对象了。

例如获取系统默认的核心词典单例对象
```java
CoreDictionary coreDictionary = Mynlps.getInstance(CoreDictionary.class);
```

假设你有一个类
```java
class Foo{
    public YouClass(CoreDictionary coreDictionary){
        ...
    }
}
```
你可以通过Guice来创建你的Foo对象
```java
Foo coreDictionary = Mynlps.getInstance(Foo.class);
```
构造函数的CoreDictionary会被自动传递进来。当然你每次调用getInstance都会创建一个新的
Foo对象，因为你没有声明它是单例。
