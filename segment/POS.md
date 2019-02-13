## 词性分析

mynlp中词性分词使用的是感知机标注的方式。

```java
 PerceptronPosService service = Mynlps.instanceOf(PerceptronPosService.class);

System.out.println(service.pos(Lists.newArrayList("中国 交响乐团 谭利华 在 布达拉宫 广场 演出".split(" "))));
        
```
输出

```text
[ns, n, nr, p, ns, n, v]
```

### 在分词器中集成

默认在Core和Cws的构建器中提供了对词性分析的集成，开启即可获得词性功能。

### 训练
词性模型也是mynlp在语料库上训练所得，模型大小18M。

数据源是PKU和cncorpus库。
准确率从PKU96%降低到93%是因为cncorpus里面人工标注的准确率有下降，也不是同一个时代的标注。
基本可以使用，

```
val model = POSPerceptronTrainer().train(File("data"), 100, 4)
```

```text
#ITER 100/100
P = 0.930
use 538902 ms

--------------------
P = 0.930
```

