### 1. 设置某些node脱离k8s
kind：Node<br>
...<br>
**unschedulable**: true
或者<br>
$kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}'<br>
如果要该node纳入调度集群，则将unschedulable设置false，再次执行kubectl replace 或则kubectrl patch<br>
$kubectl cordon k8s-node-1 可以将该node隔离调度<br>
kubectl uncordon k8s-node-1将该node恢复调度。<br>
### 2. Node扩容
新node节点上安装Docker、kubelet和kube-proxy服务，然后配置kubelet和kube-proxy的启动参数，将Master URL指定为当前kubernetes集群Master的地址，最后启动服务。通过kubelet默认的自动注册机制，将新的Node自动加入到现在的kubernetes集群中。<br>


1.  pause 容器作用是什么？
    每个 pod 里运行着一个特殊的被称之为 pause 的容器，也称根容器，而其他容器则称为业务容器；

- 创建 pause 容器主要是为了为业务容器提供 Linux 命名空间，共享基础：包括 pid、icp、net 等，这些业务容器共享 pause 容器的网络命名空间和 volume 挂载卷，当 pod 被创建时，pod 首先会创建 pause 容器，从而把其他业务容器加入 pause 容器，从而让所有业务容器都在同一个网络命名空间中，这样就可以实现网络共享。这种网络命名空间共享设计确保了同一个 pod 内的容器可以直接通过 localhost 地址互相通信，从而实现高效的内部通信。
- pod 还可以共享存储，在 pod 级别引入数据卷 volume，业务容器都可以挂载这个数据卷从而实现持久化存储。
- pause 容器还负责处理僵尸进程。在传统的 Unix 系统中，当一个子进程结束而其父进程尚未读取其退出状态时，子进程会成为僵尸进程，占用系统资源。pause 容器通过持续监听并清理这些僵尸进程，优化了系统的资源管理。
- 由于 pause 容器始终保持运行状态，它还承担了维护 pod ip 地址的角色。pod 的 ip 地址通常是动态分配的，但只要 pause 容器在运行，就可以维持这个 ip 地址不变，即便 pod 内的其他容器重新启动也不会影响 ip 地址。

**2. pod 的重启策略有哪些？**
pod 的重启策略（RestartPolicy）决定了当容器异常退出或健康检查失败时，kubelet 将如何响应。（注意是 kubelet 重启容器，因为是 kubelet 负责容器的健康检测） 需要注意的是，虽然名为 pod 的重启策略（更规范的说法应该是 pod 中容器重启策略），但实际上是作用于 pod 内的所有容器。所有容器都将遵守这个策略，而不是单独的某个容器。 可以通过 pod.spec.restartPolicy 字段配置重启容器的策略，重启策略如下 3 种配置：

- Always: 当容器终止退出后，总是重启容器，默认策略就是 Always。
- OnFailure: 当容器异常退出，退出状态码非 0 时，才重启容器。
- Never: 当容器终止退出，不管退出状态码是什么，从不重启容器。

**3.pod 的镜像拉取策略有哪几种？**
pod 镜像拉取策略可以通过 imagePullPolicy 字段配置镜像拉取策略，主要有 3 种镜像拉取策略，如下：

- Always: 默认值，总是重新拉取，即每次创建 pod 都会重新从镜像仓库拉取一次镜像。
- IfNotPresent: 镜像在 node 节点宿主机上不存在时才拉取。
- Never: 永远不会主动拉取镜像，仅使用本地镜像，需要你手动拉取镜像到 node 节点，如果本地节点不存在镜像则 pod 启动失败。

**4\. pod 的存活探针有哪几种？**
kubernetes 可以通过存活探针检查容器是否还在运行，可以为 pod 中的每个容器单独定义存活探针，kubelet 将定期执行探针，如果探测失败，将杀死容器，并根据 restartPolicy 策略来决定是否重启容器，kubernetes 提供了 3 种探测容器的存活探针，如下：

