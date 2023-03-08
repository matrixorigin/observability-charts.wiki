# Metrics

针对某个 metric 进行分表，以指标名作为表名

```
CREATE TABLE IF NOT EXISTS `metrics`.`METRIC_NAME`(
    `series_id` VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    `timestamp` DATETIME(6) NOT NULL COMMENT "metric data collect time",
    `value` DOUBLE DEFAULT "0.0" COMMENT "metric value",
     PRIMARY KEY(series_id, timestamp)
);
```

而label则统一存在一张表上，后续有要求可以进一步分

```sql
CREATE TABLE IF NOT EXISTS metrics.labels (
    metric_name VARCHAR(1024) NOT NULL COMMENT "metric name",
    series_id VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    labels JSON NOT NULL COMMENT "key-value json mark labels",
    PRIMARY KEY(metric_name,series_id)
);

```

## 

## agent 写入

### 

### metric建表、labels插入

mo-agent在插入指标时先从cache中查看该指标表是否存在，如果不存在，就再执行指标表的建表语句，并保存observability .METRIC_NAME 在cache中

```
CREATE TABLE IF NOT EXISTS `observability`.`METRIC_NAME`(
    `series_id` VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    `timestamp` DATETIME(6) NOT NULL COMMENT "metric data collect time",
    `value` DOUBLE DEFAULT "0.0" COMMENT "metric value",
     PRIMARY KEY(series_id, timestamp)
);
```

还需要要检查需要写入的 labels 是否已经存在，series_id  通过（metric，labels）计算出来，使用cache判断是否存在，如果 series_id 不存在，说明这组 labels 不存在，此时需要往labels表进行插入：

```
INSERT INTO metrics.labels (metric_name,series_id,labels)
SELECT 'cpu','id-xxxx', '{"key":"value"}' FROM metrics.labels l WHERE NOT EXISTS 
(SELECT 1 FROM metrics.labels WHERE metric_name='cpu' AND series_id='id-xxxx');
```

而labels表本身会在程序启动初始化的时候创建

#### 

#### 执行逻辑

在api接收到数据后转发到m.metricCh <- req ，Manager.doTransfer 协程会负责接收case req := <-m.metricCh ，紧接着会执行TransferMetrics，而以上步骤包含（cache的判断、建特定的metirc表，插入labels）都发生在TransferMetrics之后，到此，也就完成了分表逻辑

接着就是m.collector.Collect(ctx, metric) 将指标数据放入流水线中并执行插入，见后文

### 

### 指标数据插入

因为series_id是可以计算出来的，所以指标数据的插入可以与label的插入解藕，核心是组织以下sql语句并执行，其中，表名即指标名

```
INSERT INTO `observability`.`metric_name` (series_id, timestamp, value)
VALUES ("id-xxxx", "2023-01-01 00:00:00", "1.0");
```

这里将实现一个batchSQLHandler ，他实现PipeImpl 接口，

```
type PipeImpl[T any, B any] interface {
	// NewItemBuffer create a new buffer for one kind of Item
	NewItemBuffer(name string) ItemBuffer[T, B]
	// NewItemBatchHandler handle the StoreBatch from an ItemBuffer, for example, execute an insert sql.
	// this handle may be running on multiple goroutine
	NewItemBatchHandler(ctx context.Context) func(batch B)
}
```

以下是实现的细节：

             1. NewItemBuffer会在流水线的collect阶段被调用，将传入一个object.metric结构（封装了指标数据的接口），该结构作为buffer中的item

             2. 紧接着是doGenrate阶段，私有函数genSQLData 函数会作为genBatchFunc 将object.metric指标数据结构化，通过调用FillRow方法、SqlWriter 的WriteRow 方法，将指标数据拼接成sql语句，并包装成ExportRequests（WriteRequest数组 ）并交给下一阶段

             3. 最后是doExport阶段，将会调用NewItemBatchHandler，此函数会执行WriteRequest接口的FlushAndClose函数 ，也就对应于sql writer中实现的执行sql语句的函数了

只需要分别实现以上函数，即可完成需求，但由于原实现的一些封装是私有的，需要拷贝一些代码

因为分表，表名不同需要动态创建&table.Table返回，则可沿用以上逻辑

```
var MetricTable = &table.Table{
	Account:  AccountUnset,
	Database: DatabaseUnset,
	Table:    MetricsTableName,
	Columns: []table.Column{
	    MetricTimestampColumn, MetricValueColumn, MetricSeriesIDColumn,
	},
	PrimaryKeyColumn: []table.Column{},
	Engine:           table.ExternalTableEngine,
	Comment:          `metric data`,
	PathBuilder:      table.NewAccountDatePathBuilder(table.WithDatabase(true)),
	AccountColumn:    nil,
	// SupportUserAccess
	SupportUserAccess:  false,
	SupportConstAccess: true,
}
```

## 

## ruler 查询

ruler的查询则较为简单，只需要将原本的查询语句换成以下语句即可，即先在 labels 表中查询所有符合条件 label 的 series_id，再与 metrics 表做内连接

单次：

```sql
SELECT fl.metric_name, fl.labels, timestamp, value
FROM `mo_ob_metrics`.`apiserver_audit_event_total` m
INNER JOIN 
(
SELECT metric_name,series_id,labels
FROM `mo_ob_metrics`.`labels` 
WHERE JSON_UNQUOTE(JSON_EXTRACT(labels,'$.arch')) = 'amd64' AND JSON_UNQUOTE(JSON_EXTRACT(labels,'$.beta_kubernetes_io_arch')) NOT REGEXP 'veth.+'
) fl ON m.series_id = fl.series_id
WHERE timestamp >= '2023-03-01 14:20:00' AND timestamp <= '2023-03-01 15:20:00';
```

