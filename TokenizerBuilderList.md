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

### 用户自定义词典
如果你开启了CustomDictionaryProcessor，默认它启用了dictionary/custom/CustomDictionary.txt和dictionary/custom/现代汉语补充词库.txt
两个扩展词库。

一般用户词典的优先级肯定是低的，自定义词典的逻辑是进行已经完成的路径上进行碎片词合并，但是不能破拆已经成词的词。举例来说：

"第几套房" 在第一遍分词完成后得到`第、几、套房`，此时我们自定义词典中存在"第几套",也不能影响分词结果，因为你需要合并"第几套"，必须破拆
"套房"这个词汇，这种情况是自定义词典不能做到的，这个需要在【分词纠错】中去实现。

用户自定义词典，只能去做合并，比如"利用碎片化的时间"，分成"利用、碎片、化、的、时间"，此时定义词典加入`碎片化`，可以影响分词结果。

自定义词典一般有几种自定义需求：
#### 你有一份自己定制的词典文件
```java
    File dictFile = new File("/xxx/foo.dict");
        
        MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizerBuilder()
                .addComponent(new FileCustomDictionary(dictFile))
                .build();
```
你只是增加了一个处理器，默认用户词典并没有关闭，如果你需要关闭默认的，则需要
```java
 MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizerBuilder()
                .addProcessor(new CustomDictionaryProcessor(new FileCustomDictionary(dictFile, Charsets.UTF_8)))
                .config(CustomDictionaryProcessor.class,x->{
                    if(DefaultCustomDictionary.class.equals(x.getDictionary().getClass())){
                        x.disable();
                    }
                })
                .build();
```

>CustomDictionaryProcessor对象在用一个Tokenizer中可以是多个。

#### 你需要程序动态的自定义词典
```java
        MemCustomDictionary dictionary = new MemCustomDictionary();

        MynlpTokenizer tokenizer = MynlpTokenizers.coreTokenizerBuilder()
                .addProcessor(new CustomDictionaryProcessor(dictionary))
                .build();

        //在其他时刻新增或删除内容
        dictionary.addWord("世界大战", Nature.n);
        dictionary.rebuild();//每次修改内容后都需要调用rebuild
```
如果你的自定义词典是在数据库中管理的，那么也可以使用这种方法。或者自己实现`CustomDictionary`接口。


### 控制一切
CoreTokenizerBuilder也是继承自WordnetTokenizerBuilder,只是默认配置一系列处理器，再次基础上你同意可以
增加自定义的`WordpathProcessor`和`WordnetInitializer`实现。

## CRF分词
Crf的模型文件近200M，所有没有在Maven仓库中发布，暂时在百度云盘https://pan.baidu.com/s/1izg_ElEdFArgVa5UkKO1xw
可以下载，下载后放到` $data/model`文件夹下面。
![](images/crf_model.jpg)
data文件目录的设置，参照[资源加载](Resouce)。

```java
MynlpTokenizer tokenizer = MynlpTokenizers.crfTokenizer();
```
创建一个默认的CRF分词器实例。和Core类似，crf分词器只是在wordnet初始化阶段使用了CRF算法来填充。


具有如下特性：

特性 | 默认开启
--- | ---
词性分析           | 是
分词纠错           | 是
字母小写化           | 是
全角转半角           | 是




