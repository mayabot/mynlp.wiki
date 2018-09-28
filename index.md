# 索引分词
mynlp中没有专门的索引分词器，是在WordTermCollector中实现这个功能的。

```java
 MynlpTokenizer tokenizer = MynlpTokenizers.
                coreTokenizerBuilder()
                .sentenceIndexCollector() //启用索引分词的收集方式
                .build();
```
或者
```java
        MynlpTokenizer tokenizer = MynlpTokenizers.
                coreTokenizerBuilder()
                .setTermCollector(new SentenceIndexWordCollector())
                .build();
```

SentenceIndexWordCollector这个功能比较复杂，有很多参数可以设置，

- longWordLength
默认3，大于等longWordLength的词才有必要进行子词计算。
- minWordLength
默认2 。在计算出来的子词中，小于这长度的词会被丢弃。
- folded
是否折叠,默认false<br>
true 子词都放到WordTerm的subword属性里面。<br>
false 子词跟着主词后面出现。比如"北京大学的排名" =》 \[北京大学，北京，大学，的，排名]<br>
- excludeDict
有时业务需求需要排除子词。比如"副市长" 其中的子词"市长"，我们不希望出现。那么就可以设置排除词典。
- dictList
子词词典:<br>
默认会从Wordnet中寻找子词的其他切分可能性，但是如果使用CRF等分词器时，wordnet没有这些多余的信息，
如果需要索引分词的功能，那么这里可以提供一组词典。
