<h2 id="metric" updated="20230323150640" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">metric</h2><h3 id="测试环境" updated="20230323150524" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">测试环境</h3><ol id="20230323150525-esh9jcd" updated="20230323151730" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li id="20230323150546-2m2lz9e" updated="20230323150546">数据源：go程序提供metrics api模拟数据源</li><li id="20230323150608-3fan23j" updated="20230323150608">数据采集：fluentbit input插件进行采集</li><li id="20230323150623-i9gdjik" updated="20230323150623">数据发送：fluentbit output插件并添加label发送至mo-agent</li><li id="20230323150627-sqdcukg" updated="20230323151730">数据处理：mo-agent 进行数据处理后写入mo内表</li><li id="20230323150745-ls66ipm" updated="20230323150947">数据存储：单机版mo（in docker），<a href="https://hub.docker.com/layers/matrixorigin/matrixone/nightly-796d73d6/images/sha256-3919cbb37a8542fdd2c2bb1790b31de6169b49e7bf71b5dfdb1c56414dfbb013?context=explore">nightly-796d73d6</a><span class="Apple-converted-space"> </span>3月23日</li></ol><p id="20230323150456-3sn0zbl" updated="20230323150456" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"></p><h3 id="数据情况" updated="20230323151153" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">数据情况</h3><p id="20230323151158-vervfik" updated="20230323151255" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">使用当个fluentbit input充当一个node的数据，以下是一个node的数据情况</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-go">// 共3200个seies，意味着一次采集有2000条数据分布在2000个指标表中
const Counter = 400   // 400 SERIES
const Gauge = 400     // 400 SERIES
const Histogram = 200 // 实际对应 600 个子指标 1600 SERIES
const Summary = 200   // 实际对应 600 个子指标 800 SERIES
</code></pre><ul id="20230323151258-sw87aqx" updated="20230323151504" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li id="20230323151504-9rkcmyc" updated="20230323151504">一个node采集一次共3200条数据，对应存在2000个metric数据表中，一个node第一次采集时还会额外存3200条label到labels表中</li></ul><p id="20230323151516-7zazzhr" updated="20230323151607" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">所以n个node一起采集的时候，采集一次会有 n<em>3200 条数据也是存在2000个metric数据表中，第一次同时采集时也会有n</em>3200 条label到labels表中</p><p id="20230323151519-7fb5emm" updated="20230323154528" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">为了还原真实情况，为每条数据都加上了k8s的label：</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-go">{
    "app_kubernetes_io_component": "\"metrics\"",
    "app_kubernetes_io_instance": "\"mo-agent-stack\"",
    "app_kubernetes_io_managed_by": "\"Helm\"",
    "app_kubernetes_io_name": "\"prometheus-node-exporter\"",
    "app_kubernetes_io_part_of": "\"prometheus-node-exporter\"",
    "app_kubernetes_io_version": "\"1.5.0\"",
    "cpu": "\"0\"",
    "helm_sh_chart": "\"prometheus-node-exporter-4.8.0\"",
    "instance": "\"00.0.0.009100\"",
    "job": "\"kubernetes-service-endpoints\"",
    "mode": "\"iowait\"",
    "namespace": "\"mo-ob\"",
    "node": "\"ip-12-3-4-56.cv-1111-1.compute.internal\"",
    "service": "\"mo-agent-stack-prometheus-node-exporter\"",
    "worker_num": "\"worker1\""
}
</code></pre><h3 id="测试表现" updated="20230323151701" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">测试表现</h3><p id="20230323153702-l8ax5ek" updated="20230323153708" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">表格说明：</p><ol id="20230323153708-bke0h00" updated="20230323155636" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li id="20230323153709-p7xozz8" updated="20230323155636">CPU情况，<span data-type="strong">使用100表示1C用满，200表示2C用满</span></li><li id="20230323153746-8nfw1bd" updated="20230323153749">MEN使用MB</li></ol><h4 id="测试1" updated="20230323151707" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">测试1</h4><p id="20230323151751-w5g9wvl" updated="20230323155600" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">mo-agent：</p><ul id="20230323155604-3pkdxg9" updated="20230323171954" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li id="20230323155605-z4kvm74" updated="20230323171954">资源限制：1C2G，采集间隔1分钟</li><li id="20230323155609-yigt9oj" updated="20230323155609">冷启动时因为需要建表和插入labels，一开始的资源占用会有所提升（尤其是内存，一开始大量labels插入堆积）label只会在一开始进行插入</li><li id="20230323170240-cmrdyjr" updated="20230323171342">mo-agent的内存占用主要体现在 cache 大量的series id中，一个series就有一个id，一个id是一个长度为32个字符的string：<span data-type="code">1be201876c0cb38527670a48a7282067</span>​​ 即32 Byte，10万个大概是3MB</li><li id="20230323165704-p06w313" updated="20230323165704">预建表：提前建好已知需要存储的表，减少冷启动压力</li><li id="20230323165729-o9q6ufh" updated="20230323165729">预加载：将已经在数据库中的label id和metric表名加载到内存</li></ul><p id="20230323155756-ntto40v" updated="20230323155801" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">MO：</p><ul id="20230323155802-9h5e6qw" updated="20230323155840" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><li id="20230323155803-hjlnirt" updated="20230323155840">刚开始冷启动时大量的建表操作和插入会使cpu到200%，后面稳定后会降回</li></ul><p id="20230323155555-znzrw0z" updated="20230323165653" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">冷启动（无预建表和预加载），稳定运行10分钟时：</p>

