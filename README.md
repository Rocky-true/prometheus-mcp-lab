# prometheus-mcp-lab

给 Prometheus MCP 教学实验用的最小监控环境，分两套部署方式，按手上环境二选一：

- `docker/`：单机 Docker Compose，Prometheus + node-exporter + Grafana
- `k8s/`：3 台节点的 K8s 集群，Prometheus + node-exporter + kube-state-metrics + Grafana

只保留了教学要用的采集和看板：Prometheus 裸部署不依赖 Operator，K8s 版用 headless Service + `kubernetes_sd_configs(role=endpoints)` 做服务发现，Grafana 用 provisioning 自动加载数据源和看板。没有 SNMP / blackbox / PVE / Loki / Alertmanager / 飞书 webhook，也没有任何真实密钥、内网 IP 或私有仓库配置。

## 架构

Docker 版就三个容器：

```
Grafana :3000 ──▶ Prometheus :9090 ──▶ node-exporter :9100（容器内）
```

K8s 版跑在 3 台节点上：

```
Grafana (Deployment) ──▶ Prometheus (Deployment, PVC 10Gi)
                              │  kubernetes_sd_configs(role=endpoints)
                              ├──▶ node-exporter (DaemonSet, 3 Pod, hostPort 9121)
                              └──▶ kube-state-metrics (Deployment, 1 Pod, :8080)
```

告警规则只保留基础项：Docker 版 4 条，K8s 版 7 条。不接 Alertmanager 和通知渠道，告警在 Prometheus 的 Alerts 页和 `/api/v1/alerts` 看，MCP 的 `prometheus_get_alerts` 也是读这个接口。

资源按 3 台 2C4G 节点估算：Prometheus 申请 100m/256Mi（上限 500m/1Gi），KSM 50m/128Mi（上限 300m/256Mi），node-exporter 每节点 20m/32Mi（上限 100m/128Mi），Grafana 50m/128Mi（上限 300m/512Mi）；Prometheus 数据盘 10Gi。

## 目录

```
prometheus-mcp-lab/
├── docker/
│   ├── docker-compose.yaml
│   ├── prometheus/
│   │   ├── prometheus.yml
│   │   └── rules/lab.rules.yml
│   └── grafana/
│       ├── provisioning/
│       │   ├── datasources/prometheus.yml
│       │   └── dashboards/dashboards.yml
│       └── dashboards/node-overview.json
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-prometheus-rbac.yaml
│   ├── 02-node-exporter.yaml
│   ├── 03-kube-state-metrics.yaml
│   ├── 04-prometheus.yaml
│   └── 05-grafana.yaml
├── LICENSE
└── README.md
```

## 部署前准备

- 一台 Linux 服务器（Docker 版），或者一个 3 节点的 K8s 集群（K8s 版，kubeadm / k3s / ACK 都行）
- Docker 版：Docker + Docker Compose；建议 Linux，Windows / macOS 的 Docker Desktop 挂载 `/proc`、`/sys` 后 node-exporter 指标会不太准
- K8s 版：`kubectl` 有 cluster-admin 权限（KSM 的 ClusterRole 需要），集群有默认 StorageClass，节点能拉到下面 4 个镜像：

```
prom/prometheus:v2.55.1
prom/node-exporter:v1.8.2
registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.13.0
grafana/grafana:11.3.0
```

节点拉不到镜像时，先同步到自己的镜像仓库，再把 `k8s/` 里对应的 `image:` 改掉。所有镜像都固定了版本，拉取策略是 `IfNotPresent`，不跟 `latest`。

## 方式一：Docker 单机部署

### 拉代码

```bash
git clone https://github.com/Rocky-true/prometheus-mcp-lab.git
cd prometheus-mcp-lab/docker
```

后面更新代码也是在这个目录：

```bash
cd prometheus-mcp-lab
git pull
cd docker
docker compose up -d
```

### 起服务

```bash
docker compose up -d
docker compose ps
```

访问：

- Prometheus：`http://<服务器IP>:9090`
- Grafana：`http://<服务器IP>:3000`，账号 `admin` / `admin`
- 看板在 Grafana 左侧 `实验监控` 目录下，名字是「节点监控（Docker 实验环境）」

### 开端口

- 安全组入方向放行 TCP `9090` 和 `3000`，来源尽量填自己的 IP 或办公网网段
- `9100` 是 node-exporter 的容器内端口，没有映射到宿主机，不需要放行

