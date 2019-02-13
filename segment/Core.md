## Core分词

Core只是一个名字而已，实际上词典+二元语言模型+viterbi的一套成熟的分词算法。


`CoreTokenizerBuilder`是一个通用的构建器，它还组合了人名、词性、自定义词典、纠错、NER等一些常用的功能。

```java
        MynlpTokenizer tokenizer = Tokenizers.coreTokenizerBuilder()
                .setEnablePOS(false) //词性
                .setEnablePersonName(true) //人名
                .setEnableCorrection(true) //分词纠错
                .setEnableCustomDictionary(true) //自定义词典
                .setEnableNER(true).build(); //命名实体识别
```

CoreTokenizerBuilder默认给你提供了这些选项，当然你还可以插入更多的WordpathProcessor业务逻辑。


### 词典规模
二元模型词数量达20万+
二元接续词配对数量485万+(Hanlp对应资源大概290万+)

词典是通过语料库训练出来的，和目前其他开源项目的词典库没有关联关系。