```
kubernetes探针（Probes）是一种用于检查健康状况的机制。探针能够帮助kubernetes自动检测和处理容器运行的状态，从而提高应用的可用性和稳定性。kubernetes提供了三种类型的探针：“liveness Probe”、“Readiness Probe”、“Startup Probe”。每种探针都有不同的用途和配置方式。

（1）liveness probe（存活探针）
用途：
    检查容器是否处于健康状态，如果liveness probe检测失败，kubernetes会重启该容器。
典型场景：
    用于检测容器是否进入了无法恢复的错误状态。
（2）readliness probe（就绪探针）
用途：检查容器是否已准备好接收流量，如果readliness probe检测失败，kubernetes会将该容器从service的端点中移除，停止向其发送流量。
典型场景：
    用于确保只有在容器完全初始化并能够处理请求后才会接收流量。
（3）Startup Probe
用途：检查容器应用是否已成功启动。如果startup probe配置成功，kubernetes会停止对liveness probe的检查。如果startup probe检测失败，kubernetes会重启容器。
典型场景：用于需要较长时间启动的应用，确保在应用启动完成前不会被误判为失败。

探针的配置选项

探针可以通过以下几种方式进行配置：
（1）HTTP探针
    - 通过发送HTTP GET请求来检测服务健康。通过容器的 ip、端口、路径发送 http 请求，返回 200-400 范围内的状态码表示成功。
    - 配置参数：“httpGet”（包含“path”和“port”）
（2）TCP探针
    - 通过尝试打开与容器的TCP连接来检测服务健康。与容器的 ip、端口建立 TCP Socket 链接，能建立则说明探测成功，不能建立则说明探测失败。
    - 配置参数：“tcpSocket”（包含“port”）。
（3）命令探针：
    - 通过在容器中运行命令来检测服务健康。在容器内执行 shell 命令，根据命令退出状态码是否为 0 进行判断，0 表示健康，非 0 表示不健康。
    - 配置参数：“exec”（包含“command”）。

探针的配置字段
    - “initiaDelaySeconds”：容器启动后第一次探测的延迟时间（秒）。
    - “periodSeconds”：探测的时间间隔（秒）。
    - “timeoutSeconds”：探测的超时时间（秒）。
    - “successThreshold”：探测成功的最少次数，连续成功多少次才算成功。
    - “failureThreshold”：探测失败的最少次数，连续失败多少次才算失败。
```

**5\. 简单讲一下 pod 创建过程**
情况一、如果面试官问的是使用 kubectl run 命令创建的 pod，可以这样说：
*#注意：kubectl run 在旧版本中创建的是 deployment，但在新的版本中创建的是 pod 则其创建过程不涉及 deployment*
如果是单独的创建一个 pod，则其创建过程是这样的：
![image](https://www.bmabk.com/wp-content/uploads/2023/12/5-1703416224.png)
1.  首先，用户通过 kubectl 或其他 api 客户端工具提交需要创建的 pod 信息给 api-server；
2.  api-server 验证客户端的用户权限信息，验证通过开始处理创建请求生成 pod 对象信息，并将信息存入 etcd，然后返回确认信息给客户端；
3.  api-server 开始反馈 etcd 中 pod 对象的变化，其他组件使用 watch 机制跟踪 api-server 上的变动；
4.  scheduler 发现有新的 pod 对象要创建，开始调用内部算法机制为 pod 分配最佳的主机，并将结果信息更新至 api-server；
5.  node 节点上的 kubelet 通过 watch 机制跟踪 api-server 发现有 pod 调度到本节点，通过 CRI 容器运行时接口调用底层的 docker 启动容器，如果 pod 定义了 pv,此时还会调用 CSI 容器存储接口分配存储，然后还会调用 CNI 容器网络接口给 pod 分配 IP，这样等等一系列的创建 pod 过程，并将创建成功的结果反馈 api-server，然后 kubelet 就会根据 pod 定义的探针持续的对容器进行健康检查探测。
6.  api-server 将收到的 pod 状态信息存入 etcd 中。
    至此，整个 pod 创建完毕。

情况二、如果面试官说的是使用 deployment 来创建 pod，则可以这样回答：

1.  首先，用户使用 kubectl create 命令或者 kubectl apply 命令提交了要创建一个 deployment 资源请求；
2.  api-server 收到创建资源的请求后，会对客户端操作进行身份认证，在客户端的~/.kube 文件夹下，已经设置好了相关的用户认证信息，这样 api-server 会知道是哪个用户请求，并对此用户进行鉴权，当 api-server 确定客户端的请求合法后，就会接受本次操作，并把相关的信息保存到 etcd 中，然后返回确认信息给客户端。（仅返回创建的信息并不是返回是否成功创建的结果）
3.  api-server 开始反馈 etcd 中过程创建的对象的变化，其他组件使用 watch 机制跟踪 api-server 上的变动。
4.  controller-manager 组件会监听 api-server 的信息，controller-manager 是有多个类型的，比如 Deployment Controller, 它的作用就是负责监听 Deployment，此时 Deployment Controller 发现有新的 deployment 要创建，那么它就会去创建一个 ReplicaSet，一个 ReplicaSet 的产生，又被另一个叫做 ReplicaSet Controller 监听到了，紧接着它就会去分析 ReplicaSet 的语义，它了解到是要依照 ReplicaSet 的 template 去创建 pod, 它一看这个 pod 并不存在，那么就新建此 pod，当 pod 刚被创建时，它的 nodeName 属性值为空，代表着此 pod 未被调度。
5.  接着调度器 Scheduler 组件开始介入工作，Scheduler 也是通过 watch 机制跟踪 api-server 上的变动，发现有未调度的 pod，则根据内部算法、节点资源情况，pod 定义的亲和性反亲和性等等，调度器会综合的选出一批候选节点，在候选节点中选择一个最优的节点，然后将 pod 绑定到该节点，将信息反馈给 api-server。
6.  kubelet 组件布署于 Node 之上，它也是通过 watch 机制跟踪 api-server 上的变动，监听到有一个 pod 应该要被调度到自身所在 Node 上来，kubelet 首先判断本地是否存在此 pod，如果不存在，则会进入创建 pod 流程，创建 pod 有分为几种情况，第一种是容器不需要挂载外部存储，则相当于直接 docker run 把容器启动，但不会直接挂载 docker 网络，而是通过 CNI 调用网络插件配置容器网络，比如分配 pod IP 等，如果需要挂载外部存储，则还要调用 CSI 来挂载存储。kubelet 创建完 pod，将信息反馈给 api-server，api-servier 将 pod 信息写入 etcd。
7.  pod 建立成功后，ReplicaSet Controller 会对其持续进行关注，如果 pod 因意外或被我们手动退出，ReplicaSet Controller 会知道，并创建新的 pod，以保持 replicas 数量期望值。

**6\. 简单描述一下 pod 的终止过程（删除pod)**

