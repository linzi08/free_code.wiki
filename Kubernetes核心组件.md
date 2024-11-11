# 宏观概述
![image](https://www.ljh.cool/wp-content/uploads/2024/01/image-261.png)

**Kubernetes 主要由以下几个核心组件组成，首先要有个宏观概念:**
- API Server（API 服务器）： API 服务器是 Kubernetes 集群控制平面的前端，处理来自用户和其它组件的 API 请求，验证请求并将配置数据持久化。
- kubelet： kubelet 是运行在每个节点上的代理，它负责与 Master 节点通信，确保节点上运行的容器处于预期状态。
- kube-proxy： kube-proxy 负责维护节点上的网络规则，以及为服务提供负载均衡和代理服务发现功能，以确保服务之间的网络通信。
- etcd： etcd 是一个分布式键值存储系统，用于保存集群的配置数据、状态和元数据。它是 Kubernetes 控制平面中的重要组件之一。
- Scheduler（调度器）： Scheduler 负责资源的调度，按照预定的调度策略将 Pod 调度到相应的机器上；
- Controller Manager（控制器管理器）： 控制器管理器包含多个控制器，用于监控集群状态的变化，并根据所需的状态进行调整。负责维护集群的状态，比如故障检测、自动扩展、滚动更新等；

Kubernetes 多组件之间的通信原理为:
1. API Server 负责 etcd 存储的所有操作，且只有 API Server 才直接操作 etcd 集群

2. API Server 对内（集群中的其他组件）和对外（用户）提供统一的 REST API，其他组件均通过 API Server 进行通信

- Controller Manager、Scheduler、Kube-proxy 和 Kubelet 等均通过 API Server watch API 监测资源变化情况，并对资源作相应的操作
- 所有需要更新资源状态的操作均通过 API Server 的 REST API 进行
3. API Server 也会直接调用 Kubelet API（如 logs, exec, attach 等），默认不校验 Kubelet 证书，但可以通过 --kubelet-certificate-authority 开启（而 GKE 通过 SSH 隧道保护它们之间的通信）