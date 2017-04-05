# 1.spark初始化
##spark 初始化
Spark 编程的第一步是需要创建一个 SparkContext 对象，用来告诉 Spark 如何访问集群。在创建 SparkContext 之前，你需要构建一个SparkConf 对象， SparkConf 对象包含了一些你应用程序的信息。

`val conf = new SparkConf().setAppName(appName).setMaster(master)`

`new SparkContext(conf)`

## 使用shell
在 Spark shell 中，有一个专有的 SparkContext 已经为你创建好。在变量中叫做 sc。你自己创建的 SparkContext 将无法工作。可以用 --master 参数来设置 SparkContext 要连接的集群，用 --jars 来设置需要添加到 classpath 中的 JAR 包，如果有多个 JAR 包使用逗号分割符连接它们。例如：在一个拥有 4 核的环境上运行 bin/spark-shell

`./bin/spark-shell --master local[4]`

`./bin/spark-shell --master local[4] --jars code.jar`

# 2.RDD
## 集合
有 2 种方式创建 RDDs：

1.第一种是在你的驱动程序中并行化一个已经存在的集合；

并行集合 (Parallelized collections) 的创建是通过在一个已有的集合(Scala Seq)上调用 SparkContext 的 parallelize 方法实现的。集合中的元素被复制到一个可并行操作的分布式数据集中。

`val data = Array(1, 2, 3, 4, 5)`

`val distData = sc.parallelize(data)`

2.外部数据集

引用一个外部存储系统的数据集，例如共享的文件系统，HDFS，HBase或其他 Hadoop 数据格式的数据源。

`val distFile = sc.textFile("data.txt")`

ps:如果使用本地文件系统路径，文件必须能在 work 节点上用相同的路径访问到。要么复制文件到所有的 workers，要么使用网络的方式共享文件系统。
所有 Spark 的基于文件的方法，包括 textFile，能很好地支持文件目录，压缩过的文件和通配符。例如，你可以使用 textFile("/my/文件目录")，textFile("/my/文件目录/*.txt") 和 textFile("/my/文件目录/*.gz")。

## RDD操作
你也可以使用 persist (或 cache)方法持久化(persist)一个 RDD 到内存中。

### 传递函数到 Spark
1. 匿名函数 (Anonymous function syntax)，可以在比较短的代码中使用。
2. 全局单例对象里的静态方法。例如，你可以定义 object MyFunctions 然后传递 MyFounctions.func1

### 使用键值对
`val pairs = lines.map(s => (s, 1))`

`val counts = pairs.reduceByKey((a, b) => a + b)`

隐式转换
org.apache.spark.SparkContext._

# 3.部署

## 用spark-submit启动应用程序
