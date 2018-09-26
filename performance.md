# 性能
这里将会给出一些测试数据，当然性能数据和执行环境有着相当大的关系。<br/>
除了执行耗时，我们还需要关注对GC影响，Mynlp很多结构设计是为了尽量减少在分词计算
过程中创建Object。这对生产环境有很多的意义。所以我们除了要考察执行时间之外，还有考虑GC。

> 在执行性能测试时，需要先让分词器对超过2M以上的文本进行预热分词，因为JVM的JIT自动优化对性能有着很大的影响，Mynlp中很多高频方法尽量去满足JIT的要求。

## 执行耗时

在关闭命名实体识别，其他特性全开的情况下：
```java
MynlpTokenizer tokenizer = new CoreTokenizerBuilder()
                .setPersonRecognition(false)
                .setOrganizationRecognition(false)
                .setPlaceRecognition(false)
                .build();
```
在2.6 GHz Intel Core i7的笔记本上，预热一遍后，对红楼梦文本2.6M文件进行测试，Mynlp分词最快耗时786ms，速度约为114K字/秒。


TODO

欢迎大家在ISSUE中提交在你的环境中对不同分词器的性能对比数据，帮助我们改进Mynlp。
