#开箱即用的分词器

## Core分词器
Core分词器是适合大部分的使用场景分词器，基于HMM-BiGram的分词器，性能和效果相对很好，词典资源文件和Hanlp一致。

### 创建一个默认的coreTokenizer
```java
 MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizer();
```
每次coreTokenizer调用都会创建一个新的对象，所以功能相同的MynlpTokenizer，只要保持一个实例即可。另外
MynlpTokenizer的实现类都是线程安全的。

具有如下特性：

特性 | 默认开启
--- | ---
用户自定义词典       | 是
合并Email地址       | 是
书名号识别          | 是
人名识别           | 是
地名识别           | 是
组织机构名识别 | 是
词性分析           | 是
分词纠错           | 是
字母小写化           | 是
全角转半角           | 是

### 创建定制的CoreTokenizer
你可能会对默认都开启了很多特性不满意。没关系，我们可以build一个新的个性化Tokenizer对象。
```java
MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizerBuilder()
                .setPlaceRecognition(false)
                .setOrganizationRecognition(false)
                .setPersonRecognition(false)
                .setPos(true) //词性标注
                .setCorrection(false)//分词纠错
                .setFull2halfCharNormalize(false)//全角转半角
                .config(CombineProcessor.class,x->x.setEnableBookName(false))
                .build();
```

