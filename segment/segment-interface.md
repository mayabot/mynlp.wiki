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
