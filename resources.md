## 资源加载


资源文件被独立发布到group=com.mayabot.mynlp.resource下。

Name(artifactId) | Version | 尺寸 |desc | 默认导入
------ | ----- | --- | --- | ---
mynlp-resource-coredict | 1.0.0 | 19.1M | 核心词典 | 是
mynlp-resource-pos | 1.0.0 | 18.4M | 词性标注模型 | 是
mynlp-resource-ner | 1.0.0 | 14.1M |命名实体识别、人名识别模型 | 是
mynlp-resource-cws | 1.0.0 |65.5M |感知机分词模型 | 否
mynlp-resource-custom | 1.0.0 | 2.3M | 常见自定义扩展词库 | 否

coredict \ pos \ ner 默认被segment模块依赖。因为cws文件过大，如果使用了感知机分词，自行导入依赖。

### maven仓库加速
由于国内访问maven过慢，容易导致资源文件无法下载。请更具你的mavne或者gradle环境，自行设置阿里云或者华为云镜像加速。

- 华为云 'https://mirrors.huaweicloud.com/repository/maven/'
- 阿里云 'http://maven.aliyun.com/nexus/content/groups/public/'

gradle加速配置实例：
修改~/init.gradle文件
```groovy
allprojects {

    repositories {
        //mavenLocal()

        boolean added = false
        whenObjectRemoved {
            if(!added){
                addLast maven { 
                          url 'https://mirrors.huaweicloud.com/repository/maven/'
			//url 'http://maven.aliyun.com/nexus/content/groups/public/'
                }
            }
            added = true
        }

        all { ArtifactRepository repo ->
            if (repo instanceof MavenArtifactRepository) {
                def url = repo.url.toString()

                if (url.contains('org/maven2') || url.startsWith('https://jcenter.bintray.com/')) {
                    //project.logger.lifecycle "Repository ${repo.url} replaced by $REPOSITORY_URL."
                    remove repo
                }
            }
        }

    }

    buildscript {

        repositories {
      
            maven { url 'https://repo.huaweicloud.com/repository/maven/' }

            all { ArtifactRepository repo ->
                if (repo instanceof MavenArtifactRepository) {
                    def url = repo.url.toString()
                    if (url.contains('org/maven2') || url.startsWith('https://jcenter.bintray.com/')) {
                    	//project.logger.lifecycle "Repository ${repo.url} replaced by $REPOSITORY_URL."
                    	remove repo
                    }
                }
            }
        }
    }

}

```

### 资源加载器
MynlpEnv对象负责从系统中加载文件资源，包含三个默认加载器：
- File
- JARFile
- classpath

当你通过maven依赖导入资源文件jar后，classpath加载器会加载到这些资源。

由于一些其他的情况，不希望从classpath中依赖，比如FAT Jar打包过大。

### mynlp.data

资源加载器File和JARFile是从${mynlp.data}指定的目录去加载资源文件，
默认 ${mynlp.data} = ~/mynlp.data

假设加载资源路径`core-dict/CoreDict.txt`,
```
mynlpEnv.loadResource("core-dict/CoreDict.txt")
```

- FileLoader 尝试访问 ~/mynlp.data/core-dict/CoreDict.txt
- JARFile 尝试访问 ~/mynlp.data/*.jar/core-dict/CoreDict.txt

如果你打算从mynlp.data中加载资源文件，记得从segment依赖中exclude这些资源包
```
    compile group: 'com.mayabot.mynlp', name: 'mynlp-segment', version: '3.0.0-beta.1'
    {
        exclude group: "com.mayabot.mynlp.resource"
    }
```

### 自定义NlpResourceFactory
用户自定义NlpResourceFactory，以实现自定义策略，如从数据库中加载词典内容。

mynlp资源加载默认策略，是从各个地方加载文件类型的资源。如果你需要从数据库、url或其他环境中加载资源，你可以通过实现
NlpResourceFactory来自定义文件资源加载策略，比如从数据库、HDFS、redis等来源。

自定义的NlpResourceFactory安装方法如下：
```java
Mynlps.install(mynlpBuilder -> {
            mynlpBuilder.addResourceFactory(yourNlpResourceFactory);
        });
```

比如当你需要从mynlp数据库中加载自定义分词词典，只需要实现一个接口就可以完成对mynlp的扩充了。