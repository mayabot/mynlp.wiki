## 感知机分词器

感知机分词是基于字符序列标注的，mynlp提供了一个基于语料库字数7000万训练得到的模型。压缩后模型大小65M。

```java
      MynlpTokenizer tokenizer = Tokenizers.cwsTokenizerBuilder()
                .setEnablePOS(false)
                .setEnableCorrection(true)
                .setEnableCustomDictionary(true)
                .build();
```

### CwsService
核心底层服务是由CwsService直接提供的。
```java
CwsService cwsService = Mynlps.instanceOf(CwsService.class);
List<String> strings = cwsService.splitWord("非受限的调度器是一种高级机制");
```


### 在线学习

感知机一个优点在于支持在线学习。
```java
        System.out.println(cwsService.splitWord("下雨天地面积水"));

        cwsService.getPerceptron().learn("下雨天 地面 积水");

        System.out.println(cwsService.splitWord("下雨天地面积水"));
```

### hanlp对比
感知机底层代码是重构自hanlp，独立提取了感知机逻辑，并优化了性能。

在分词模型训练部分，吸取hanlp感知机不能很好处理空格的问题，在训练语料上做了hack，能更好地处理文本中空格对分词结果的
影响。

>一般分词语料中使用空格作为词之间的分割符号，造成训练语料中根本不会遇见空格字符，所以在实际分词时就不认识空格。
>mynlp中的做法是，对分词语料进行预处理使用﹍代替空格，随机转换一定数量的逗号、句号为空格。

### 训练模型

语料格式如下：
```text
我们﹍已经﹍知道﹍,﹍在﹍地壳﹍里﹍,﹍硅﹍的﹍含量﹍在﹍所有﹍元素﹍中﹍居﹍第二﹍位﹍ ﹍仅次于﹍氧﹍。
我们﹍知道﹍,﹍在﹍18﹍世纪﹍以前﹍,﹍在﹍科学﹍的﹍视野﹍里﹍ ﹍宇宙﹍实际上﹍只是﹍太阳系﹍。
```

训练代码（kotlin）

```kotlin
 val trainer = CWSPerceptronTrainer()

val trainFile = File("data.work/cws/pku") //语料文件所在目录
val evaluateFile = File("data.work/cws/pku/199801.txt") //评估语料

val cws = trainer.train(
        trainFile,
        evaluateFile,
        150, 2)

println("compress")
cws.compress(0.2, 1e-3) //压缩

println("After compress ...")
CWSEvaluate.evaluate(evaluateFile.readLines(), cws)

cws.save(File("cws-model"))

```




