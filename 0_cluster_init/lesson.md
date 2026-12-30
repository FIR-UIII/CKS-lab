
Инициализация, CNI и CIS Benchmark

Здесь хранится база для быстрого поднятия и «сброса» кластера перед каждой темой.
• kind-cks.yaml: Конфиг кластера (1 control-plane + 2 worker-ноды) с отключенным стандартным CNI (disableDefaultCNI: true) и пробросом папок ./audit, ./seccomp, ./encryption на нужные узлы.
• install-cni.sh: Скрипт установки Cilium или Calico через helm (нужен для работы NetworkPolicy и mTLS).
• cis-kube-bench.yaml: Манифест Job для запуска kube-bench внутри kind.
• README.md (Шпаргалка): Команды для захода внутрь ноды (docker exec -it kind-control-plane bash), бэкапа /etc/kubernetes/manifests/kube-apiserver.yaml перед правками и исправления флагов по результатам kube-bench (например, отключение анонимной аутентификации --anonymous-auth=false).

```
kind create cluster --name cks-lab --config 0_cluster_init\kind-cks.yaml
kubectl apply -f 0_cluster_init\calico.yaml

kubectl get pods -n kube-system -l k8s-app=calico-node
```