node个数 | 采集间隔 | 指标数 | 单次采集series量（等于总label数） | agent情况 | 整体情况
-- | -- | -- | -- | -- | --
1 | 1m | 2000 | 3200 | CPU：0-5MEN：68~80 | 数据插入正常，无阻塞
2 | 1m | 2000 | 6400 | CPU：0-5MEN：144~160 | 数据插入正常，无阻塞
6 | 1m | 2000 | 19200 | CPU：0-5MEN：240~250 | 数据插入正常，无阻塞
10 | 1m | 2000 | 32000 | CPU：0-5MEN：260~320 | 数据插入正常，无阻塞（fluentbit内存也200M）
20 | 1m | 2000 | 64000 | CPU：0-5MEN：250~500 | 一开始labels插入没完成的时候内存占用比较高（达到800m）后面稳定下来（当前版本需要8-9分钟）内存占用就会恢复到400M左右，数据没有堆积阻塞
30 | 1m | 2000 | 96000 | CPU：8MEN：稳定后700-850M | 同上，label20分钟才插完稳定，需要优化成并发
40 | 1m | 2000 | 128000 | CPU：8MEN：OOM | 失败：同上，一开始2000M内存爆了metric数据管道开始零星出现个位数堆积，随即很快就归0，此时插入一次数据没法很快就全部插完

<p id="20230323155323-ykcg4cq" updated="20230323170545" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"></p><blockquote id="20230323170503-r7tuhmg" updated="20230323173923" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><p id="20230323172715-89kc2d0" updated="20230323172754">以上的情况都是一次同时处理的数据，如果能让不同的node错开上报的时间就会很友好，而不是一次同时大量数据</p><p id="20230323173906-m3jtjg9" updated="20230323173923">随着数据量上升，主要瓶颈在于单线程插入labels速度较慢</p></blockquote><p id="20230403135128-5me3lcy" updated="20230403135128" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"></p>## metric

### 测试环境

