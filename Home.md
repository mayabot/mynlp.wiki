# Mynlp: 一个高性能、模块化、可扩展的中文NLP工具包


## 功能模块和资源

功能模块

Group | 模块（artifactId） | 功能 
------ | ------ | ------------
com.mayabot.mynlp | mynlp-core | 基础功能 Guice、logger、资源、基础数据结构和算法
com.mayabot.mynlp | mynlp-perceptron | 通用序列标注感知机
com.mayabot.mynlp | mynlp-segment | 分词
com.mayabot.mynlp | mynlp-classification | 文本分类
com.mayabot.mynlp | mynlp-lucene | lucene 分析器接口实现
com.mayabot.mynlp | mynlp-pinyin | 文字转拼音
com.mayabot.mynlp | mynlp-summary | 文本摘要
com.mayabot.mynlp | mynlp-transform | 繁简体互转

当前版本

词典和模型资源

group | Name | Version | desc
------ | ------ | ----- | ------
com.mayabot.mynlp.resource | mynlp-resource-coredict | 1.0.0 | 核心词典
com.mayabot.mynlp.resource | mynlp-resource-pos | 1.0.0 | 词性标注模型
com.mayabot.mynlp.resource | mynlp-resource-ner | 1.0.0 | 命名实体识别、人名识别模型
com.mayabot.mynlp.resource | mynlp-resource-cws | 1.0.0 | 感知机分词模型
com.mayabot.mynlp.resource | mynlp-resource-custom | 1.0.0 | 常见自定义扩展词库

_其中coredict,pos,ner三个资源默认被mynlp-segment依赖，无需额外导入_


mynlp由多模块构成，每个模块都发行JAR到maven仓库中（`groupId=com.mayabot.mynlp`），您可以直接在项目中引用。


## 词典和模型文件

## 目录
- xx