需要保证 metric 先用 WHERE 过滤后再内连接应该会更高效

或者2次：

```sql
SELECT series_id, labels 
FROM `mo_ob_metrics`.`labels` 
WHERE JSON_UNQUOTE(JSON_EXTRACT(labels,'$.arch')) = 'amd64' AND JSON_UNQUOTE(JSON_EXTRACT(labels,'$.beta_kubernetes_io_arch')) NOT REGEXP 'veth.+';
拿到seried_ids后(是一个数组，需要分别执行的)
SELECT timestamp, value
FROM `mo_ob_metrics`.`apiserver_audit_event_total`
WHERE seried_id='seried_idxxxxx'
AND timestamp >= '2023-03-01 14:20:00' AND timestamp <= '2023-03-01 15:20:00';
```

# Logs

为了便于我们日志的查询和检索，我们需要商讨在k8s部署时添加两个label分别是 serviceName  和 appName ，后续针对日志查询的优化也可以借此进行分库分表，后续也方便在grafana上展示

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: xxx-deployment
  labels:
    serviceName: mo-service # 代表业务层面
    appName: mo-cn          # 代表具体的组件
```

以此为背景，我们可以初步以serviceName 业务分库，appName 分表，缓解压力

```sql
CREATE DATABASE IF NOT EXISTS mo_ob_logs;

CREATE TABLE IF NOT EXISTS `mo_ob_logs`.`<serviceName>`(
    `service_name` VARCHAR(1024) NOT NULL COMMENT "service name",
    `app_name` VARCHAR(1024) NOT NULL COMMENT "app name",
    `collect_time` DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    `timestamp` DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    `trace_id` varchar(36) DEFAULT "0" COMMENT "related request's TraceId",
    `span_id` varchar(16) DEFAULT "0" COMMENT "related request's SpanId",
    `logger_name` VARCHAR(1024) NOT NULL COMMENT "logger name",
    `level` VARCHAR(1024) NOT NULL COMMENT "log level, enum: debug, info, warn, error, panic, fatal",
    `caller` VARCHAR(1024) NOT NULL COMMENT "log caller, like: package/file.go:123",
    `message` TEXT NOT NULL COMMENT "log message content",
    `stack` VARCHAR(1024) NOT NULL COMMENT "log caller stack info",
    `labels` JSON NOT NULL COMMENT "key-value json mark labels",
     PRIMARYKEY(app_name,timestamp)
);
```

## 

## 索引

还没想好这里的索引应该怎么加，同一个appName可能有相同的timestamp？且appName已经做表名

```
CREATE UNIQUE INDEX logs_serviceName_index
ON `observability`.`metrics` ( appName,collect_time)
```

## 

## agent 写入

### 

### logs建库建表

mo-agent在插入日志数据时先从cache中查看该数据库、日志表是否存在，如果不存在，就再执行建表语句，并保存在cache中

```
CREATE DATABASE IF NOT EXISTS logs_<serviceName>;

CREATE TABLE IF NOT EXISTS `logs_<serviceName>`.`<appName>`(
    `timestamp` DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    `trace_id` varchar(36) DEFAULT "0" COMMENT "related request's TraceId",
    `span_id` varchar(16) DEFAULT "0" COMMENT "related request's SpanId",
    `collect_time` DATETIME(6) NOT NULL COMMENT "log recorded timestamp",
    `logger_name` VARCHAR(1024) NOT NULL COMMENT "logger name",
    `level` VARCHAR(1024) NOT NULL COMMENT "log level, enum: debug, info, warn, error, panic, fatal",
    `caller` VARCHAR(1024) NOT NULL COMMENT "log caller, like: package/file.go:123",
    `message` TEXT NOT NULL COMMENT "log message content",
    `stack` VARCHAR(1024) NOT NULL COMMENT "log caller stack info",
    `labels` JSON NOT NULL COMMENT "key-value json mark labels"
);
```

#### 

#### 执行逻辑

和metric的一样，也是发生在插入实际数据之前，在api接收到数据后转发到m.logCh <- req ，Manager.doTransfer 协程会负责接收case req := <-m.logCh ，紧接着会执行TransferLogs，而以上步骤包含（cache的判断、建特定的库表）都发生在TransferLogs之后，完成了以上步骤，也就完成了分表逻辑

接着就是m.collector.Collect(ctx, log) 将指标数据放入流水线中并执行插入

```
INSERT INTO `logs_<serviceName>`.`<appName>` (appName，timestamp, trace_id, span_id,collect_time,logger_name,level,caller,message,stack,labels)
VALUES ("...");
```

后续在流水线中的逻辑与原先不变，只是需要动态创建&table.Table

```
&table.Table{
	Account:  AccountUnset,
	Database: DatabaseUnset,
	Table:    LogsTableName,
	Columns: []table.Column{
		LogsTraceIDCol, LogsSpanIDCol,
		LogsTimestampCol, LogsCollectTimeCol,
		LogsLoggerNameCol, LogsLevelCol, LogsCallerCol, LogsMessageCol, LogsStackCol,
		LogsLabelsCol,
	},
	PrimaryKeyColumn: []table.Column{},
	Engine:           table.ExternalTableEngine,
	Comment:          `logs data`,
	PathBuilder:      table.NewAccountDatePathBuilder(table.WithDatabase(true)),
	AccountColumn:    nil,
	// SupportUserAccess
	SupportUserAccess:  false,
	SupportConstAccess: true,
}

```

## 

## ruler 查询

不变

```
SELECT appName，timestamp, trace_id, span_id,collect_time,logger_name,level,caller,message,stack,labels 
FROM `logs_<serviceName>`.`<appName>`
WHERE timestamp >= '2023-02-15 00:00:00' AND timestamp <= '2023-02-15 00:05:00';
```