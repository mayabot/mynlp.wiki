# Mynlp: 一个高性能、模块化、可扩展的中文NLP工具包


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

## 目录

xxx