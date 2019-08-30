# Guice和Mynlp设置


## Guice容器
guice是google开源的轻量级依赖注入框架。elasticsearch项目也是基于guice实现模块化和依赖注入。
Guice可以解决模块化、单例、依赖注入、延迟加载、解耦、动态扩展等问题。

一个Mynlp对象对应一个Guice容器，Mynlps是个便捷静态工厂负责保持全局唯一默认的Mynlp对象实例。

获取容器内具体Bean:
```java
Mynlps.instanceOf(CoreDictionary.class);  //获取核心词典对象
```

#### 从Mynlp创建和访问对象示例

例如获取系统默认的核心词典单例对象
```java
CoreDictionary coreDictionary = Mynlps.instanceOf(CoreDictionary.class);
```


## Mynlp设置

munlp不推荐使用配置文件，配置文件给新手用户带来很大的困扰，在多个场景和不同的环境中也会带来各种各样的问题。


Mynlp对象的创建是整个系统运行的起始点，Mynlp对象创建是由MynlpBuilder完成的。当系统中第一次调用
Mynlps.get()时，系统自动创建全局唯一的Mynlp对象。

在mynlp其他任何方法被调用之前，可以调用`Mynlps.install`方法注册监听器，获取MynlpBuilder对象，进行设置。
_**(install可以多次调用，一定是系统调任何其他方法之前。)**_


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

**Setting**

`MynlpBuilder.set(key,value)` 这个方法用来向mynlp写入配置。

