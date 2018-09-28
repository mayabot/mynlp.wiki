# 如何贡献

如果你对mynlp感兴趣，想成mynlp的贡献者，我们十分欢迎你通过以下方式为Mynlp做出贡献：

1. 提交ISSUE：提交BUG报告，发起关于新功能讨论，吐槽等。
2. 向项目提交Code。
3. 在您的blog的文章中介绍Mynlp的特性和使用场景。
4. 帮助其他用户回答ISSUE的问题
5. 如果您的项目或者公司中使用Mynlp，请通过ISSUE告知大家。
6. 如果您的文章或者开源项目中使用了Mynlp，请附加Mynlp的Github项目地址。

谢谢你们！

## Gradle环境
mynlp使用gradle编译和打包。Gradle在国内最好设置国内的镜像服务器，可选选择阿里云或者华为云的镜像。

下面列举华为云镜像配置方法，编辑文件 `~/.gralde/init.gradle`
```text
allprojects {
    repositories {
        boolean added = false
        whenObjectRemoved {
            if(!added){
                addLast maven {
                        url 'https://mirrors.huaweicloud.com/repository/maven/'
                        // url 'https://maven.aliyun.com/repository/public/'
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
## IDE环境
你可以随意选择Eclipse或者IDEA进行开发。
