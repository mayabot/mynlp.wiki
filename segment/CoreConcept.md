## 核心概念

> 写文档比写程序要复杂繁琐的多！！！

在涉及具体分词算法之前，mynlp先进行了接口抽象，主要目的是让分词逻辑组件化、插件化。

### 基础接口介绍
接口|描述
--- | ---
CharNormalize | 字符规则化
MynlpAnalyzer | 面向Reader的分词器
MynlpTokenizer | 面向String的分词器
MynlpTokenizerBuilder | MynlpTokenizer构建器
WordSplitAlgorithm | 分词算法
WordpathProcessor | wordpath处理器
BestPathAlgorithm | Wordnet最优路径算法
WordTermCollector | 结果收集器，从Wordnet和WordPath中提取分词结果

这些接口和下面介绍的wordnet、wordpath都和具体的特定的分词算法无关，都是为了规范和统一分词过程而设计的。

### Wordnet和Wordpath

中文分词之所以复杂，根本原因在于存在多种切分可能性，算法需要选择一个最佳的切分路径。比如"商品和服务"，"商品/和服/务"就是其中一个
错误的切分路径。

mynlp把分词过程总结为个部分，一、分词算法负责找出各种分词路径。二、选择一种分词路径。

Wordnet是一种表达多个分词可能路径的数据结构,这个数据结构也在hanlp、ansj中使用。在mynlp中我们实行了特殊的链表，
使得Wordnet非常高效，产生很少的临时对象。

词图(wordnet)是描述一个文本所有分词可能路径的分词结构。

![词图篱笆网络](images/wordnet-g.png)

不难理解，站在每个字的角度来看，会有一个或多个跳转路径。从Start节点到End节点中必定存在一个最优路径，这个路径就是
分词结果了。

但是上图如果利用Node和Edge的数据结构来表达的话，性能和方便程度都会有各种问题。

所以我们用如下这个结构：

![Wordnet](images/wordnet.png)
每个数字节点，表示一个边，也表示从当前这个字构成的词的长度。

对应的Java数据为：
![Wordnet Data](images/wordnet-ds.png)
每个字对应一个VertexRow,每个VertexRow指向一个Vertex链表，其中Vertex链表中的数字大小一定是不可重复且有序的。

在任何的分词算法中，第一步总是需要填充Wordnet，给出一个或多个分词路径的可能性。如果是基于核心词典的，那么
就根据词典匹配来填充，如是基于CRF、感知机也可以来填充出唯一一个路径。当然也可以有基于规则的，比如数字、产品编号、时间
等。

