# 改内表设计方案

## Background

目前可观测的存储方案是使用s3的外表，由mo-agent作为remote write endpoint接收各种采集的数据源并将其转存为s3文件（csv，tae），这么做的好处是mo-agent的运行可以完全不依赖mo-cluster，在一定程度上提高了可用性

![image](https://user-images.githubusercontent.com/69068661/223960759-001e0dee-7a61-4b5e-a1f7-e2787d6b1958.png "旧版mo-ob写外表的架构")


但由于目前mo对外表的支持度有限，外表的存储方案使得各种查询操作的速度为几乎不可用的状态，所以当下我们需要将ob的数据统一改外写内表而不是s3，并通过一个合理的优化手段使得0.7迭代中mo-ob能在目前的集群规模、数据规模下正常运行，以下则是改内表后的架构图

![image](https://user-images.githubusercontent.com/69068661/223960851-3df7662e-30f6-41b7-b3d9-933a5318ff38.png "新版mo-ob写内表的架构")


## Metrics

针对某个 metric 进行分表，以指标名作为表名

```sql
CREATE TABLE IF NOT EXISTS `mo_ob_metrics`.`metric_name`(
    `series_id` VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    `timestamp` DATETIME(6) NOT NULL COMMENT "metric data collect time",
    `value` DOUBLE DEFAULT "0.0" COMMENT "metric value",
     PRIMARY KEY(series_id, timestamp)
);
```

而label则统一存在一张表上，后续有要求可以进一步分

```sql
CREATE TABLE IF NOT EXISTS mo_ob_metrics.labels (
    metric_name VARCHAR(1024) NOT NULL COMMENT "metric name",
    series_id VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    labels JSON NOT NULL COMMENT "key-value json mark labels",
    PRIMARY KEY (metric_name, series_id)
);

```


### agent 写入

**metric建表：**mo-agent在插入指标时先从cache中查看该指标表是否存在，如果不存在，就再执行指标表的建表语句，并保存 [metric_name] 在cache中

> 注：由于目前mo表名在建表时是大小写不敏感的，但在查询的时候的表名却大小写敏感，agent统一将其改为小写

```sql
CREATE TABLE IF NOT EXISTS `mo_ob_metrics`.`metric_name`(
    `series_id` VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    `timestamp` DATETIME(6) NOT NULL COMMENT "metric data collect time",
    `value` DOUBLE DEFAULT "0.0" COMMENT "metric value",
     PRIMARY KEY(series_id, timestamp)
);
```

**labels插入：**需要要检查需要写入的 labels 是否已经存在，series_id  通过（metric，labels）计算出来，使用cache判断是否存在，如果 series_id 不存在，说明这组 labels 不存在，此时需要往labels表进行插入，labels表本身会在程序启动初始化的时候创建：

```sql
INSERT INTO mo_ob_metrics.labels (metric_name,series_id,labels) VALUES
('cpu','id-xxxx', '{"key":"value"}');
```

**指标数据插入**：因为series_id是可以计算出来的，所以指标数据的插入可以与label的插入解藕，核心是组织以下sql语句并执行，其中，表名即指标名

```sql
INSERT INTO `mo_ob_metrics`.`metric_name` (series_id, timestamp, value)
VALUES ("id-xxxx", "2023-01-01 00:00:00", "1.0");
```

### ruler 查询

ruler的查询则较为简单，只需要将原本的查询语句换成以下语句即可，即先在 labels 表中查询所有符合条件 label 的 series_id，再与 metrics 表做内连接

```sql
SELECT l.metric_name, timestamp, value, l.labels, l.series_id 
FROM `mo_ob_metrics`.`apiserver_audit_event_total` m
INNER JOIN 
( 
SELECT metric_name, series_id, labels 
FROM `mo_ob_metrics`.`labels`  
WHERE JSON_UNQUOTE(JSON_EXTRACT(labels,'$.arch')) = 'amd64' AND JSON_UNQUOTE(JSON_EXTRACT(labels,'$.beta_kubernetes_io_arch')) NOT REGEXP 'veth.+'
) as l ON m.series_id = l.series_id 
WHERE timestamp >= '2023-03-01 14:20:00' AND timestamp <= '2023-03-01 15:20:00';
```

（需要保证 metric 先用 WHERE 过滤后再内连接应该会更高效）

## Logs

为了便于我们日志的查询和检索，我们需要商讨在k8s部署时添加两个label分别是 serviceName  和 appName ，后续针对日志查询的优化也可以借此进行分库分表，后续也方便在grafana上展示

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: xxx-deployment
  labels:
    serviceName: mo-service # 代表业务层面
    serviceName: mo-cn          # 代表具体的组件
```

以此为背景，我们可以初步以serviceName  分表，缓解压力

> 注：目前是使用 k8s namespace 和 container 分别充当serviceName和serviceName，见此文档

```sql
CREATE DATABASE IF NOT EXISTS mo_ob_logs;

CREATE TABLE IF NOT EXISTS `mo_ob_logs`.`<serviceName>`(
    service_name VARCHAR(1024) NOT NULL COMMENT "service name",
    app_name VARCHAR(1024) NOT NULL COMMENT "app name",
    collect_time DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    timestamp DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    logger_name VARCHAR(1024) NOT NULL COMMENT "logger name",
    level VARCHAR(1024) NOT NULL COMMENT "log level, enum: debug, info, warn, error, panic, fatal",
    caller VARCHAR(1024) NOT NULL COMMENT "log caller, like: package/file.go:123",
    message TEXT NOT NULL COMMENT "log message content",
    stack VARCHAR(1024) NOT NULL COMMENT "log caller stack info",
    labels JSON NOT NULL COMMENT "key-value json mark labels",
    INDEX(app_name,timestamp)
);
```

### agent 写入

**logs建表：**mo-agent在插入日志数据时先从cache中查看该日志表是否存在，如果不存在，就再执行建表语句，并保存在cache中

```sql
CREATE DATABASE IF NOT EXISTS mo_ob_logs;

CREATE TABLE IF NOT EXISTS `mo_ob_logs`.`<serviceName>`(
    service_name VARCHAR(1024) NOT NULL COMMENT "service name",
    app_name VARCHAR(1024) NOT NULL COMMENT "app name",
    collect_time DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    timestamp DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    logger_name VARCHAR(1024) NOT NULL COMMENT "logger name",
    level VARCHAR(1024) NOT NULL COMMENT "log level, enum: debug, info, warn, error, panic, fatal",
    caller VARCHAR(1024) NOT NULL COMMENT "log caller, like: package/file.go:123",
    message TEXT NOT NULL COMMENT "log message content",
    stack VARCHAR(1024) NOT NULL COMMENT "log caller stack info",
    labels JSON NOT NULL COMMENT "key-value json mark labels",
    INDEX(app_name,timestamp)
);
```

**logs写入：**

```sql
INSERT INTO `mo_ob_logs`.`<serviceName>` (appName，timestamp, trace_id, span_id,collect_time,logger_name,level,caller,message,stack,labels)
VALUES ("...");
```

### grafana 直接查询

不变

```sql
SELECT appName，timestamp, trace_id, span_id,collect_time,logger_name,level,caller,message,stack,labels 
FROM `mo_ob_logs`.`<serviceName>`
WHERE app_name='name' AND timestamp >= '2023-02-15 00:00:00' AND timestamp <= '2023-02-15 00:05:00';
```


# 改内表实现

此PR实现MO-Agent的改内表写入（针对metric、log），其中metric使用两表的设计，相关的逻辑如下：


## Metric 数据写入

在api接收到数据后转发到**transfer处理**管道中 `m.metricCh <- req` ，`Manager.doTransfer`方法将消费各个数据管道（还包括log、trace）接收到的数据序列化为一个`batchpipe.HasName`结构，由于Metric数据可以拆分为data和label两部分，在序列化的过程中会解析出label部分并计算出seriesID，将其封装成结构体发送至`manager.labelCh <- lb`进行异步插入处理，而其data部分将由`m.collector.Collect(ctx, metric)`方法进行收集，将该指标数据放入批处理流水线中

Manager会持有metric_name，series_id，log_table_name的cache（使用LRU），并每隔一段时间日志输出cache的命中情况，这部分代码在`pkg/export/cache`

### data 数据插入

```go
MOCollector.doCollect -> MOCollector.doGenerate -> MOCollector.doExport 
```

data数据在批处理流线线中将经历 collect、generate、export 三个阶段，每个阶段的处理后的输出将作为下一阶段的输入，但流水线具体的执行行为是由用户通过实现以下的一些接口定义的，在初始化的时候，我们将会给MOCollector传入一个`PipeImpl[T any, B any]`和用于生成RowWriter的`table.WriterFactory`函数对象

```go
type PipeImpl[T any, B any] interface {
    // NewItemBuffer create a new buffer for one kind of Item
    NewItemBuffer(name string) ItemBuffer[T, B]
    // NewItemBatchHandler handle the StoreBatch from an ItemBuffer, for example, execute an insert sql.
    // this handle may be running on multiple goroutine
    NewItemBatchHandler(ctx context.Context) func(batch B)
}

type RowWriter interface {
    WriteRow(row *Row) error
    // GetContent get buffer content
    GetContent() string
    // FlushAndClose flush its buffer and close.
    FlushAndClose() (int, error)
}

type RowField interface {
    GetTable() *Table
    FillRow(context.Context, *Row)
}
```

1. 在doCollect阶段，将会为传入的data数据调用`NewItemBuffer`构建一个专用的buffer，并将该数据添加到buffer中
2. 到doGenerate阶段，将数据包装成`RowField`后，调用`item.GetTable().GetRow(ctx).GetAccount()`区分不同的指标并为其创建不同的`RowWriter` ，调用`item.FillRow(ctx, row)`和RowWriter的`w.WriteRow(row)`将数据写入封装成`table.ExportRequests`，发送到下一阶段
3. 最后，到了doExport阶段将调用`NewItemBatchHandler`函数，最终该函数将调用`RowWriter.FlushAndClose()`,在我们的场景下就是要执行sql将数据落盘了

所以综上所示，我们将复用该批处理流水线，并实现其中关键的RowWriter和RowField两个接口，即可以实现：接收数据->序列化为sql语句->执行sql语句落盘的功能，这部分接口的实现代码主要在`pkg/export/log`、`pkg/export/metric`、`pkg/export/sql_writer.go`下的新添代码中


### Metric 的分表与建表


Metric天然根据metric name分表，而在目前版本的实现中，建表的逻辑被写在doGenerate阶段的WriteRow函数中，在这个阶段，metric数据将会被序列化为sql语句

```go
// WriteRow handle sql generate
func (s *SqlWriter) WriteRow(row *table.Row) error {
    s.createDataTable(row)
    ...build sql
    return nil
}
```

由于目前的实现中，一个batch中可以有多种指标数据，这会导致某个指标建表时会阻塞其他指标数据的插入，需要改进

#### 预创建

在Manager 初始化时，从config中读取指标名列表进行建表并加载到cache中

#### 预加载

在Manager 初始化时，从db中读取指标名、label、log表名加载到cache中

#### 改进

1. 将建表逻辑放到`NewItemBuffer`中
2. 为每一个指标建立单独的bufferholder，这样在建表阻塞时只会阻塞一种指标
3. 预加载、预创建都可以开多协程加速


### Label 异步插入[需要重点优化]

目前版本的Label在最初接收api后序列化的步骤时被发送到`manager.labelCh <- lb`管道执行`InsertLabels`异步插入处理，会比较耗时，伪代码如下

```go
func (m *Manager) InsertLabels(ctx context.Context, label *object.Label) error {
    if !labelCache.Check(label.SeriesId) {
        exist := m.CheckLabelExistFromDB
        if !exist {
            执行sql insert
	    再次CheckLabelExistFromDB
	}
	labelCache.Set(label.SeriesId, val)
    }
    label.Free()
    return nil
}
```

> 注：需要优化成 BatchInsert ，并从doTransfer中抽离出来避免阻塞




## Logs 数据写入

Logs的数据与metric相比无需处理label，其他相同