- 用户向 api-server 发送删除 pod 对象的命令；
- api-server 中的 pod 对象信息会随着时间的推移而更新，在宽限期内（默认 30s），pod 被视为 dead；
- 将 pod 标记为 terminating 状态；
- kubectl 通过 watch 机制监听 api-server，监控到 pod 对象为 terminating 状态了就会启动 pod 关闭过程；
- kube-proxy 更新转发规则，endpoint 控制器监控到 pod 对象的关闭行为时将其从所有匹配到此 endpoint 的 server 资源 endpoint 列表中删除；
- 如果当前 pod 对象定义了 preStop 钩子处理器，则在其被标记为 terminating 后会以同步的方式启动执行；
- pod 对象中的容器进程收到停止信息；
- 宽限期结束后，若 pod 中还存在运行的进程，那么 pod 对象会收到立即终止的信息；
- kubelet 请求 api-server 将此 pod 资源的宽限期设置为 0 从而完成删除操作，此时 pod 对用户已不可见。

**7\. pod 的生命周期有哪几种？**

- Pending（挂起）：API server 已经创建 pod，但是该 pod 还有一个或多个容器的镜像没有创建，包括正在下载镜像的过程；
- Running（运行中）：pod 内所有的容器已经创建，且至少有一个容器处于运行状态、正在启动括正在重启状态；
- Succeed（成功）：pod 内所有容器均已退出，且不会再重启；
- Failed（失败）：pod 内所有容器均已退出，且至少有一个容器为退出失败状态
- Unknown（未知）：某于某种原因 api-server 无法获取该 pod 的状态，可能由于网络通行问题导致；

**8\. pod 状态一般有哪些？**

- ContainerCreating（容器正在创建）：容器正在创建中
- Pending（挂起）：API server 已经创建 pod，但是该 pod 还有一个或多个容器的镜像没有创建，包括正在下载镜像的过程；
- Running（运行中）：pod 内所有的容器已经创建，且至少有一个容器处于运行状态、正在启动括正在重启状态；
- MatchNodeSelector （匹配节点选择器）：pod 正在等待被调度到匹配其 nodeSelector 的节点上，当一个 pod 定义有节点选择器但没有任何节点存在指定的标签时，pod 将处于“MatchNodeSelector”状态。
- ErrImagePull（镜像拉取异常）: 这个错误表示 Kubernetes 无法从指定的镜像仓库拉取镜像。可能的原因有很多，比如网络问题、镜像名称或标签错误、或者没有权限访问这个镜像仓库等。
- ImagePullBackOff（镜像拉取异常）: 这个错误表示 Kubernetes 尝试拉取镜像，但是失败了，然后它回滚了之前的操作。这通常是因为镜像仓库的问题，比如网络问题、镜像不存在、或者没有权限访问这个镜像仓库等。
- Error（pod 异常）：可能是容器运行时异常
- CrashLoopBackOff（崩溃重启） ：pod 正在经历一个无限循环的崩溃和重启过程。
- Succeed（成功）：pod 内所有容器均已退出，且不会再重启；
- Failed（失败）：pod 内所有容器均已退出，且至少有一个容器为退出失败状态
- Unknown（未知）：某于某种原因 api-server 无法获取该 pod 的状态，可能由于网络通行问题导致；

