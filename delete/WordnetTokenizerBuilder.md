# 如何构建WordnetTokenizerBuilder
WordnetTokenizer实现了MynlpTokenizer接口，但是它只是提供了一个框架，让各个分词组件联合起来完成分词的工作。
<img src="https://cdn.mayabot.com/nlp/wiki-images/wordnet-framework.jpg" width="300"><br>
为了简化构造这么复杂的对象，我们使用了Builder模式，提供了WordnetTokenizerBuilder类。下面我们详细介绍：

### 创建Builder对象

`WordnetTokenizer.builder()`方法返回一个全新的WordnetTokenizerBuilder对象。
WordnetTokenizerBuilder所有的方法都可以进行链式调用。

## 基本操作
### CharNormalize
默认内置了小写字母、全角转半角两个CharNormalize。

Method | 功能
--- | ---
addCharNormalize(CharNormalize obj) | 加入一个指定的CharNormalize对象。
addCharNormalize(Class<? extends CharNormalize> clazz) | 调用Guice的getInstance(class)，从Guice容器中获得对象，然后加入之。

下面的方法都会提供两个版本一个是class、一个是object。如果你的Class有需要依赖注入，那么请使用class参数传入。

### WordnetInitializer
Method | 功能
--- | ---
addWordnetInitializer(WordnetInitializer obj) | 加入一个指定的WordnetInitializer对象。
addWordnetInitializer(Class<? extends WordnetInitializer> clazz) | 调用Guice的getInstance(class)，从Guice容器中获得对象，然后加入之。

### WordpathProcessor
Method | 功能
--- | ---
addProcessor(WordpathProcessor obj) | 加入一个指定的WordnetInitializer对象。
addProcessor(Class<? extends WordpathProcessor> clazz) | 调用Guice的getInstance(class)，从Guice容器中获得对象，然后加入之。

### OptimizeProcessor
Method | 功能
--- | ---
addOptimizeProcessor(List<? extends OptimizeProcessor> ops) | 加入一一组指定的OptimizeProcessor对象。
addOptimizeProcessorClass(List<Class<? extends OptimizeProcessor>> ops) | 调用Guice的getInstance(class)，从Guice容器中获得对象，然后加入之。

### BestPathAlgorithm
Method | 功能
--- | ---
setBestPathAlgorithm(BestPathAlgorithm bestPathAlgorithm) | 加入一个指定的BestPathAlgorithm对象。
setBestPathAlgorithm(Class<? extends BestPathAlgorithm> clazz) | 调用Guice的getInstance(class)，从Guice容器中获得对象，然后加入之。

### TermCollector
Method | 功能
--- | ---
setTermCollector(WordTermCollector termCollector) | 加入一个指定的WordTermCollector对象。
setTermCollector(Class<? extends WordTermCollector> clazz) | 调用Guice的getInstance(class)，从Guice容器中获得对象，然后加入之。

## 配置操作

### 启用或者禁用一个组件
默认情况下，你加入的每一个组件(实现了MynlpComponent)都是enable=true的。
调用`enableComponent`启用，`disabledComponent`关闭指定的组件。这两个方法传入的是Class，你的组件等于这个Class或者是其子类都会被选中。
这里你会有个疑问为什么要disable，你不要加入这个组件不就行了么？是因为我们存在一些默认的WordnetTokenizerBuilder模板实现，已经组织了一个
完善的组件列表，你可以选择性的关闭一些默认开启的组件。如CoreTokenizerBuilder是一个模板实现，他开启了人名识别等组件，你可以选择关闭之。

### 设置每个组件对象
很多情况下我们都是提供一个Class，让Guice自己去创建。我们在build前，会有一次机会对所有已经创建的对象，进行设置。

Method | 功能
--- | ---
config(Class<T> clazz, Consumer<T> listener) | 查询相关Class的实现类，调用回调Consumer<T> listener。

这里class参数并不是相等那么简单，如果你指定的是一个超类或者接口，它会查询所有的实现依次调用Consumer。支持对
WordpathProcessor，WordnetInitializer，WordTermCollector里面的组件进行访问。

举例：
加我们加入一个
```java
builder.addProcessor(CombineProcessor.class);
```
CombineProcessor是一个提供默认电子邮件、书名等合并规则的实现，它默认是开启的BookName实现的，
我们先做需要关闭这个特性：
```java
builder.config(CombineProcessor.class,processor -> {
            processor.setEnableBookName(false);
x});
```

## 组件排序
实现了MynlpComponent接口，都会有个order属性。对于相同类别的组件，会按照从小到大的顺序排序。

## BaseTokenizerBuilder

WordnetTokenizerBuilder依然复杂，使用时还需很多设置。BaseTokenizerBuilder提供了默认的一些设置，比如词性分析、分词纠错等。
并提供了抽象方法`setUp`供子类实现。

我们常用的模板话Builder都是继承自BaseTokenizerBuilder。在开箱即用的分词器章节会介绍。






