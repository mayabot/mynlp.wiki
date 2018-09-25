# 5分钟教程

## 分词
在Maven项目中添加依赖
```
    <dependency>
      <groupId>com.mayabot.mynlp</groupId>
      <artifactId>mynlp-segment</artifactId>
      <version>2.0.0-BETA10</version>
    </dependency>
```

### MynlpTokenizer
```java
MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizer();
tokenizer.tokenToStringList("早上好");
```
`MynlpTokenizer`是分词器接口，`MynlpTokenizers`提供系列便捷方法，调用`coreTokenizer`创建`MynlpTokenizer`实现对象。
`MynlpTokenizer`是多线程安全的，相同功能的`MynlpTokenizer`只需要一个实例即可。

MynlpTokenizer接口的方法:

方法 | 功能
--------------- | -----------
token(char[] text, Consumer<WordTerm> consumer) | 底层接口，向Consumer按顺序发送WordTerm对象
tokenToTermList(String text) | 返回List<WortTerm>
tokenToStringList(String text) | 返回List<String>
>WordTerm代表一个词对象，另外存储了词性、偏移量、子词等其他信息

### MynlpAnalyzer
MynlpTokenizer是一个面向短文本的处理器，在处理大文本是需要使用`MynlpAnalyzer`。
`MynlpAnalyzer`是面向Reader的分词接口，同时提供过过滤器功能（停用词和标点符号）

```java
MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizer();
MynlpAnalyzer analyzer = MynlpAnalyzers.standard(tokenizer);
Reader reader = new StringReader("假装这是一个大文本");
Iterable<WordTerm> result = analyzer.parse(reader);
```
MynlpAnalyzers.standard内置了停用词和标点过滤器，当然你也可以选择没有过滤或者自定义过滤的实现，在后续高级使用
场景中，会详细介绍。

MynlpAnalyzer接口两个核心方法:

方法 | 功能
--------------- | -----------
Iterable<WordTerm> parse(Reader reader) | 返回Iterable<WordTerm>
Stream<WordTerm> stream(Reader reader) | 返回JDK8的Stream<WordTerm>接口实现
>MynlpAnalyzer也是线程安全的，相同逻辑单例即可。MynlpAnalyzer返回的Iterable或Stream是延迟计算的。


如何构造MynlpTokenizer各种扩展实现，在后面的文档中会详细介绍。

## 文本分类

## 拼音

## 简繁转换

## 文本摘要