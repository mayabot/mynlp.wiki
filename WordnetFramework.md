## 基于Wordnet和wordpath的通用架构

[WordnetTokenizer](https://github.com/mayabot/mynlp/blob/master/mynlp-segment/src/main/java/com/mayabot/nlp/segment/tokenizer/WordnetTokenizer.java)
是一个基于wordnet结构的`MynlpTokenizer`接口实现。它和任何具体的分词算法都无关，只是提供了基础结构和流程控制。
Mynlp中的各种算法的分词器都是在构建内容不一样的WordnetTokenizer类。

