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