1. 数据源：go程序提供metrics api模拟数据源
2. 数据采集：fluentbit input插件进行采集
3. 数据发送：fluentbit output插件并添加label发送至mo-agent
4. 数据处理：mo-agent 进行数据处理后写入mo内表
5. 数据存储：单机版mo（in docker），[nightly-796d73d6](https://hub.docker.com/layers/matrixorigin/matrixone/nightly-796d73d6/images/sha256-3919cbb37a8542fdd2c2bb1790b31de6169b49e7bf71b5dfdb1c56414dfbb013?context=explore) 3月23日


### 数据情况

使用当个fluentbit input充当一个node的数据，以下是一个node的数据情况

```go
// 共3200个seies，意味着一次采集有2000条数据分布在2000个指标表中
const Counter = 400   // 400 SERIES
const Gauge = 400     // 400 SERIES
const Histogram = 200 // 实际对应 600 个子指标 1600 SERIES
const Summary = 200   // 实际对应 600 个子指标 800 SERIES
```

* 一个node采集一次共3200条数据，对应存在2000个metric数据表中，一个node第一次采集时还会额外存3200条label到labels表中

所以n个node一起采集的时候，采集一次会有 n*3200 条数据也是存在2000个metric数据表中，第一次同时采集时也会有n*3200 条label到labels表中

为了还原真实情况，为每条数据都加上了k8s的label：

```go
{
    "app_kubernetes_io_component": "\"metrics\"",
    "app_kubernetes_io_instance": "\"mo-agent-stack\"",
    "app_kubernetes_io_managed_by": "\"Helm\"",
    "app_kubernetes_io_name": "\"prometheus-node-exporter\"",
    "app_kubernetes_io_part_of": "\"prometheus-node-exporter\"",
    "app_kubernetes_io_version": "\"1.5.0\"",
    "cpu": "\"0\"",
    "helm_sh_chart": "\"prometheus-node-exporter-4.8.0\"",
    "instance": "\"00.0.0.009100\"",
    "job": "\"kubernetes-service-endpoints\"",
    "mode": "\"iowait\"",
    "namespace": "\"mo-ob\"",
    "node": "\"ip-12-3-4-56.cv-1111-1.compute.internal\"",
    "service": "\"mo-agent-stack-prometheus-node-exporter\"",
    "worker_num": "\"worker1\""
}
```

### 测试表现

表格说明：

1. CPU情况，**使用100表示1C用满，200表示2C用满**
2. MEN使用MB

#### 测试1

mo-agent：

* 资源限制：1C2G，采集间隔1分钟
* 冷启动时因为需要建表和插入labels，一开始的资源占用会有所提升（尤其是内存，一开始大量labels插入堆积）label只会在一开始进行插入
* mo-agent的内存占用主要体现在 cache 大量的series id中，一个series就有一个id，一个id是一个长度为32个字符的string：`1be201876c0cb38527670a48a7282067` 即32 Byte，10万个大概是3MB
* 预建表：提前建好已知需要存储的表，减少冷启动压力
* 预加载：将已经在数据库中的label id和metric表名加载到内存

MO：

* 刚开始冷启动时大量的建表操作和插入会使cpu到200%，后面稳定后会降回

冷启动（无预建表和预加载），稳定运行10分钟时：

| node个数 | 采集间隔 | 指标数 | 单次采集series量（等于总label数） |          agent情况          | 整体情况                                                                                                                              |
| :--------: | ---------- | :------: | :---------------------------------: | :---------------------------: | --------------------------------------------------------------------------------------------------------------------------------------- |
|    1    | 1m       |  2000  |               3200               |    CPU：0-5<br />MEN：68~80    | 数据插入正常，无阻塞                                                                                                                  |
|    2    | 1m       |  2000  |               6400               |   CPU：0-5<br />MEN：144~160   | 数据插入正常，无阻塞                                                                                                                  |
|    6    | 1m       |  2000  |               19200               |   CPU：0-5<br />MEN：240~250   | 数据插入正常，无阻塞                                                                                                                  |
|    10    | 1m       |  2000  |               32000               |   CPU：0-5<br />MEN：260~320   | 数据插入正常，无阻塞（fluentbit内存也200M）                                                                                           |
|    20    | 1m       |  2000  |               64000               |   CPU：0-5<br />MEN：250~500   | 一开始labels插入没完成的时候内存占用比较高（达到800m）后面稳定下来（当前版本需要8-9分钟）内存占用就会恢复到400M左右，数据没有堆积阻塞 |
|    30    | 1m       |  2000  |               96000               | CPU：8<br />MEN：稳定后700-850M | 同上，label20分钟才插完稳定，需要优化成并发                                                                                           |
|    40    | 1m       |  2000  |              128000              |      CPU：8<br />MEN：OOM      | 失败：同上，一开始2000M内存爆了metric数据管道开始零星出现个位数堆积，随即很快就归0，此时插入一次数据没法很快就全部插完                    |


> 以上的情况都是一次同时处理的数据，如果能让不同的node错开上报的时间就会很友好，而不是一次同时大量数据
>
> 随着数据量上升，主要瓶颈在于单线程插入labels速度较慢