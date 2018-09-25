# 中文分词

## 接口和核心类介绍

为了让大家对mynlp有个大概的认识，下面列举了主要的接口和类定义：

mynlp-segment接口和类 | 描述
--- | ---
CharNormalize | 字符规则化
MynlpAnalyzer | 面向Reader的分词器
MynlpTokenizer | 面向char[]的分词器
MynlpTokenizerBuilder | MynlpTokenizer构建器
WordnetInitializer | 词图初始化器
WordpathProcessor | wordpath处理器
BestPathAlgorithm | 最优路径算法
WordTermCollector | 结果收集器
WordnetTokenizer | 使用Wordnet架构的MynlpTokenizer通用实现

mynlp-core中核心类和接口 | 描述
--- | ---
Mynlp | 包含Guice的IOC容器和MynlpEnv对象，全局唯一。<br>通过`Mynlps`类可以获取。
MynlpEnv | 负责数据目录、系统Settings、资源加载逻辑
NlpResource | 表示一个资源（可以是词典或者模型文件）
NlpResourceFactory | 资源加载来源，包括classpath、data dir、或自定义数据库来源。


为了让大家能自由地定制和操作分词器，需要先从整体架构说起：

* [Wordnet和wordpath](Wordnet)
* 基于Wordnet和wordpath的通用架构
* [开箱即用的TokenizerBuilder](Home)
  * [Core分词](Home)
  * [CRF分词](Home)
* [基础组件](Home)
    * CharNormalize
    * WordnetInitializer
    * WordPathProcessor
    * OptimizeWordPathProcessor
        * 人名
        * 地名
        * 组织机构
    * WordTermCollector
    * [MynlpAnalyzer](MynlpAnalyzer)
        * [PunctuationFilter](MynlpAnalyzer#PunctuationFilter)
        * [StopwordFilter](MynlpAnalyzer#StopwordFilter)
    * 感知机
    * 菜谱
        * 如何。。。