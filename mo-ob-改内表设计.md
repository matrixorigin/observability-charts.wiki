> 另有实现文档正在编写

# Metrics

针对某个 metric 进行分表，以指标名作为表名

```sql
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


## agent 写入


### metric建表、labels插入

mo-agent在插入指标时先从cache中查看该指标表是否存在，如果不存在，就再执行指标表的建表语句，并保存observability .METRIC_NAME 在cache中

```sql
CREATE TABLE IF NOT EXISTS `observability`.`METRIC_NAME`(
    `series_id` VARCHAR(1024) NOT NULL COMMENT "abstract of json labels",
    `timestamp` DATETIME(6) NOT NULL COMMENT "metric data collect time",
    `value` DOUBLE DEFAULT "0.0" COMMENT "metric value",
     PRIMARY KEY(series_id, timestamp)
);
```

还需要要检查需要写入的 labels 是否已经存在，series_id  通过（metric，labels）计算出来，使用cache判断是否存在，如果 series_id 不存在，说明这组 labels 不存在，此时需要往labels表进行插入：

```sql
INSERT INTO metrics.labels (metric_name,series_id,labels) VALUES
('cpu','id-xxxx', '{"key":"value"}');
```

labels表本身会在程序启动初始化的时候创建

#### 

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

```
CREATE UNIQUE INDEX logs_serviceName_index
ON `observability`.`metrics` (appName,timestamp)
```

## 

## agent 写入

logs建表：mo-agent在插入日志数据时先从cache中查看该数据库、日志表是否存在，如果不存在，就再执行建表语句，并保存在cache中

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

logs写入

```sql
INSERT INTO `logs_<serviceName>`.`<appName>` (appName，timestamp, trace_id, span_id,collect_time,logger_name,level,caller,message,stack,labels)
VALUES ("...");
```



## ruler 查询

不变

```
SELECT appName，timestamp, trace_id, span_id,collect_time,logger_name,level,caller,message,stack,labels 
FROM `logs_<serviceName>`.`<appName>`
WHERE timestamp >= '2023-02-15 00:00:00' AND timestamp <= '2023-02-15 00:05:00';
```