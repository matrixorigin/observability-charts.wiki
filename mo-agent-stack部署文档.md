# 介绍

mo-agent-stack 包含mo-agent、fluentbit、prometheus-agent、cadvisor等组件，临时部署的话，可以根据需要将`mo.yaml`相关组件的`enabled`字段改为false以关闭某些功能

## 部署

```bash
git clone git@github.com:matrixone-cloud/observability.git
```

```bash
cd ./observability/charts/mo-agent-stack
```

根据需要，在`mo.yaml`下配置采集存储方式，支持：s3存储桶、minio、内表（将支持），比如下方写到s3需要指定存储桶

```yaml
fs:
      name: ETL
      # [MEM|DISK|DISK-ETL|S3|MINIO]
      backend: S3
      dataDir: "mo-data/etl"
      s3:
        endpoint: s3.us-west-2.amazonaws.com
        # test
        # endpoint: http://minio-0.minio.mo-system:9000
        bucket: <YOUR_BUCKET_NAME> 
        keyPrefix: "etl"
```

也可以在mo.yaml下修改采集的配置，fluentbit默认会采集容器日志、系统日志、k8s相关的日志

创建命名空间

```bash
kubectl create ns mo-observability-agent
```

配置aws密钥

```bash
kubectl -n mo-observability-agent create secret generic aws --from-literal=AWS_REGION=us-west-2 --from-literal=AWS_ACCESS_KEY_ID=<xxx>  --from-literal=AWS_SECRET_ACCESS_KEY=<xxx>
```

安装

```bash
helm install mo-agent-stack . -n mo-observability-agent -f mo.yaml
```

卸载

```bash
helm uninstall mo-agent-stack -n mo-observability-agent
```

## grafana上查看

目前日志的查看主要靠mo写sql进行查询，添加数据源在observability.logs下写sql进行查询