**9.pod 一直处于 pending 状态一般有哪些情况，怎么排查？**
一个 pod 一开始创建的时候，它本身就是会处于 pending 状态，这时可能是正在拉取镜像，正在创建容器的过程。
如果等了一会发现 pod 还一直处于 pending 状态，那么我们可以使用 kubectl describe 命令查看一下 pod 的 Events 详细信息。一般可能会有这么几种情况导致 pod 一直处于 pending 状态：

- 调度器调度失败。Scheduer 调度器无法为 pod 分配一个合适的 node 节点。而这又会有很多种情况，比如：
    - [ ] node 节点处在 cpu、内存压力，导致无节点可调度；
    - [ ] pod 定义了资源请求，没有 node 节点满足资源请求；
    - [ ] node 节点上有污点而 pod 没有定义容忍；
    - [ ] pod 中定义了亲和性或反亲和性而没有节点满足这些亲和性或反亲和性；

以上是调度器调度失败的几种情况。

- pvc、pv 无法动态创建。如果因为 pvc 或 pv 无法动态创建，那么 pod 也会一直处于 pending 状态，比如要使用 StatefulSet 创建 redis 集群，因为粗心大意，定义的 storageClassName 名称写错了，那么会造成无法创建 pvc，这种情况 pod 也会一直处于 pending 状态，或者，即使 pvc 是正常创建了，但是由于某些异常原因导致动态供应存储无法正常创建 pv，那么这种情况 pod 也会一直处于 pending 状态。

**10\. 如何优雅的终止 pod 或者说如何保证 pod 不丢失流量**
应用场景：
在一些重点领域，比如涉及金钱交易的系统，保证 pod 终止时不丢失流量是很重要的，这就涉及到如何保证 pod 优雅的退出的问题。

1.  在开发层面，程序务必在业务代码里处理 SIGTERM 信号。主要逻辑是不接受新的流量进入，继续处理剩余流量，保证所有连接全部断开程序才退出。
2.  在 k8s 层面，Pod 里面可以设置 preStop 构子，preStop 构子的作用是在容器终止之前立即被调用，主要用于优雅关闭应用程序、或者完成一些清理工作等等，这个钩子是同步的，即具有阻塞性的，也就是说它是会阻塞删除容器的操作。举个例子假设是容器运行的是 nginx 进程，则可以设置 preStop 钩子为 nginx -s quit 让 nginx 进程优雅退出。
3.  在一些程序终止时常较长的场景下，可以适当增加 pod 终止宽限期，即 terminationGracePeriodSeconds 参数，默认 pod 终止宽限期是 30s，参数具体设置在 deployment.spec.template.spec.terminationGracePeriodSeconds。当终止终止宽限期到达之后，无论 Pod 是否完成终止，也无论 Pod 是否正在被 preStop 阻塞，k8s 都会发送强制退出信号给 Pod 让其终止。

**11\. 如何创建一个 service 代理外部的服务，或者换句话来说，在 k8s 集群内的应用如何访问外部的服务，如数据库服务，缓存服务等?**
可以通过创建一个没有标签选择器的 service 来代理集群外部的服务。

- 创建 service 时不指定 selector 标签选择器，但需要指定 service 的 port 端口、端口的 name、端口协议等，这样创建出来的 service 因为没有指定标签选择器就不会自动创建 endpoint；
- 手动创建一个与 service 同名的 endpoint，endpoint 中定义外部服务的 ip 和端口，endpoint 的名称一定要与 service 的名称一样，端口协议也要一样，端口的 name 也要与 service 的端口的 name 一样，不然 endpoint 不能与 service 进行关联。

完成以上两步，k8s 会自动将 service 和同名的 endpoint 进行关联，这样，k8s 集群内的应用服务直接访问这个 service 就可以相当于访问外部的服务了。

**23.k8s service有哪些类型？**

