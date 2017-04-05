# spark初始化
Spark 编程的第一步是需要创建一个 SparkContext 对象，用来告诉 Spark 如何访问集群。在创建 SparkContext 之前，你需要构建一个SparkConf 对象， SparkConf 对象包含了一些你应用程序的信息。

`val conf = new SparkConf().setAppName(appName).setMaster(master)`

`new SparkContext(conf)`

# 使用shell
在 Spark shell 中，有一个专有的 SparkContext 已经为你创建好。在变量中叫做 sc。你自己创建的 SparkContext 将无法工作。可以用 --master 参数来设置 SparkContext 要连接的集群，用 --jars 来设置需要添加到 classpath 中的 JAR 包，如果有多个 JAR 包使用逗号分割符连接它们。例如：在一个拥有 4 核的环境上运行 bin/spark-shell

`./bin/spark-shell --master local[4]`

