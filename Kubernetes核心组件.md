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

**典型的创建 Pod 的流程为**
![image](https://www.ljh.cool/wp-content/uploads/2024/01/image-262.png)
```
用户通过 REST API 创建一个 Pod
API Server 将 Pod 对象的信息存入 Etcd；
Pod 的创建会生成事件，返回给 API Server；

Controller 监听到事件；
Pod 如果需要要挂载盘，Controller 会检查是否有满足条件的 PV；
若满足条件的 PV，Controller 会绑定 Pod 和 PV，将绑定关系告知 API Server；
API Server 将绑定信息写入 Etcd；
生成 Pod Update 事件；

Scheduler 监听到 Pod Update 事件；
Scheduler 会为 Pod 选择 Node；
如有满足条件的 Node，Scheduler 会绑定 Pod 和 Node，并将绑定关系告知 API Server；
API Server 将绑定信息写入 Etcd；

生成 Pod Update 事件；
Kubelet 监听到 Pod Update 事件，创建 Pod；
Kubelet 告知 CRI(容器运行时接口) 下载镜像，CRI调用ImageService下载镜像；
Kubelet 告知 CRI 运行容器，CRI调用RuntimeService启动容器；
Kubelet 告知 Volume Manager，调用CSI，将盘挂载到 Node 同时挂载到 Pod；

CRI 调用 CNI(容器网络接口) 配置容器网络；
```

**端口号**
![image](https://www.ljh.cool/wp-content/uploads/2024/01/image-263.png)

# **各组件详解：**

## **kube-apiserver**

kube-apiserver 是 Kubernetes 控制平面的前端，扮演着用户和其它组件与集群交互的入口。它处理来自客户端、命令行工具和控制器的 API 请求，执行验证、授权和数据持久化，将集群的配置状态存储在 etcd 中。

kube-apiserver 的功能和稳定性对于整个集群的可靠性至关重要。

功能和作用：
- API 前端：kube-apiserver 为 Kubernetes 集群提供了一个统一的 API 入口，允许用户、命令行工具和各种组件通过 RESTful API 与集群进行交互。这包括创建、更新和删除资源对象，如 Pod、Service、Deployment 等。
- 认证和授权：kube-apiserver 负责验证请求的身份，确保只有经过身份验证的用户和组件才能访问 API。此外，它也负责授权，根据用户的权限来决定是否允许请求对资源的操作。
- 数据持久化： 集群的配置数据和状态信息存储在 etcd 中，而 kube-apiserver 负责与 etcd 进行通信，将配置数据持久化到 etcd 中，以及从 etcd 中读取数据。
- 资源管理：kube-apiserver 负责监控资源的状态和变化，并在资源状态发生变化时，通知控制器和其他组件进行相应的操作。这有助于保持集群中各个资源的一致性和期望状态。
- 扩展性和自定义：kube-apiserver 支持多版本 API，允许用户自定义资源类型和自定义控制器，以满足特定的业务需求。

## **etcd**

etcd 是 Kubernetes 的分布式键值存储系统，被用于保存集群的配置数据、状态和元数据。作为 Kubernetes 控制平面的持久化存储，etcd 的可靠性和一致性对整个集群的稳定运行至关重要。

etcd 的主要特点包括：
- 一致性： etcd 确保数据存储的强一致性。它使用 Raft 共识算法，使集群中的多个节点能够就数据的状态达成一致。
- 分布式： etcd 被设计用于在多个节点构成的集群中运行。这确保了冗余性和容错性。
- 键值存储： etcd 提供了简单的键值数据模型，您可以使用键存储和检索数据。值可以是字符串、二进制数据，甚至是序列化的数据结构，如 JSON。
- 观察机制： etcd 支持观察机制，允许应用程序在特定键被修改时接收通知。这对于构建对配置或其他关键数据的更改做出反应的应用程序非常有用。
- HTTP/gRPC API： etcd 提供了 HTTP 和 gRPC API，从而方便您使用不同的编程语言和平台与集群交互。
- 配置管理： etcd 经常用于存储分布式应用的配置数据。这使得跨多个应用程序实例更新配置设置变得更加容易。
- 服务发现： etcd 可用于服务发现，允许应用程序动态地发现分布式系统中的服务位置。
- 领导者选举： etcd 的 Raft 共识算法也可以用于领导者选举场景，其中分布式系统需要选择一个协调的领导者节点。
- 安全性： etcd 支持认证和传输加密，以确保集群内的通信安全性。

## **kube-scheduler**

kube-scheduler 是 Kubernetes 集群中的一个核心组件，负责在集群中选择合适的节点（Node）来运行新创建的 Pod。它根据一系列的策略和条件，将 Pod 分配到最合适的节点上，以实现负载均衡和资源利用最优化。

以下是 kube-scheduler 的主要工作原理和特点：
- 节点选择策略：kube-scheduler 根据一组可配置的节点选择策略来决定将 Pod 分配到哪个节点。这些策略可以根据资源需求、亲和性（Affinity）、反亲和性（Anti-Affinity）、节点污点（Taints）等因素进行设置。
- 资源利用优化：kube-scheduler 会考虑集群中每个节点的资源利用情况，以确保新的 Pod 被分配到资源充足的节点上，从而避免资源浪费和过度拥塞。
- 亲和性和反亲和性：kube-scheduler 可以配置 Pod 对某些节点的亲和性或反亲和性。这意味着 Pod 可以被分配到满足指定标签的节点上，或者避免分配到具有特定标签的节点上。
- 节点污点和容忍度： 节点可以设置污点，表示它们有某些限制条件，如特定的硬件或软件。Pod 可以通过容忍度设置来表示它们可以容忍的节点污点，这样 kube-scheduler 就会将 Pod 分配到与其容忍度匹配的节点上。
- 插件扩展：kube-scheduler 允许用户通过插件来定制节点选择过程。这使得用户可以根据自己的需求添加自定义的调度策略。
- 可扩展性：kube-scheduler 支持同时运行多个调度器实例，每个实例可以具有不同的配置和策略。这种架构可以根据需求进行横向扩展，以处理更大规模的集群。
- 调度延迟： 由于调度器需要考虑多种因素来做出决策，因此在创建新 Pod 时可能会出现一定的调度延迟。这取决于集群的负载、调度策略和其他因素。

## **kube-controller-manager**

kube-controller-manager 是 Kubernetes 集群中的一个核心组件，它负责管理各种控制器，监控集群状态，以及确保集群中的实际状态与期望状态保持一致。这些控制器负责自动化集群中的各种任务和功能，例如副本控制、节点管理、服务和端点等。

以下是 kube-controller-manager 的一些主要功能和控制器示例：
- Replication Controller 控制器： 负责管理Pod副本数，确保在集群中始终有指定数量的Pod实例在运行。如果Pod数目少于期望的数量，Replication Controller 将创建新的 Pod 副本。
- Deployment 控制器： 基于声明式配置，管理 Pod 的部署和更新。它可以创建和管理多个版本的应用程序，支持滚动更新和回滚。
- Node Controller 控制器： 负责监控节点的状态，并确保集群中的节点数目保持在所需的范围内。如果节点离线或不可用，Node Controller 将采取措施进行调整。
- Service Controller 控制器： 确保 Service 对象中定义的网络终结点与底层 Pod 的变化保持一致。它通过更新底层的 Endpoints 对象来实现。
- Namespace Controller 控制器： 确保 Namespace 的创建和删除符合预期，并在命名空间被删除时清理相关资源。
- Persistent Volume Controller 控制器： 监控 Persistent Volume 和 Persistent Volume Claim 的状态，确保正确的存储资源分配。
- Job Controller 控制器： 用于管理一次性任务，确保任务的成功执行。它可以处理任务的重试和失败。
- DaemonSet 控制器： 确保每个节点上都运行有一个 Pod 的副本，适用于在每个节点上运行特定任务的场景。

## **kubelet**

kubelet 是 Kubernetes 集群中的一个重要组件，运行在每个节点上，负责管理该节点上的容器和Pod。它与控制平面（如 API Server 和 kube-controller-manager）通信，确保节点上的容器与期望的状态保持一致。

以下是 kubelet 的一些主要功能和工作原理：
- Pod 管理：kubelet 负责管理节点上的 Pod。它根据从 API Server 获取的 Pod 定义（PodSpec）来创建、启动、停止和删除容器。
- 容器生命周期管理：kubelet 负责监控容器的运行状态，并在需要时重新启动失败的容器。它还会处理容器的存储卷挂载、网络设置等操作。
- 资源管理：kubelet 监控节点上的资源利用情况，确保不超出节点的资源限制。它可以根据资源请求和限制设置合适的 QoS 类别，并调整 Pod 资源分配。
- 健康检查和探针：kubelet 通过周期性的健康检查和探针来监控容器的健康状态。如果容器不健康，kubelet 将采取相应的措施，如重新启动容器或从服务中移除。
- Pod 事件和状态报告：kubelet 会将节点上发生的事件和状态信息报告给集群的 API Server，以便控制平面能够跟踪每个节点和 Pod 的状态。
- 与控制平面通信：kubelet 与 API Server 和 kube-controller-manager 进行通信，以获取 Pod 定义、报告状态，以及接收指令来启动或停止容器。
- Pod 生命周期钩子：kubelet 支持在容器生命周期各个阶段执行用户定义的钩子，如容器创建前后、停止前后等。
- 资源配额和限制：kubelet 根据 Pod 的资源请求和限制来监视和限制容器的资源使用。
- 镜像管理：kubelet 从指定的容器镜像仓库中下载镜像，以供启动容器。