ClusterIP：表示service仅供集群内部使用,默认值就是ClusterIP类型
NodePort：表示service可以对外访问应用,会在每个节点上暴露一个端口,这样外部浏览器访问地址为：任意节点的ip：NodePort就能连上service了
LoadBalancer：表示service对外访问应用,这种类型的service是公有云环境下的service,此模式需要外部云厂商的支持,需要有一个公网ip地址
ExternalName：这种类型的service会把集群外部的服务引入集群内部,这样集群内直接访问service就可以间接的使用集群外部服务了

**12\. service、endpoint、kube-proxy 三种的关系是什么？**

- **service**：在 kubernetes 中，service 是一种为一组功能相同的 pod 提供单一不变的接入点的资源。当 service 被建立时，service 的 ip 和端口不会改变，这样外部的客户端（也可以是集群内部的客户端）通过 service 的 ip 和端口来建立链接，这些链接会被路由到提供该服务的任意一个 pod 上。通过这样的方式，客户端不需要知道每个单独提供服务的 pod 地址，这样 pod 就可以在集群中随时被创建或销毁。
- **endpoint**：service 维护一个叫 endpoint 的资源列表，endpoint 资源对象保存着 service 关联的 pod 的 ip 和端口。从表面上看，当 pod 消失，service 会在 endpoint 列表中剔除 pod，当有新的 pod 加入，service 就会将 pod ip 加入 endpoint 列表；但是正在底层的逻辑是，endpoint 的这种自动剔除、添加、更新 pod 的地址其实底层是由 endpoint controller 控制的，endpoint controller 负责监听 service 和对应的 pod 副本的变化，如果监听到 service 被删除，则删除和该 service 同名的 endpoint 对象，如果监听到新的 service 被创建或者修改，则根据该 service 信息获取得相关 pod 列表，然后创建或更新 service 对应的 endpoint 对象，如果监听到 pod 事件，则更新它所对应的 service 的 endpoint 对象。
- **kube-proxy**：kube-proxy 运行在 node 节点上，在 Node 节点上实现 pod 网络代理，维护网络规则和四层负载均衡工作，kube-proxy 会监听 api-server 中从而获取 service 和 endpoint 的变化情况，创建并维护路由规则以提供服务 ip 和负载均衡功能。简单理解此进程是 Service 的透明代理兼负载均衡器，其核心功能是将到某个 Service 的访问请求转发到后端的多个 pod 实例上。

**13\. 标签（Label）及标签选择器（Label Selector)是什么，如何使用？**
标签是键值对类型，标签可以附加到任何资源对象上，主要用于管理对象，查询和筛选。标签常被用于标签选择器的匹配度检查，从而完成资源筛选；一个资源可以定义一个或多个标签在其上面。

标签选择器，标签要与标签选择器结合在一起，标签选择器允许我们选择标记有特定标签的资源对象子集，如 pod，并对这些特定标签的 pod 进行查询，删除等操作。
标签和标签选择器最重要的使用之一在于，在 deployment 中，在 pod 模板中定义 pod 的标签，然后在 deployment 定义标签选择器，这样就通过标签选择器来选择哪些 pod 是受其控制的，service 也是通过标签选择器来关联哪些 pod 最后其服务后端 pod。

**14\. service 是如何与 pod 关联的？**
通过标签选择器。每一个由 deployment 创建的 pod 都带有标签，这样，service 就可以定义标签选择器来关联哪些 pod 是作为其后端了，就是这样，service 就与 pod 关联在一起了。

**15.无头 service 和普通的 service 有什么区别，无头 service 使用场景是什么？**

- [ ] 无头 service 没有 cluster ip，在定义 service 时将 service.spec.ClusterIP：None，就表示创建的是无头 service。
- [ ] 普通的 service 是用于为一组后端 pod 提供请求连接的负载均衡，让客户端能通过固定的 service ip 地址来访问 pod，这类的 pod 是没有状态的，同时 service 还具有负载均衡和服务发现的功能。普通 service 跟我们平时使用的 nginx 反向代理很相识。

**使用场景**：无头 service 一般用于有状态的应用场景，如 Kaka 集群、Redis 集群等，这类 pod 之间需要相互通信相互组成集群，不在需要所谓的 service 负载均衡。
**如**：*有 6 个 redis pod ,它们相互之间要通信并要组成一个 redis 集群，不在需要所谓的 service 负载均衡，这时无头 service 就是派上用场了，无头 service 由于没有 cluster ip，kube-proxy 就不会处理它也就不会对它生成规则负载均衡，无头 service 直接绑定的是 pod 的 ip。无头 service 仍会有标签选择器，有标签选择器就会有 endpoint 资源。*

