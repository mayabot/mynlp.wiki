# Mynlp: 面向Project的中文NLP工具包

  * [5分钟教程](QuickTutorial)
    * [分词](QuickTutorial#分词)
    * [文本分类](QuickTutorial#文本分类)
    * [拼音](QuickTutorial#拼音)
    * [简繁转换](QuickTutorial#简繁转换)
    * [文本摘要](QuickTutorial#文本摘要)
  * [中文分词](segment)
      * [Wordnet和wordpath](Wordnet)
      * [基于Wordnet的分词架构图](WordnetFramework)
      * [分词器Builder API](WordnetTokenizerBuilder)
      * [开箱即用分词器](TokenizerBuilderList)
        * [Core分词](TokenizerBuilderList#core)
        * [CRF分词](TokenizerBuilderList#crf)
      * [基础组件](Component)
      * [MynlpAnalyzer](MynlpAnalyzer)
      * [感知机(开发中)](perceptron)
      * [Recipes](Recipes)
  * [文本分类](classification)
    * [酒店评论情感分析实例](classification#酒店评论情感分析实例)
  * [词嵌入Fasttext](Fasttext)
  * [拼音转换](Pinyin)
  * [资源加载](Resouce)
  * [GUICE和系统设置](Guice)
  * [日志](Logger)
  * [mynlp-cli命令行工具(开发中)](CLI)
  * [性能对比](performance)
  * [如何贡献](HowToContribute)
  
## 项目结构

Mynlp源码使用Gradle进行构建和依赖管理，如果你需要自己编译Mynlp，在下载后执行，`./gradlew build` 即可进行Build。
Mynlp的Maven gourp ID是 `com.mayabot.mynlp` ,不同的功能被分拆在各个artifact里面。

模块 | 功能描述
------------ | -------------
mynlp-core | 基础功能 Guice、logger、资源、基础数据结构和算法
mynlp-segment | 中文分词
mynlp-classification | 文本分类
mynlp-pinyin | 文字转拼音
mynlp-transform | 繁简体互转
mynlp-summary | 文本摘要
mynlp-segment-resources | 分词词典资源
mynlp-perceptron | 感知机(开发中)
mynlp-cli | 命令行工具

>mynlp-segment-resources的maven有独立版本号，目前是1.1.1。因为词典资源更新并不频繁，且有18M大小，所以没有跟随主版本。<br>
mynlp-cli是一个命令行应用程序，没有发布到Maven中央仓库。


## Mynlp项目介绍
mayabot在早期项目中使用ansj和Hanlp来实现分词相关功能，在项目实际中有很多定制化的需求，不得不修改源代码才能
解决问题。从工程师角度来看修改源代码毕竟不是很好的解决方案，而且有些实际问题根本无法通过简单修改实现。在分词功能上，除了算法之外
还有很多业务需求需要满足，一直希望能有类似Elasticsearch或者Spring这样开放的、解耦的系统结构，柔性的API，面向接口的设计。

17年开始内部对hanlp和ansj进行重构，重新设计了系统结构，引入Guice的IOC容器对各模块进行解耦，提供面向接口的柔性的API体系，方便
在各种业务场景定制特有逻辑的分词器。为了优化性能和GC友好，设计了一系列数据结构。

2018年8月正式开始mynlp开源工作，如果你对mynlp感兴趣，想成mynlp的代码贡献者，我们十分欢迎你为mynlp开发不同的
插件或算法实现。我们尽量提供完善的文档，让工程师可以快速、简单地开发分词组件。

Mynlp是Mayabot公司的技术团队主导开源和运维，有稳定的团队进行技术支持，采用Apache 2.0开源协议，对任何商业用途免费。
>Mayabot也提供技术咨询服务！


### 为什么是面向PROJECT

ansj、hanlp、FudanNLP等开源项目非常伟大，为国内依赖中文分词的项目提供无量的帮助，正是得益于于这些开源项目，至少让不懂理论的工程师们在工程项目中才有工具可用，
非常感谢这些大牛和组织在开源事业上无私的贡献。但是这些项目更专注的是算法、模型、数据结构上，在工程上并没有做优化设计。

分词系统并不是一个确定性系统，总会出现bad case；在不同业务场景下有着粒度控制需求；各种环境和场景有着各种个性化的需求。
mynlp尝试站着工程师的角度，从开源项目中精选了优秀的数据结构和模型，重新设计了系统架构，提供一组新的接口和柔性API来满足各种场景下需求定制。

mynlp中非常注重设计解耦和代码可读性，让有分词算法开发能力的用户在mynlp基础架构上快速开发和评估分词算法。


如果你对mynlp有任何疑问或建议请加入微信群一起来进行讨论，以帮助Mynlp改进。<br>
<img src="https://cdn.mayabot.com/nlp/wiki-images/wechat2.jpg" width="250">
