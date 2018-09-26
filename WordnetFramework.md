## 基于Wordnet和wordpath的通用架构

[WordnetTokenizer](https://github.com/mayabot/mynlp/blob/master/mynlp-segment/src/main/java/com/mayabot/nlp/segment/tokenizer/WordnetTokenizer.java)
是一个基于wordnet结构的`MynlpTokenizer`接口实现。它和任何具体的分词算法都无关，只是提供了基础结构和流程控制。
Mynlp中的各种算法的分词器都是在构建内容不一样的WordnetTokenizer类。

![Wordnet Framework](images/wordnet-framework.jpg)

我们把分词的流程统一起来，里面既有算法也有业务规则，他们面向统一的接口。

mynlp-segment接口和类 | 描述
--- | ---
MynlpTokenizer | 面向char[]的分词器
MynlpTokenizerBuilder | MynlpTokenizer构建器
CharNormalize | 字符规则化
WordnetInitializer | 词图初始化器
WordpathProcessor | wordpath处理器
BestPathAlgorithm | 最优路径算法
WordTermCollector | 结果收集器

`WordnetTokenizer`中核心的分词流程的代码
```java
        // 调用CharNormalize
        for (CharNormalize normalize : charNormalizes) {
            normalize.normal(text);
        }

        //构建一个空的Wordnet对象
        final Wordnet wordnet = new Wordnet(text);
        wordnet.setBestPathAlgorithm(bestPathAlgorithm);

        //调用WordnetInitializer
        for (WordnetInitializer initializer : initer) {
            initializer.fill(wordnet);
        }

        //选择一个路径出来
        Wordpath wordPath = bestPathAlgorithm.select(wordnet);

        //调用路径处理器
        for (WordpathProcessor processor : pipeline) {
            if (processor.isEnabled()) {
                wordPath = processor.process(wordPath);
            }
        }

        //产生最后的结果
        collector.collect(wordnet, wordPath, consumer);
```

下面介绍各接口的功能作用：

### WordnetInitializer

Wordnet创建之初，是一个完全空白的网络。WordnetInitializer职责就是利用各种算法、
数据结构、规则来填充这个网络。让各种分词的可能性都包容在里面。

为什么这里有一部分是基于规则的？有很多比如数字、产品代码、时间串或者用户自定义需求，
都可以通过实现这个接口来插入逻辑。这样做的好处是，系统允许你为每个分词器插入不同的逻辑。

### BestPathAlgorithm
最典型的路径选择算法是Viterbi算法，它用来在Wordnet中发现一条最优路径。另外还有
前向最大、Dijkstra等算法。当然你也可以自己实现一个定制版的路径选择算法。

### WordpathProcessor
这个是在存在的一条确定的路径上面进行合并、修补，比如自定义词典、人工纠错、命名实体识别
等计算过程。

### WordTermCollector
当上面的计算完成后，我们会得到一个Wordpath和一个wordnet。通过WordTermCollector
来提取出最后的分词序列。比如NLP分词、面向Index的分词等逻辑在这里实现。

Mynlp里提供了这些分词组件的系列默认实现，你可以自由组合和扩展，构建自己定制版本的分词器实现。
为了简化构建过程，我们提供了`WordnetTokenizerBuilder`来简化创建过程。

另外针对也提供了开箱即用CoreTokenizerBuilder、CrfTokenizerBuilder等构建器实现，
帮助你快速使用mynlp。

>之所以文档里面详细讲解架构和设计思路，希望大家能一起丰富Mynlp的功能，向Mynlp提交各种扩展算法实现，
将来我们会把这些扩展集中在mynlp-ext项目里面。