**16\. deployment 怎么扩容或缩容？**
直接修改 pod 副本数即可，可以通过下面的方式来修改 pod 副本数：

- [ ] 直接修改 yaml 文件的 replicas 字段数值，然后 kubectl apply -f xxx.yaml 来实现更新；
- [ ] 使用 kubectl edit deployment xxx 修改 replicas 来实现在线更新；
- [ ] 使用 kubectl scale --replicas=5 deployment/deployment-nginx 命令来扩容缩容。

**17.deployment 的更新升级策略有哪些？**
deployment 的升级策略主要有两种：

- [ ] Recreate 重建更新：设置spec.strategy.type=Recreate，这种更新策略会杀掉所有正在运行的 pod，然后再重新创建的 pod；
- [ ] rollingUpdate 滚动更新：设置spec.strategy.type=RollingUpdate，这种更新策略，deployment 会以滚动更新的方式来逐个更新 pod，同时通过设置滚动更新的两个参数 maxUnavailable、maxSurge 来控制更新的过程。

```
maxUnavailable：最大不可用数，maxUnavailable用于指定deployment在更新的过程中不可用状态的pod的最大数量，maxUnavailable的值可以是
一个整数值，也可以是pod期望副本的百分比，如25%，计算时向下取整。
maxSurge：最大激增数，maxSurge指定deployment在更新的过程中pod的总数量最大能超过pod副本数多少个，maxSurge的值可以是一个整数
值，也可以是pod期望副本的百分比，如25%，计算时向上取整。
```

**18\. deployment 更新的命令有哪些？**
可以通过三种方式来实现更新 deployment

- 列表项直接修改 yaml 文件的镜像版本，然后 kubectl apply -f xxx.yaml 来实现更新；
- 列表项使用 kubectl edit deployment xxx 实现在线更新；
- 列表项使用 kubectl set image deployment/nginx busybox=busybox nginx=nginx:1.9.1 命令来更新。

**19\. 简述一下 deployment 的更新过程**
deployment 是通过控制 replicaset 来实现，由 replicaset 真正创建 pod 副本，每更新一次 deployment，都会创建新的 replicaset，下面来举例 deployment 的更新过程：
*假设要升级一个 nginx-deployment 的版本镜像为 nginx:1.9，deployment 的定义滚动更新参数如下*

```
replicas: 3
deployment.spec.strategy.type: RollingUpdate
maxUnavailable：25%
maxSurge：25%

通过计算我们得出，3*25%=0.75，maxUnavailable是向下取整，则maxUnavailable=0，maxSurge是向上取整，则maxSurge=1，所以我们得出在整个deployment升级镜像过程中，不管旧的pod和新的pod是如何创建消亡的，pod总数最大不能超过3+maxSurge=4个，最大pod不可用数3-maxUnavailable=3个。

现在具体讲一下deployment的更新升级过程：
使用`kubectl set image deployment/nginx nginx=nginx:1.9 --record` 命令来更新；
1、deployment创建一个新的replaceset，先新增1个新版本pod，此时pod总数为4个，不能再新增了，再新增就超过pod总数4个了；旧=3，新=1，总=4；
2、减少一个旧版本的pod，此时pod总数为3个，这时不能再减少了，再减少就不满足最大pod不可用数3个了；旧=2，新=1，总=3；
3、再新增一个新版本的pod，此时pod总数为4个，不能再新增了；旧=2，新=2，总=4；
4、减少一个旧版本的pod，此时pod总数为3个，这时不能再减少了；旧=1，新=2，总=3；
5、再新增一个新版本的pod，此时pod总数为4个，不能再新增了；旧=1，新=3，总=4；
6、减少一个旧版本的pod，此时pod总数为3个，更新完成，pod都是新版本了；旧=0，新=3，总=3；
```

```
1、用户通过kubectl set image命令或kubectl edit命令直接修改镜像将新的配置应用到集群中,api-server对当前用户操作进行鉴权，鉴权成功后
接收操作请求并返回信息给用户；
2、Deployment控制器检测到配置变化后，开始创建一个新的replicaset，replicaset开始创建新的pod，根据deployment定义的更新策略来执行更新
升级。默认情况下，它采用滚动更新（RollingUpdate）策略。
滚动更新策略有两个主要的参数，maxUnavailable和maxSurge 参数。maxUnavailable 参数定义可以有多少个pod不可用（未就绪），maxSurge则指定了可以比期望副本数多创建多少个pod，通过这两个参数，deployment会来逐步创建新版本pod，并同时删除旧版本pod。
3、在每个新pod被创建之后，kubelet会根据定义的livenessProbe和readinessProbe来检查新pod是否已经启动并准备好接收流量。当新pod通过存活探针并标记为"就绪"时，pod的ip和端口将会被endpoint检查并加入端点列表，此时Service会逐渐将流量从旧pod转移到新pod。
4、一旦所有旧pod都被新pod替换并且新版本的所有pod都已准备就绪，则升级过程结束。
```

