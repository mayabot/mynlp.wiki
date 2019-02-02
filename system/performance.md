# 性能
这里将会给出一些测试数据，当然性能数据和执行环境有着相当大的关系。<br/>
除了执行耗时，我们还需要关注对GC影响，Mynlp很多结构设计是为了尽量减少在分词计算
过程中创建Object。这对生产环境有很多的意义。所以我们除了要考察执行时间之外，还有考虑GC。

> 在执行性能测试时，需要先让分词器对超过2M以上的文本进行预热分词，因为JVM的JIT自动优化对性能有着很大的影响，Mynlp中很多高频方法尽量去满足JIT的要求。

## CORE分词性能

```java
        MynlpTokenizer tokenizer = new CoreTokenizerBuilder()
                .setEnablePersonName(false)
                .setEnablePOS(false)
                .build();
```

> 在关闭人名识别、词性标注的情况下，上面的代码在150M的内存上即可运行。

在2.6 GHz Intel Core i7的Mac pro上，预热一遍后，对红楼梦文本2.6M文件进行测试。<br>

**Mynlp分词最快耗时327ms**，**速度约为274076字/秒**。

和其他分词器是对比是需要注意的是，上面的代码逻辑包含了对数字、英文、中文数字、量词、email、日期等固定模式的处理，
mynlp在固定模式规则上特有的处理方式给性能提供了绝对的保证。


### TODO

欢迎大家在ISSUE中提交在你的环境中对不同分词器的性能对比数据，帮助我们改进Mynlp。
