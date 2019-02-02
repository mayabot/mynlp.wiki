# 资源加载
分词或者其他子系统都有加载词典和模型文件的需求。在实际项目中文件资源的读取也有很多方面的需求，
比如覆盖默认的词典文件，从数据库或自定义系统里面加载等，接下来我们全面介绍mynlp中的解决办法。

Mynlp默认提供了两种资源加载策略，第一个FileSystem，第二个classpath。这两种加载策略是通过
接口`NlpResourceFactory`实现的。

当程序发起MynlpEnn.loadResource(String resourceName)调用时，按照顺序从FileSystem、Classpath中
寻找资源文件，哪个先找到就立刻返回。

### FileSystem
Mynlp启动时会设定一个Data目录，data目录默认为当前工作目录下的data文件夹，后面会介绍如何修改这个默认设置。
假设data目录为`/opt/mynlp/data`,请求加载资源名(resourceName)
```java
mynlpEnv.loadResource("dictionary/core/CoreNatureDictionary.txt")
```
那么就会从/opt/mynlp/data/dictionary/core/CoreNatureDictionary.txt尝试加载资源，如果找到就返回，
找不大就返回null，由后续NlpResourceFactory继续处理。

#### 设置Data的目录

如果你不需要从文件目录加载资源，可以跳过本小结。

默认的data目录是当前工作目录下的data文件夹。<br>
设置data目录的位置有很多种：
1. 设置JVM系统属性`mynlp.data`<br>
JVM系统启动参数-Dmynlp.data=/opt/xxdata

2. 通过API设置
```java
Mynlps.install(mynlpBuilder -> {
            mynlpBuilder.setDataDir("/opt/xxdata");
        });
```
这个代码需要在系统启动之初执行。



### Classpath
Jar包mynlp-segment-resources里面就包含了默认的各种词典文件，放在Jar里面对普通用户是非常友好的，
无需关系具体的文件位置，只要在Mavne或者Gradle中引用依赖即可。

这里的从classpath中加载是限定在`maya_data`目录下面的，目的是防止和其他系统冲突。
```java
mynlpEnv.loadResource("dictionary/core/CoreNatureDictionary.txt")
```
假设上面的文件系统并没有发现对应的资源文件，那么就会重试从classpath:maya_data/dictionary/core/CoreNatureDictionary.txt
去寻找资源文件。

这样就可以实现"覆盖"的逻辑，当你对Jar中默认的文件有修改需求时，只需要复制出来修改，再放置到Data目录下即可。

### 文件压缩
上面的两个加载策略都支持zip压缩，因为有些模型文件实在太大了。

压缩的策略是，当你访问mynlpEnv.loadResource("dictionary/core/CoreNatureDictionary.txt")资源是，
会有些查看是否有对应的zip后缀的文件，如果有则自动加载并解压zip文件。

比如data或者classpath下面有 dictionary/core/CoreNatureDictionary.txt.zip文件，那么便会优先加载之。

### 自定义资源加载策略
在内部程序中加载文件资源时，并没有知道文件资源到底存在哪里，只是通过resourceName去访问。你可以通过实现
NlpResourceFactory来自定义文件资源加载策略，比如从数据库、HDFS等来源。

自定义的NlpResourceFactory安装方法如下：
```java
Mynlps.install(mynlpBuilder -> {
            mynlpBuilder.addResourceFactory(yourNlpResourceFactory);
        });
```