## **20\. deployment 的回滚使用什么命令**

在升级 deployment 时 kubectl set image 命令加上 --record 参数可以记录具体的升级历史信息，使用 kubectl rollout history deployment/deployment-nginx 命令来查看指定的 deployment 升级历史记录，如果需要回滚到某个指定的版本，可以使用 kubectl rollout undo deployment/deployment-nginx --to-revision=2 命令来实现。

**21\. 讲一下都有哪些存储卷，作用分别是什么?**

|     |     |     |
| --- | --- | --- |
| 卷   | 作用  | 使用场景 |
| emptyDir | 用于存储临时数据的简单空目录 | 一个pod中的多个容器需要共享彼此的数据 ，emptyDir的数据随着容器的消亡也会销毁 |
| hostPath | 用于将目录从工作节点的文件系统挂载到pod中 | 不常用，缺点是，pod的调度不是固定的，也就是当pod消失后deployment重新创建一个pod，而这pod如果不是被 调度到之前pod的节点，那么该pod就不能访问之前的数据 |
| configMap | 用于将非敏感的数据保存到键值对中，使用时可以使用作为环境变量、命令行参数arg，存储卷被pods挂载使用 | 将应用程序的不敏感配置文件创建为configmap卷，在pod中挂载configmap卷，可是实现热更新 |
| secret | 主要用于存储和管理一些敏感数据，然后通过在 pod 的容器里挂载 Volume 的方式或者环境变量的方式访问到这些 Secret 里保存的信息了，pod会自动解密Secret 的信息 | 将应用程序的账号密码等敏感信息通过secret卷的形式挂载到pod中使用 |
| downwardApi | 主要用于暴露pod元数据，如pod的名字 | pod中的应用程序需要指定pod的name等元数据，就可以通过downwardApi 卷的形式挂载给pod使用 |
| projected | 一种特殊的卷，用于将上面这些卷一次性的挂载给pod使用 | 将上面这些卷一次性的挂载给pod使用 |
| pvc | pvc是存储卷声明 | 通常会创建pvc表示对存储的申请，然后在pod中使用pvc |
| 网络存储卷 | pod挂载网络存储卷，这样就能将数据持久化到后端的存储里 | 常见的网络存储卷有nfs存储、glusterfs 卷、ceph rbd存储卷 |

**21\. k8s后端存储使用的是什么？**

- [ ] 第一种存储方案是，hostPath和local-path-provisioner，先说hostPath：pod中直接使用hostPath卷来挂载数据，然后pod中要节点选择器固定调度到指定的节点，我们一般采用这种方式来实现pod直接挂载服务器数据或者pod日志落盘到服务器磁盘；但是hostPath卷属于静态卷，所以我们还使用了local-path-provisioner来动态供给localPath，local-path-provisioner能够让Kubernetes的本地存储支持动态pv，当使用local-path-provisioner的pod被调度时，scheduler调度器和pv控制器会同时进行控制，然后在pod所在节点上创建对应的本地存储目录，当pod被重新调度后，因为pod所对应的pv存在节点选择器，所以pod仍然能够调度到之前的节点上，从而继续使用或读取之前的数据。
- [ ] 第二中存储方案是glusterfs：我们使用glusterfs作为后端存储，先在服务器上大磁盘单独划分数据分区，创建目录，然后创建一个glusterfs文件系统（glusterfs没有选举一说，可以任意数量扩展），然后在glusterfs文件系统上创建卷，然后在k8s创建存储类，这样就实现了静态供给pv，如果需要动态供给pv，还需要使用heketi软件。有时候我们也会把glusterfs中的卷直接挂载到服务器上使用。
- [ ] 最后一种存储方案是cephfs：ceph官网上推荐在k8s集群中使用rook-ceph，我们使用的就是rook-ceph，rook-ceph我们使用的helm安装的，创建完成ceph集群之后再创建cephfs,然后创建存储类进行动态pv供给。

