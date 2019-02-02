## 日志系统

Mynlp中借鉴了Elasticsearch中集成各个日志的方法。这样设计的目的是完美兼容宿主运行环境的日志配置。

Mynlp使用了一个Logger抽象层，系统运行时去Classpath查找各种Logger的实现类，如果找到了就会使用对应的实现。
所以你可以自由地选择Logger实现。<br/>

支持如下日志系统：

日志 | 备注
--- | ---
JdkLogger    | java.util.logging.Logger
Log4JLogger  | log4j 1.x
Log4J2Logger | log4j 2.x，logback
Slf4JLogger  | slf4j

比如在你的工程中加入logback依赖：
```
compile group: 'ch.qos.logback', name: 'logback-classic', version: '1.2.3'
```

mynlp会自动使用logback输出配置。