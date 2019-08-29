# Mynlp: 高性能、模块化、可扩展的中文NLP工具包


## 功能模块和资源

### 功能模块

最新maven仓库版本 [![Maven Central](https://img.shields.io/maven-metadata/v/http/central.maven.org/maven2/com/mayabot/mynlp/mynlp-core/maven-metadata.xml.svg)](http://mvnrepository.com/artifact/com.mayabot.mynlp)

**Group = com.mayabot.mynlp**

模块（artifactId） | 功能 
------ | ------------
mynlp-core | 基础功能 Guice、logger、资源、基础数据结构和算法
mynlp-perceptron | 通用序列标注感知机
mynlp-segment | 分词
mynlp-classification | 文本分类
mynlp-lucene | lucene 分析器接口实现
mynlp-pinyin | 文字转拼音
mynlp-summary | 文本摘要
mynlp-transform | 繁简体互转


### 词典和模型资源

**Group = com.mayabot.mynlp.resource**

Name(artifactId) | Version | desc | 默认导入
------ | ----- | ------ | ---
mynlp-resource-coredict | 1.0.0 | 核心词典 | 是
mynlp-resource-pos | 1.0.0 | 词性标注模型 | 是
mynlp-resource-ner | 1.0.0 | 命名实体识别、人名识别模型 | 是
mynlp-resource-cws | 1.0.0 | 感知机分词模型 | 否
mynlp-resource-custom | 1.0.0 | 常见自定义扩展词库 | 否

_其中coredict,pos,ner三个资源默认被mynlp-segment依赖，无需额外导入_

## 安装

Maven：
```xml
<dependency>
  <groupId>com.mayabot.mynlp</groupId>
  <artifactId>${artifactId}</artifactId>
  <version>${VERSION}</version>
</dependency>
```

## 快速教程

### 分词

```java
Lexer lexer = Lexers.core();
lexer.scan("mynlp是mayabot开源的中文NLP工具包。");
```

分词核心接口是`Lexer`，Lexers是工厂，可以创建多种Lexer对象。

```java
// 创建一个自定义的核心词典分词器
Lexers myCoreLexer = Lexers.coreBuilder()
                .withPos()
                .withPersonName()
                .withNer();
```
其中开启了词性，人名，Ner等功能。

其他CWS感知机分词器都可以通过Lexers中提供的方法来创建，你可以通过FluentLexerBuilder
提供的插件机制，定制词法分析器各个环节或增加新的算法。

Lexer接口的scan方法处理的短文本String对象，如果输入是Reader(大文本),那么需要
`LexerReader`接口。
```java
Lexer lexer = Lexers.core();
LexerReader lexerReader = lexer.reader()
Reader reader = new StringReader("假装这是一个大文本");
WordTermSequence result = lexerReader.scan(reader);
```

`WordTermSequence`对象表示一个未知长度的WordTerm序列，你可以使用Iterator访问，
也可以转换为Java Stream Api。
```java
Stream<WordTerm> stream = lexerReader.scan(bufferedReader)
                    .stream()
                    .filter(it -> it.word.length() > 1);
```


### 文本分类

文本分类使用了Facebook的FastText算法，java版本fasttext4j实现已经剥离到另一个项目[fastText4j](https://github.com/mayabot/fastText4j)。
这里提供一个开箱即用的分类API，你只需要给出无需预先分词语料即可训练分类模型。

语料的格式可以是：
>__label__pos 一般设施不错其他一般早餐也不错<br/>
__label__neg 服务极差价格高地点环境偏房间条件能有一星 

其中__label__是分类标签的前缀。

```java
FastText model = FasttextClassification.train(trainFile, 100, 0.05, 20);
model.saveModel("example.data/hotel.model");
```
第一行是训练模型，第二行是保存模型文件，就是这么简单。这里给出的三个参数是向量维度、学习率、epoch。
你可以通过TrainArgs传递更为复杂的参数给训练器，这些参数和Facebook原版的Fasttext算法一致。

有了训练模型，我们就可以进行预测了。
```java
FastText model = FastText.loadModel("example.data/hotel.model", false);
String result = FasttextClassification.predict(model, "两间房只给两条毛巾加一条毛巾要收费5元太过份吧");
```
第一行加载模型，第二行就可以进行预测了。

Fasttext除了进行文本分类外，另外很大的作用是进行词向量训练。


### 拼音

如果你么有自定需求，那么只需如下调用：
```java
PinyinResult result = Pinyins.convert("招商银行推出朝朝盈理财产品");
```

PinyinResult是转换结果，你可以通过这对象，返回完整拼写列表、缩写列表、是否归一模糊拼音等结果。
pinyin模块还支持配置扩展多音词词典文件、动态添加多音词等功能，详见[文字转拼音](Pinyin)。


## 简繁转换

```java
Simplified2Traditional s2t = TransformService.simplified2Traditional();
s2t.transform("软件和体育的艺术");
```

繁体转简体
```java
Traditional2Simplified t2s = TransformService.traditional2Simplified();
t2s.transform("軟件和體育的藝術");
```

## 文本摘要
文本摘要包含了两个简单TextRank的实现。

关键字摘要
```java
KeywordSummary keywordSummary = new KeywordSummary();
keywordSummary.keyword("text",10);
```

句子摘要
```java
SentenceSummary sentenceSummary = new SentenceSummary();
List<String> result = sentenceSummary.summarySentences(document, 10);
```

KeywordSummary和SentenceSummary内置了默认的分词实现，你可以配置自定义的Lexer对象。
