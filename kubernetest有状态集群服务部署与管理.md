在 K8S 运行的服务，从简单到复杂可以分成三类：**无状态服务、普通有状态服务和有状态集群服务**。下面分别来看 K8S 是如何运行这三类服务的。
- **无状态服务**，K8S 使用 RC（或更新的 Replica Set）来保证一个服务的实例数量，如果说某个 Pod 实例由于某种原因 Crash 了，RC 会立刻用这个 Pod 的模版新启一个 Pod 来替代它，由于是无状态的服务，新启的 Pod 与原来健康状态下的 Pod 一模一样。在 Pod 被重建后它的IP地址可能发生变化，为了对外提供一个稳定的访问接口，K8S 引入了 Service 的概念。一个 Service 后面可以挂多个 Pod，实现服务的高可用。
- **普通有状态服务**，和无状态服务相比，它多了状态保存的需求。Kubernetes 提供了以 Volume 和 Persistent Volume 为基础的存储系统，可以实现服务的状态保存。
- **有状态集群服务**，与普通有状态服务相比，它多了集群管理的需求。K8S 为此开发了一套以 Pet Set 为核心的全新特性，方便了有状态集群服务在 K8S 上的部署和管理。具体来说是通过 Init Container 来做集群的初始化工作，用 Headless Service 来维持集群成员的稳定关系，用动态存储供给来方便集群扩容，最后用Pet Set来综合管理整个集群。

**要运行有状态集群服务要解决的问题有两个，一个是状态保存，另一个是集群管理**。 我们先来看如何解决第一个问题：状态保存。Kubernetes 有一套以Volume插件为基础的存储系统，通过这套存储系统可以实现应用和服务的状态保存。

K8S 的存储系统从基础到高级又大致分为三个层次：普通 Volume，Persistent Volume 和动态存储供应。

## **1. 普通 Volume**
- [ ] 最简单的普通 Volume 是单节点 Volume。它和 Docker 的存储卷类似，使用的是 Pod 所在 K8S 节点的本地目录。
- [ ] 第二种类型是跨节点存储卷，这种存储卷不和某个具体的 K8S 节点绑定，而是独立于 K8S节点存在的，整个存储集群和 K8S 集群是两个集群，相互独立。
- [ ] 跨节点的存储卷在 Kubernetes 上用的比较多，如果已有的存储不能满足要求，还可以开发自己的 Volume 插件，只需要实现 Volume.go 里定义的接口。如果你是一个存储厂商，想要自己的存储支持 Kubernetes 上运行的容器，就可以去开发一个自己的 Volume 插件。

## **2. persistent volume**
它和普通 Volume 的区别是什么呢？

普通 Volume 和使用它的 Pod 之间是一种静态绑定关系，在定义 Pod 的文件里，同时定义了它使用的 Volume。Volume 是 Pod 的附属品，我们无法单独创建一个 Volume，因为它不是一个独立的 K8S 资源对象。

而 Persistent Volume 简称 PV 是一个 K8S 资源对象，所以我们可以单独创建一个 PV。它不和 Pod 直接发生关系，而是通过 Persistent Volume Claim，简称 PVC 来实现动态绑定。Pod 定义里指定的是 PVC，然后 PVC 会根据 Pod 的要求去自动绑定合适的 PV 给 Pod 使用。

PV 的访问模式有三种：
```
第一种，ReadWriteOnce：是最基本的方式，可读可写，但只支持被单个 Pod 挂载。

第二种，ReadOnlyMany：可以以只读的方式被多个 Pod 挂载。

第三种，ReadWriteMany：这种存储可以以读写的方式被多个 Pod 共享。不是每一种存储都支持这三种方式，像共享方式，目前支持的还比较少，比较常用的是 NFS。在 PVC 绑定 PV 时通常根据两个条件来绑定，一个是存储的大小，另一个就是访问模式。
```
刚才提到说 PV 与普通 Volume 的区别是动态绑定，我们来看一下这个过程是怎样的。
![image](http://mmbiz.qpic.cn/mmbiz_png/5icZkHQug278T9bfVQqjggWr9wI8mu2FnPgPwA7ZDGzFdfhvmWVaKPbVV1ur5mPicvLo0yavBMaUib3LlCxDR2Luw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)
这是 PV 的生命周期，首先是 Provision，即创建 PV，这里创建 PV 有两种方式，静态和动态。所谓静态，是管理员手动创建一堆 PV，组成一个 PV 池，供 PVC 来绑定。动态方式是通过一个叫 Storage Class 的对象由存储系统根据 PVC 的要求自动创建。

一个 PV 创建完后状态会变成 Available，等待被 PVC 绑定。

一旦被 PVC 邦定，PV 的状态会变成 Bound，就可以被定义了相应 PVC 的 Pod 使用。

Pod 使用完后会释放 PV，PV 的状态变成 Released。

变成 Released 的 PV 会根据定义的回收策略做相应的回收工作。有三种回收策略，Retain、Delete 和 Recycle。Retain就是保留现场，K8S 什么也不做，等待用户手动去处理 PV 里的数据，处理完后，再手动删除 PV。Delete 策略，K8S 会自动删除该 PV 及里面的数据。Recycle 方式，K8S 会将 PV 里的数据删除，然后把 PV 的状态变成 Available，又可以被新的 PVC 绑定使用。

在实际使用场景里，PV 的创建和使用通常不是同一个人。这里有一个典型的应用场景：管理员创建一个 PV 池，开发人员创建 Pod 和 PVC，PVC 里定义了Pod所需存储的大小和访问模式，然后 PVC 会到 PV 池里自动匹配最合适的 PV 给 Pod 使用。

前面在介绍 PV 的生命周期时，提到 PV 的供给有两种方式，静态和动态。其中动态方式是通过 StorageClass 来完成的，这是一种新的存储供应方式。

使用 StorageClass 有什么好处呢？除了由存储系统动态创建，节省了管理员的时间，还有一个好处是可以封装不同类型的存储供 PVC 选用。在 StorageClass 出现以前，PVC 绑定一个 PV 只能根据两个条件，一个是存储的大小，另一个是访问模式。在 StorageClass 出现后，等于增加了一个绑定维度。

比如这里就有两个 StorageClass，它们都是用谷歌的存储系统，但是一个使用的是普通磁盘，我们把这个 StorageClass 命名为 slow。另一个使用的是 SSD，我们把它命名为 fast。

在 PVC 里除了常规的大小、访问模式的要求外，还通过 annotation 指定了 Storage Class 的名字为 fast，这样这个 PVC 就会绑定一个 SSD，而不会绑定一个普通的磁盘。

到这里 Kubernetes 的整个存储系统就都介绍完了。总结一下，两种存储卷：普通 Volume  和 Persistent Volume。普通 Volume 在定义 Pod 的时候直接定义，Persistent Volume 通过 Persistent Volume Claim 动态绑定。PV 可以手动创建,也可以通过 StorageClass 来动态创建。