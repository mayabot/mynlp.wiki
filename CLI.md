## 命令行工具

Mynlp提供一个命令行工具（目前还处于开发中）<br>
目前不提供下载，只能自行构建。

1. clone https://github.com/mayabot/mynlp.git<br>
2. ./gradlew :mynlp-cli:build
3. 在mynlp-cli/build/distributions目录中找到tar或zip文件进行解压

解压出来是如下目录结构：
![Cli](images/cli.jpg)
Mac或Linuc用户使用`mynlp-cli`，Windows使用mynlp-cli.bat命令。 

```text
$ mynlp-cli
Welcome to Mynlp  2.0.0-BETA3.
mynlp <subcmd> [OPTIONS]

segment	segment [options] 

输入 help <CMD> 查看相关命令的使用帮助
```
目前只有分词工具

### 分词
```text
$ mynlp-cli help segment
usage: segment [options]
options:
 -f,--file <File>   被分词的文本文件
 -o,--out <File>    结果保存到文件
 -p,--pos           是否词性标注
```

例子：
```text
$ mynlp-cli segment -p 你好世界
你好/vl 世界/n 
```

目前开发时间有限，后续CLI会加入语料预处理、分词、等等实用的命令行工具，也希望大家一起来构建这个实用的CLI工具，多多提交代码！

