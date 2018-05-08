## Fasttext

 Fasttext是facebookresearch的一个text representation and classification算法实现。[原版C++实现(github项目)](https://github.com/facebookresearch/fastText/)

## mynlp-fasttext

 在mynlp中提供一个fasttext java版本的实现，代码通过kotlin实现。有如下特征:

 * 100% 纯java实现
 * 兼容原版模型文件

   fasttext官方提供各种预先训练的模型，可以直接读取
 * 兼容原版乘积量化压缩模型
 * java版本也提供训练API（性能与原版相当）
 * 支持私有的存储格式
 * 在私有存储格式里，支持mmap读取模型文件

   官方提供的中文wiki模型大小为2.8G，需要jvm至少4G才能运行，需要加载时间也很长。通过mmap方式，只需少量内存，在3秒左右即可加载完毕模型文件。

## 使用实例

### 1.分类模型训练
```java
File file = new File("data/fasttext/ag.train");

FastText fastText = FastText.train(file, ModelName.sup);

fastText.saveModel("data/fasttext/agnews.model");
```
ModelName支持sup、sg 、cow。 sup是监督模型，用于文本分类，sg和cow是两种词向量训练方法，具体内容参考word2vec只对sg和cow的介绍。

### 1.分类模型训练
```java
File file = new File("data/fasttext/ag.train");

FastText fastText = FastText.train(file, ModelName.sup);

fastText.saveModel("data/fasttext/agnews.model");
```
ModelName支持sup、sg 、cow。 sup是监督模型，用于文本分类，sg和cow是两种词向量训练方法，具体内容参考word2vec只对sg和cow的介绍。



### 2.加载原版模型，另存为java模型格式
```java
FastText fastText = FastText.loadCModel("data/fasttext/wiki.zh.bin");
fastText.saveModel("data/fasttext/wiki.model");
```
### 3.分类预测
```java
//predict传入一个分词后的结果
FastText fastText = FastText.loadCModel("data/fasttext/wiki.zh.bin");
List<FloatStringPair> predict = fastText.predict(Arrays.asList("fastText在预测标签时使用了非线性激活函数".split(" ")), 5);
```

### 3.Nearest Neighbor 近邻查询
```java
FastText fastText = FastText.loadCModel("data/fasttext/wiki.zh.bin");

List<FloatStringPair> predict = fastText.nearestNeighbor("中国",5);
```

### 4.Analogies 类比
给定三个词语A、B、C，返回与(A - B + C)语义距离最近的词语及其相似度列表。
```java
FastText fastText = FastText.loadCModel("data/fasttext/wiki.zh.bin");

List<FloatStringPair> predict = fastText.analogies("国王","皇后","男",5);
```

## 资源
### 官方预训练模型
Recent state-of-the-art [English word vectors](https://fasttext.cc/docs/en/english-vectors.html).<br/>
Word vectors for [157 languages trained on Wikipedia and Crawl](https://github.com/facebookresearch/fastText/blob/master/docs/crawl-vectors.md).<br/>
Models for [language identification](https://fasttext.cc/docs/en/language-identification.html#content) and [various supervised tasks](https://fasttext.cc/docs/en/supervised-models.html#content).

## References

Please cite [1](#enriching-word-vectors-with-subword-information) if using this code for learning word representations or [2](#bag-of-tricks-for-efficient-text-classification) if using for text classification.

### Enriching Word Vectors with Subword Information

[1] P. Bojanowski\*, E. Grave\*, A. Joulin, T. Mikolov, [*Enriching Word Vectors with Subword Information*](https://arxiv.org/abs/1607.04606)

```
@article{bojanowski2017enriching,
  title={Enriching Word Vectors with Subword Information},
  author={Bojanowski, Piotr and Grave, Edouard and Joulin, Armand and Mikolov, Tomas},
  journal={Transactions of the Association for Computational Linguistics},
  volume={5},
  year={2017},
  issn={2307-387X},
  pages={135--146}
}
```

### Bag of Tricks for Efficient Text Classification

[2] A. Joulin, E. Grave, P. Bojanowski, T. Mikolov, [*Bag of Tricks for Efficient Text Classification*](https://arxiv.org/abs/1607.01759)

```
@InProceedings{joulin2017bag,
  title={Bag of Tricks for Efficient Text Classification},
  author={Joulin, Armand and Grave, Edouard and Bojanowski, Piotr and Mikolov, Tomas},
  booktitle={Proceedings of the 15th Conference of the European Chapter of the Association for Computational Linguistics: Volume 2, Short Papers},
  month={April},
  year={2017},
  publisher={Association for Computational Linguistics},
  pages={427--431},
}
```

### FastText.zip: Compressing text classification models

[3] A. Joulin, E. Grave, P. Bojanowski, M. Douze, H. Jégou, T. Mikolov, [*FastText.zip: Compressing text classification models*](https://arxiv.org/abs/1612.03651)

```
@article{joulin2016fasttext,
  title={FastText.zip: Compressing text classification models},
  author={Joulin, Armand and Grave, Edouard and Bojanowski, Piotr and Douze, Matthijs and J{\'e}gou, H{\'e}rve and Mikolov, Tomas},
  journal={arXiv preprint arXiv:1612.03651},
  year={2016}
}
```

(\* These authors contributed equally.)

## License

fastText is BSD-licensed. [Facebook持有专利](https://github.com/facebookresearch/fastText/blob/master/PATENTS)
