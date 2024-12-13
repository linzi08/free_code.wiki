### 1. 设置某些node脱离k8s
kind：Node<br>
...<br>
**unschedulable**: true
或者<br>
$kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}'<br>
如果要该node纳入调度集群，则将unschedulable设置false，再次执行kubectl replace 或则kubectrl patch<br>
$kubectl cordon k8s-node-1 可以将该node隔离调度<br>
kubectl uncordon k8s-node-1将该node恢复调度。<br>