**22\. 一个用户请求流量是如何进入k8s集群内部的？**
以一个内网的k8s集群为例：
1、用户访问域名，域名必要对应一个服务器ip地址，此时电脑开始解析域名，解析的流程可能是先检查浏览器是否缓存有这个域名的解析记录、检查window的host文件、最后是请求windows网络配置的dns服务器；
2、域名被解析到内网LB负载均衡服务器，LB负载均衡服务器上使用nginx定义了一组后端负载服务器ip端口，而这组后端服务器其实就是k8s的节点；
3、这组k8s节点是ingress-nginx-controller的暴露的端口，所以此时流量交给ingress-nginx-controller处理；
4、k8s上定义了一组ingress规则，规则里定义了对应的后端service，当用户流量来到ingress后会进行规则匹配并将交给后端service处理；
5、service会将流量分发给对应的endpoint，而endpoint对应这一组pod ip端口，所以此时，用户流量已经交给了pod中的容器处理了。
上面就是用户请求流量进入k8s集群内部的大致流程。

23. daemonset、deployment、replication之间有什么区别？

```
（1）daemonset：确保每一个节点都运行pod的一个副本，适用于守护进程。
（2）deployment：用于无状态应用的部署和管理，支持滚动更新和回滚。
（3）ReplicaSet：用于确保指定数量的pod副本运行，通常由Deployment管理。
（4）statefulSet：用于有状态应用的部署和管理，确保pod的稳定性、持久性和顺序。
```

24. **k8s scheduler的作用是什么？**

```
scheduler 的主要作用是将新创建的pod分配到合适的节点上。scheduler决定每个pod应该运行到哪个节点上，以满足资源需求、策略约束和其它调度的要求。它的主要任务包括：
 - 资源分配：根据pod的资源需求（如CPU和内存），选择满足条件的节点。
 - 负载均衡：将pod分布都不同的节点上，避免资源过度集中，保持集群的负载均衡。
 - 策略约束：遵循各种调度策略和约束条件，如节点亲和性/反亲和性、pod亲和性/反亲和性、污点和容忍度等。
 - 性能优化：选择最优的节点以提升集群性能和资源利用率。

k8s scheduler 的实现原理

scheduler的实现原理主要包括以下几个步骤：
（1）过滤节点
    - 首先，scheduler会筛选出一组候选节点，这些节点能够满足pod的基本要求。
    - 过滤条件节点的资源情况（如cpu和内存）、节点标签、污点和容忍度、pod亲和性和反亲和性等。
（2）打分节点
    - 对通过过滤的候选节点进行打分，评估每个节点的优势。
    - 打分根据多个调度策略进行计算，这些策略可以包括资源利用率、节点间均衡、节点亲和性等。
（3）选择节点
    - 根据打分结果选择得分最高的节点，将pod调度到该节点上。
    - 如果多个节点得分相同，scheduler会随机选择一个节点。
（4）绑定节点
    - 最后，scheduler将pod绑定到选定的节点上。
    - 通过向API Server发出绑定请求来实现这一操作。
```

**25\. metric-service-有什么作用**

```
Metrics Server 是一个集群范围内的资源数据集和工具，同样的，metrics-server也只是显示数据，并不提供数据存储服务，主要关注的是资源度量API的实现，如CPU、文件描述符、内存、请求延时等指标，metric-server收集数据给k8s集群内使用，如：kubectl，hpa，secheduler等

metrics-server从kubelet收集资源指标，并通过Metrics API在apiserver中公开它们，以提供Horizontal Pod Autoscaler（HPA）和vertical pod Autoscaler（VPA）使用。Metricas API也可以通过访问kubectl top，从而更容易调试自动缩放管道。

Metrics server不适用于非自动缩放目的。例如，不要使用它来将指标转发给监控方案，或作为监控解放方来指标的来源。在这种情况下，请直接从kubelet/metrics/resource端点收集指标。

Metrics Server提供：
    - 适用于大多数集群的单一部署；
    - 快速自动缩放，每15秒收集一次指标；
    - 资源效率，集群中每个节点使用1 mili的cpu和2MB的内存
    - 可扩展支持多达5000个节点集群

```

26. kubernetes中RBAC是什么？有什么优势？

```
RBAC 是基于角色的访问控制，是一种基于个人用户的角色来管理对计算机或网络资源的访问的方法。
相对于其它授权模式，RBAC具有如下的优势：
- 对集群中的资源和非资源权限均有完整的覆盖；
- 整个RBAC完全由几个API对象完成，同其它API对象一样，可以用kubectl或API进行操作；
- 可以在运行时进行调整，无须重新启动API Server。
```

参考：

https://blog.csdn.net/MssGuo/article/details/125267817#docker_4