### 试一下

```bash
curl -sG 'http://127.0.0.1:9090/api/v1/query' --data-urlencode 'query=up'
```

期望看到 `prometheus` 和 `node` 两个 job 都是 `1`。也可以打开 Prometheus 的 Targets 页面确认。

课堂演练：

- **TargetDown**：`docker compose stop node-exporter`，等 1 分钟，Prometheus 的 Alerts 页会出现 `TargetDown`，`prometheus_get_alerts` 也能查到；再 `docker compose start node-exporter` 恢复
- **CPU / 内存告警**：宿主机上跑压测，比如 `stress-ng --cpu 4 --timeout 3m`；超过 80% 持续 2 分钟触发 `HostHighCPU`
- **查指标**：在 Prometheus 里试 `node_memory_MemAvailable_bytes`、`100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`

### 停止和重置

```bash
docker compose down          # 停服务，保留数据卷
docker compose down -v       # 连数据卷一起删，回到初始状态
```

> 踩坑：Docker 版默认把 Grafana 密码写在 compose 里（`admin`），只适合内网实验；要放到别人能访问的环境，先改 `GF_SECURITY_ADMIN_PASSWORD`，已有 `grafana-data` 卷时改环境变量不会生效，用 `docker compose exec grafana grafana cli admin reset-admin-password '新密码'`。

## 方式二：K8s 3 节点部署

### 前置检查

```bash
kubectl get nodes -o wide
kubectl get sc                         # 需要有默认 StorageClass；没有的话改 04 里的 PVC 为 emptyDir
kubectl auth can-i create clusterroles # KSM 的 ClusterRole 需要 cluster-admin
```

### 拉代码

```bash
git clone https://github.com/Rocky-true/prometheus-mcp-lab.git
cd prometheus-mcp-lab
```

### 部署

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-prometheus-rbac.yaml
kubectl apply -f k8s/02-node-exporter.yaml
kubectl apply -f k8s/03-kube-state-metrics.yaml
kubectl apply -f k8s/04-prometheus.yaml
kubectl apply -f k8s/05-grafana.yaml
```

也可以直接 `kubectl apply -f k8s/`，文件名已经按顺序编号；`03` 里的 ClusterRole / ClusterRoleBinding 是集群级资源，需要管理员权限。

看 Pod 是否都起来：

```bash
kubectl -n monitoring get pods -o wide
kubectl -n monitoring get svc
kubectl -n monitoring get pvc
```

期望：`node-exporter-*` 3 个（每个节点一个，`hostNetwork`）、`kube-state-metrics-*` 1 个、`prometheus-*` 1 个、`grafana-*` 1 个。

### 访问 Prometheus 和 Grafana

默认都是 ClusterIP，用端口转发最省事，不用改安全组：

```bash
# 终端 1
kubectl -n monitoring port-forward svc/prometheus 9090:9090 --address 0.0.0.0

# 终端 2
kubectl -n monitoring port-forward svc/grafana 3000:3000 --address 0.0.0.0
```

然后浏览器访问 `http://<节点IP>:9090` 和 `http://<节点IP>:3000`（`admin` / `admin`）。只想本机看就把 `--address 0.0.0.0` 去掉。

### 试一下

```bash
curl -sG 'http://127.0.0.1:9090/api/v1/query' --data-urlencode 'query=count by(job)(up)'
```

期望：`k8s-node=3`、`k8s-ksm=1`、`prometheus=1`。Grafana 里看板是「K8s 实验集群监控（3 节点）」。

> 踩坑：
>
> - `k8s-node` / `k8s-ksm` 抓到 0 个 target，先查 Service 的 label：`kubectl -n monitoring get svc --show-labels`，必须带 `monitoring=prom-lab` 和 `k8s-exporter=node|ksm`，否则 Prometheus 的 `role: endpoints` 会全部过滤掉
> - node-exporter 端口用 `9121` 不是 `9100`，避开部分集群里其他监控组件占用的 9100；改端口要同时改 args、ports、Service 端口，relabel 里的端口名 `metrics` 不用动
> - `node-exporter` 是 `hostNetwork` + `hostPort 9121`，3 个节点都要保证 9121 没被占；有污点的节点靠 `tolerations: Exists` 才能落下去
> - KSM 的 `ClusterRole` / `ClusterRoleBinding` 没权限 apply 时，Pod 会一直刷 `Forbidden`，用管理员账号单独 apply `03-kube-state-metrics.yaml`
> - PVC 一直 `Pending`，通常是集群没有默认 StorageClass；`kubectl get sc` 确认，或者把 `04-prometheus.yaml` 里 `prometheus-lab-data` 改成 `emptyDir: {}`（实验环境重启丢历史数据可以接受）
> - 抓不到 `kube_*` 指标先看 `kubectl -n monitoring logs deploy/kube-state-metrics --tail=50`，再看 Prometheus 日志里有没有 `forbidden`
> - Grafana 默认密码是 `admin/admin`，长期暴露前把 `05-grafana.yaml` 里的 `GF_SECURITY_ADMIN_PASSWORD` 换掉或改成 Secret

