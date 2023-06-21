# 开放端口让prometheus采集业务metric

## 介绍

参照mock-server.go的写法，定义所需要的类型的指标，并使用以下代码创建采集器，不同类型指标的采集的详细信息可以参考[[官方文档](https://prometheus.io/docs/concepts/metric_types/#counter)](https://prometheus.io/docs/concepts/metric_types/#counter)：

```go
var (
    // Counter类型的指标
    opsProcessed = prometheus.NewCounter(prometheus.CounterOpts{
        Name: "myapp_processed_ops_total",
        Help: "The total number of processed events",
    })
    // Gauge类型的指标
    opsQueued = prometheus.NewGauge(prometheus.GaugeOpts{
        Namespace: "mo",
        Subsystem: "blob_storage",
        Name:      "ops_queued",
        Help:      "Number of blob storage operations waiting to be processed.",
    })
    // Histogram类型的指标
    temps = prometheus.NewHistogram(prometheus.HistogramOpts{
        Name:    "pond_temperature_celsius",
        Help:    "The temperature of the frog pond.", // Sorry, we can't measure how badly it smells.
        Buckets: prometheus.LinearBuckets(20, 5, 5),  // 5 buckets, each 5 centigrade wide.
    })
    // Summary类型的指标
    temps_summary = prometheus.NewSummary(prometheus.SummaryOpts{
        Name:       "pond_temperature_celsius_summary",
        Help:       "The temperature of the frog pond.",
        Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
    })
)
```

而后开放端口监听即可：

```go
func main() {
    metricsChange()
    // reg 是使用 prometheus.NewRegistry() 创建的空采集器，不带有任何默认指标
    reg := prometheus.NewRegistry()
    // 如果需要采集 go 程序的默认内置指标，解引用以下代码即可
    // reg.MustRegister(prometheus.NewProcessCollector(prometheus.ProcessCollectorOpts{}))
    // reg.MustRegister(prometheus.NewGoCollector())

    // 将所有采集器注册到reg里
    reg.MustRegister(opsProcessed, opsQueued, temps, temps_summary)
    // 同时采集多指标需要这样写handler
    http.Handle("/metrics", promhttp.HandlerFor(reg, promhttp.HandlerOpts{Registry: reg}))
    // curl http://localhost:2112/metrics
    http.ListenAndServe(":2112", nil)
}
```

以上实例使用 `reg := prometheus.NewRegistry()` 创建一个指标完全为空的采集器，默认不带有任何指标，如需采集内置指标，需要额外进行注册，详见注释代码

## 完整案例：mock-server.go

```go
package main

import (
    "math"
    "net/http"
    "time"

    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
    // Counter类型的指标
    opsProcessed = prometheus.NewCounter(prometheus.CounterOpts{
        Name: "myapp_processed_ops_total",
        Help: "The total number of processed events",
    })
    // Gauge类型的指标
    opsQueued = prometheus.NewGauge(prometheus.GaugeOpts{
        Namespace: "mo",
        Subsystem: "blob_storage",
        Name:      "ops_queued",
        Help:      "Number of blob storage operations waiting to be processed.",
    })
    // Histogram类型的指标
    temps = prometheus.NewHistogram(prometheus.HistogramOpts{
        Name:    "pond_temperature_celsius",
        Help:    "The temperature of the frog pond.", // Sorry, we can't measure how badly it smells.
        Buckets: prometheus.LinearBuckets(20, 5, 5),  // 5 buckets, each 5 centigrade wide.
    })
    // Summary类型的指标
    temps_summary = prometheus.NewSummary(prometheus.SummaryOpts{
        Name:       "pond_temperature_celsius_summary",
        Help:       "The temperature of the frog pond.",
        Objectives: map[float64]float64{0.5: 0.05, 0.9: 0.01, 0.99: 0.001},
    })
)

// 模拟数据变化
func metricsChange() {
    go func() {
        for {
            opsProcessed.Inc()
            // 10 operations queued by the goroutine managing incoming requests.
            opsQueued.Add(1)
            time.Sleep(2 * time.Second)
            // A worker goroutine has picked up a waiting operation.
            opsQueued.Dec()

            // Simulate some observations.
            for i := 0; i < 20; i++ {
                temps.Observe(30 + math.Floor(120*math.Sin(float64(i)*0.1))/10)
            }

            // Simulate some observations.
            for i := 0; i < 20; i++ {
                temps_summary.Observe(30 + math.Floor(120*math.Sin(float64(i)*0.1))/10)
            }

        }
    }()
}

func main() {
    metricsChange()
    // reg 是使用 prometheus.NewRegistry() 创建的空采集器，不带有任何默认指标
    reg := prometheus.NewRegistry()
    // 如果需要采集 go 程序的默认内置指标，解引用以下代码即可
    // reg.MustRegister(prometheus.NewProcessCollector(prometheus.ProcessCollectorOpts{}))
    // reg.MustRegister(prometheus.NewGoCollector())

    // 将所有采集器注册到reg里
    reg.MustRegister(opsProcessed, opsQueued, temps, temps_summary)
    // 同时采集多指标需要这样写handler
    http.Handle("/metrics", promhttp.HandlerFor(reg, promhttp.HandlerOpts{Registry: reg}))
    // curl http://localhost:2112/metrics
    http.ListenAndServe(":2112", nil)
}
```

### 启动示例

```bash
$ go run mock-server.go 
$ curl http://localhost:2112/metrics

# HELP mo_blob_storage_ops_queued Number of blob storage operations waiting to be processed.
# TYPE mo_blob_storage_ops_queued gauge
mo_blob_storage_ops_queued 1
# HELP myapp_processed_ops_total The total number of processed events
# TYPE myapp_processed_ops_total counter
myapp_processed_ops_total 11
# HELP pond_temperature_celsius The temperature of the frog pond.
# TYPE pond_temperature_celsius histogram
pond_temperature_celsius_bucket{le="20"} 0
pond_temperature_celsius_bucket{le="25"} 0
pond_temperature_celsius_bucket{le="30"} 10
pond_temperature_celsius_bucket{le="35"} 50
pond_temperature_celsius_bucket{le="40"} 110
pond_temperature_celsius_bucket{le="+Inf"} 200
pond_temperature_celsius_sum 7630.000000000007
pond_temperature_celsius_count 200
# HELP pond_temperature_celsius_summary The temperature of the frog pond.
# TYPE pond_temperature_celsius_summary summary
pond_temperature_celsius_summary{quantile="0.5"} 39.3
pond_temperature_celsius_summary{quantile="0.9"} 41.8
pond_temperature_celsius_summary{quantile="0.99"} 41.9
pond_temperature_celsius_summary_sum 7630.000000000007
pond_temperature_celsius_summary_count 200
# HELP promhttp_metric_handler_errors_total Total number of internal errors encountered by the promhttp metric handler.
# TYPE promhttp_metric_handler_errors_total counter
promhttp_metric_handler_errors_total{cause="encoding"} 0
promhttp_metric_handler_errors_total{cause="gathering"} 0


# 启动prom进行采集，并写入到mo-agent
$ docker-compose up -d
# 查看prom采集并写入到mo-agent的打印输出
$ docker logs mo-agent --follow
```

## 参考

https://prometheus.io/docs/guides/go-application/

https://pkg.go.dev/github.com/prometheus/client_golang@v1.14.0/prometheus

https://pkg.go.dev/github.com/prometheus/client_golang@v1.14.0/prometheus