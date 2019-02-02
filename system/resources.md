## 资源加载

Mynlp的jar发行包中是不包含任何词典和模型资源文件的。这样设计的好处和目的在这里不多说。

分词或者其他子系统都有加载词典和模型文件的需求，在实际业务场景中文件资源的读取也有很多方面的需求，
比如覆盖默认的词典文件，从数据库或自定义系统里面加载等，所以mynlp把资源加载作为独立的逻辑抽取出来。
mynlp不限制资源存储的位置、形式。

设计目标：
1、统一的资源加载API
2、从多个位置加载资源
3、用户自定义NlpResourceFactory，以实现自定义策略，如从数据库中加载词典内容。

内部在需要加载资源地方调用`mynlpEnv.loadResource(String resourceName)`方法，即可返回资源对象。


Mynlp默认提供了默认实现的资源加载策略。


```java
mynlpEnv.loadResource("core-dict/CoreDict.txt")
```
这段代码执行时，会依次从下面几个来源尝试加载。

### 1.数据目录

从${dataDir}/core-dict/CoreDict.txt尝试加载资源。

### 2.数据目录下的JAR文件
mynlp在cdn中发行资源文件时，会把资源打包在jar文件发布，这些jar会在使用时自动下载，并保存在${dataDir}目录下，
比如有个叫`mynlp-resource-coredict-1.0.0.jar`存放在数据目录下，这个jar中存在一个路径为core-dict/CoreDict.txt的
文件。

会在${dataDir}/mynlp-resource-coredict-1.0.0.jar!/core-dict/CoreDict.txt这位置尝试加载文件。


### 3.Classpath
从${classpath}/core-dict/CoreDict.txt尝试加载资源。

如果第一次找到资源，那么立刻返回，不执行后续逻辑。

### 自定义资源加载策略
mynlp资源加载默认策略，是从各个地方加载文件类型的资源。如果你需要从数据库、url或其他环境中加载资源，你可以通过实现
NlpResourceFactory来自定义文件资源加载策略，比如从数据库、HDFS、redis等来源。

自定义的NlpResourceFactory安装方法如下：
```java
Mynlps.install(mynlpBuilder -> {
            mynlpBuilder.addResourceFactory(yourNlpResourceFactory);
        });
```

比如当你需要从mynlp数据库中加载自定义分词词典，只需要实现一个接口就可以完成对mynlp的扩充了。