### 清理

```bash
kubectl delete -f k8s/
```

注意 `00-namespace.yaml` 也会一起删掉 `monitoring` 命名空间；如果这个命名空间里还有别的东西，就按文件逐个删 `02`~`05` 和 `01`，最后再决定要不要删命名空间。

## 接 Trae / MCP

这套环境只负责 Prometheus + Grafana，MCP 服务用 `prometheus-query-mcp` 那套，单独起。把 `PROMETHEUS_URL` 指到实验环境的 Prometheus：

- Docker 版：MCP 和实验环境在同一台机器上，`PROMETHEUS_URL=http://<服务器IP>:9090`；MCP 也跑容器就用 `http://172.17.0.1:9090`
- K8s 版：先 `kubectl -n monitoring port-forward svc/prometheus 9090:9090 --address 0.0.0.0`，然后 MCP 填 `PROMETHEUS_URL=http://<节点IP>:9090`

Trae 的 `mcp.json` 还是指向 MCP 服务：

```json
{
  "mcpServers": {
    "prometheus": {
      "type": "http",
      "url": "http://<MCP地址>:8080/mcp"
    }
  }
}
```

在 Trae 里可以拿这几个问题试：

```
看看现在有哪些告警在 firing
查一下 up 指标，看哪些 target 掉了
看看 3 台节点的 CPU 使用率
```

## 注意事项

- 这是教学实验环境，Grafana 默认账号密码是 `admin/admin`，也没有给 Prometheus 加鉴权；不要直接暴露到公网
- 告警规则没有接 Alertmanager 和通知渠道，只在 Prometheus 里展示
- K8s 版只抓 node-exporter 和 KSM，没有装 cAdvisor，所以容器级 CPU / 内存指标不在看板里；要看容器指标再按需加 cAdvisor
- Grafana 看板是精简版，现网那种几十个面板的大盘需要自己导入，没装 cAdvisor 时容器相关面板会没数据
- Docker 版的 node-exporter 挂了宿主机 `/proc`、`/sys`、`/`，在 Windows / macOS 的 Docker Desktop 上只能看个大概
- `.env` 和密钥都没有，仓库里也不应该出现真实 webhook、账号密码、内网 IP

## 常见问题

- `docker compose up` 起不来：先看 `docker compose ps` 和 `docker compose logs prometheus`，常见是 9090 / 3000 被本机其他服务占了
- Prometheus 里 `node` target down：确认 `docker compose ps` 里 `node-exporter` 是 Up；Linux 下才挂得到宿主机 `/proc`
- Grafana 面板是空的：确认 Grafana 数据源 `Prometheus` 地址是 `http://prometheus:9090`（compose）或 `http://prometheus:9090`（K8s Service），再确认 Prometheus 里 `up` 有数据
- K8s 里 `k8s-node` / `k8s-ksm` 为 0：按上面的「踩坑」先查 Service label，再查 RBAC 和日志
- `kubectl apply` 报 `clusterroles is forbidden`：KSM 的 RBAC 需要 cluster-admin，换管理员账号 apply `03-kube-state-metrics.yaml`
- Grafana Pod 起不来：看 `kubectl -n monitoring describe pod -l app=grafana`，常见是镜像拉不到或配置卷挂载问题
- 改完配置不生效：Prometheus 支持 `--web.enable-lifecycle`，可以 `kubectl -n monitoring exec deploy/prometheus -- wget -qO- --post-data='' http://localhost:9090/-/reload`；改了 ConfigMap 需要先 `kubectl apply -f` 再 reload，或者直接 rollout restart

## License

MIT
