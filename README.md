# Домашнее задание к занятию «Установка Kubernetes»

## Задание 1. Установить кластер k8s с 1 master node

### 1. Подготовка работы кластера из 5 нод: 1 мастер и 4 рабочие ноды

Для выполнения домашнего задания использовалось следующее окружение:

| Компонент | Версия |
|---|---|
| Гипервизор | Oracle VirtualBox 7.2.12 |
| Операционная система | Ubuntu Server 24.04.5 LTS |
| Ядро Linux | 6.8.0-151-generic |
| Kubernetes | v1.35.11 |
| Container Runtime | containerd 2.2.1 |
| CNI | Flannel v0.28.11 |
| etcd | 3.6.6-0 |
| CoreDNS | v1.13.1 |
| Способ установки | kubeadm |

Вместо Ubuntu 20.04 LTS использовалась Ubuntu Server 24.04.5 LTS, поскольку данная версия имеет действующую стандартную поддержку.

В VirtualBox создано пять виртуальных машин.

Характеристики виртуальных машин:

| Имя ноды | Роль | IP-адрес | vCPU | ОЗУ | Диск |
|---|---|---|---:|---:|---:|
| k8s-master | Control Plane | 192.168.56.10 | 2 | 4 ГБ | 25 ГБ |
| k8s-worker1 | Worker | 192.168.56.11 | 2 | 3 ГБ | 25 ГБ |
| k8s-worker2 | Worker | 192.168.56.12 | 2 | 3 ГБ | 25 ГБ |
| k8s-worker3 | Worker | 192.168.56.13 | 2 | 3 ГБ | 25 ГБ |
| k8s-worker4 | Worker | 192.168.56.14 | 2 | 3 ГБ | 25 ГБ |

Для каждой виртуальной машины настроено два сетевых интерфейса:

- enp0s3 — NAT, доступ в интернет;
- enp0s8 — Host-only, взаимодействие между нодами Kubernetes.

Используемые подсети:

| Подсеть | Назначение |
|---|---|
| 10.0.2.0/24 | NAT |
| 192.168.56.0/24 | Внутренняя сеть кластера |
| 10.244.0.0/16 | Сеть Pod |
| 10.96.0.0/12 | Сеть Service |

Архитектура кластера:

```
                    k8s-master
                  192.168.56.10
              Control Plane + etcd
                         |
        Host-only network 192.168.56.0/24
                         |
     +-----------+-------+-------+-----------+
     |           |               |           |
  worker1     worker2         worker3     worker4
   .56.11      .56.12          .56.13      .56.14
     |           |               |           |
 containerd  containerd      containerd  containerd
```

На всех виртуальных машинах настроены уникальные hostname, Machine ID, MAC-адреса и SSH-ключи сервера.

Проверена сетевая доступность всех рабочих нод с управляющей ноды. Потери пакетов отсутствуют.

Для корректного определения IP-адресов Kubernetes на каждой ноде настроен параметр kubelet:

```
NODE_IP=$(ip -4 -o addr show dev enp0s8 | awk '{print $4}' | cut -d/ -f1)

echo "KUBELET_EXTRA_ARGS=--node-ip=$NODE_IP" | sudo tee /etc/default/kubelet

sudo systemctl daemon-reload
```

После развёртывания кластера выполнена проверка:

```
kubectl get nodes -o wide
```

Результат:

```
NAME          STATUS   ROLES           VERSION
k8s-master    Ready    control-plane   v1.35.11
k8s-worker1   Ready    <none>           v1.35.11
k8s-worker2   Ready    <none>           v1.35.11
k8s-worker3   Ready    <none>           v1.35.11
k8s-worker4   Ready    <none>           v1.35.11
```

<img width="1318" height="120" alt="image" src="https://github.com/user-attachments/assets/d68b050d-d33f-447f-8dba-acb17decf61d" />

**Результат:** кластер из одной управляющей и четырёх рабочих нод успешно развёрнут. Все пять нод находятся в состоянии Ready.

---

### 2. В качестве CRI использовать containerd

На всех нодах выполнена подготовка операционной системы.

Отключён Swap:

```
sudo swapoff -a
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i '/^[^#].*[[:space:]]swap[[:space:]]/s/^/#/' /etc/fstab
```

Настроена автоматическая загрузка необходимых модулей ядра:

```
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

```
sudo modprobe overlay
sudo modprobe br_netfilter
```

Настроены сетевые параметры ядра:

```
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
```

```
sudo sysctl --system
```

Установлен containerd:

```
sudo apt install -y containerd
```

Создан стандартный конфигурационный файл:

```
sudo mkdir -p /etc/containerd

containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
```

Настроено использование systemd для управления cgroups:

```
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
```

Выполнен перезапуск службы и настроена автозагрузка:

```
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Для диагностики контейнерного runtime установлена утилита crictl:

```
sudo apt install -y cri-tools
```

Создан файл `/etc/crictl.yaml`:

```
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
```

Проверка:

```
sudo crictl version
```

Результат:

```
Version:           0.1.0
RuntimeName:       containerd
RuntimeVersion:    2.2.1
RuntimeApiVersion: v1
```

Команда `kubectl get nodes -o wide` подтверждает использование containerd 2.2.1 на всех пяти нодах.

**Результат:** в качестве контейнерного runtime на всех нодах используется containerd.

---

### 3. Запуск etcd производить на мастере

При инициализации кластера с помощью kubeadm на управляющей ноде автоматически развёрнут локальный etcd.

Проверка:

```
kubectl get pods -n kube-system -o wide
```

Результат:

```
NAME              READY   STATUS    IP              NODE
etcd-k8s-master   1/1     Running   192.168.56.10   k8s-master
```

На управляющей ноде также запущены:

- kube-apiserver;
- kube-controller-manager;
- kube-scheduler.

Проверена готовность Kubernetes API:

```
kubectl get --raw='/readyz?verbose'
```

Результат содержит следующие строки:

```
[+]etcd ok
[+]etcd-readiness ok
readyz check passed
```

<img width="1229" height="291" alt="image" src="https://github.com/user-attachments/assets/7c7d6837-bc50-4699-990f-57e6baf9d19f" />

**Результат:** etcd версии 3.6.6-0 успешно запущен на управляющей ноде k8s-master. Kubernetes API работает корректно.

---

### 4. Способ установки выбрать самостоятельно

Для установки Kubernetes выбран kubeadm.

#### Установка компонентов Kubernetes

Добавлен официальный репозиторий Kubernetes версии 1.35:

```
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | \
sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

```
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | \
sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Установлены необходимые компоненты:

```
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

Версии установленных компонентов:

```
kubeadm: v1.35.11
kubelet: v1.35.11
kubectl: v1.35.11
```

#### Инициализация управляющей ноды

Предварительно загружены необходимые контейнерные образы:

```
sudo kubeadm config images pull \
  --kubernetes-version v1.35.11 \
  --cri-socket unix:///run/containerd/containerd.sock
```

Инициализация кластера:

```
sudo kubeadm init \
  --kubernetes-version=v1.35.11 \
  --apiserver-advertise-address=192.168.56.10 \
  --control-plane-endpoint=192.168.56.10:6443 \
  --pod-network-cidr=10.244.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --cri-socket=unix:///run/containerd/containerd.sock \
  --node-name=k8s-master
```

Настроен доступ к кластеру через kubectl:

```
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config

chmod 600 $HOME/.kube/config
```

Проверка Kubernetes API:

```
kubectl cluster-info
```

Адрес управляющей части кластера:

```
https://192.168.56.10:6443
```

#### Установка сетевого плагина Flannel

В качестве CNI выбран Flannel.

Загружен официальный манифест:

```
curl -fL https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml \
  -o kube-flannel.yml
```

В манифест добавлен параметр, указывающий сетевой интерфейс для межнодового взаимодействия:

```
sed -i '/- --kube-subnet-mgr/a\        - --iface=enp0s8' kube-flannel.yml
```

Настройки Flannel:

```
args:
  - --ip-masq
  - --kube-subnet-mgr
  - --iface=enp0s8
```

Используемая подсеть Pod:

```
10.244.0.0/16
```

Применён манифест:

```
kubectl apply -f kube-flannel.yml
```

[Манифест kube-flannel.yml](kube-flannel.yml)

#### Подключение рабочих нод

На управляющей ноде создан токен подключения:

```
sudo kubeadm token create --ttl 1h --print-join-command
```

На каждой рабочей ноде выполнена команда:

```
sudo kubeadm join 192.168.56.10:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH> \
  --cri-socket=unix:///run/containerd/containerd.sock
```

Фактический токен подключения не публикуется из соображений безопасности.

После подключения рабочих нод выполнена проверка:

```
kubectl get daemonset -n kube-flannel
```

Результат:

```
NAME              DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
kube-flannel-ds   5         5         5       5            5
```

<img width="1120" height="177" alt="image" src="https://github.com/user-attachments/assets/bc93a4e9-22ba-40dd-a9f0-abf1ca769328" />

Проверено распределение подсетей Pod:

```
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,IP:.status.addresses[?(@.type=="InternalIP")].address,POD-CIDR:.spec.podCIDR'
```

Результат:

| Нода | Internal IP | Pod CIDR |
|---|---|---|
| k8s-master | 192.168.56.10 | 10.244.0.0/24 |
| k8s-worker1 | 192.168.56.11 | 10.244.1.0/24 |
| k8s-worker2 | 192.168.56.12 | 10.244.2.0/24 |
| k8s-worker3 | 192.168.56.13 | 10.244.3.0/24 |
| k8s-worker4 | 192.168.56.14 | 10.244.4.0/24 |

<img width="442" height="142" alt="image" src="https://github.com/user-attachments/assets/d808399c-a3d0-4e0a-9a29-0004249107da" />

**Результат:** кластер успешно установлен с помощью kubeadm. Сетевой плагин Flannel работает на всех пяти нодах.

---

## Дополнительная проверка работоспособности кластера

### 1. Развёртывание тестового приложения

Для проверки работоспособности кластера создан Deployment с четырьмя репликами nginx.

Для распределения реплик между разными рабочими нодами использован Pod Anti-Affinity.

[Манифест test-deployment.yaml](test-deployment.yaml)

```
kubectl apply -f test-deployment.yaml
kubectl rollout status deployment/test-nginx
kubectl get pods -l app=test-nginx -o wide
```

Результат:

| Нода | IP Pod | Состояние |
|---|---|---|
| k8s-worker1 | 10.244.1.2 | Running |
| k8s-worker2 | 10.244.2.3 | Running |
| k8s-worker3 | 10.244.3.2 | Running |
| k8s-worker4 | 10.244.4.2 | Running |

<img width="1148" height="174" alt="image" src="https://github.com/user-attachments/assets/5c1ffa49-e7bb-49b6-bdb9-ab0c885a61c2" />

Все четыре реплики успешно запущены и распределены по разным рабочим нодам.

### 2. Проверка Service и DNS

Для доступа к приложению создан Service типа ClusterIP.

[Манифест test-service.yaml](test-service.yaml)

```
kubectl apply -f test-service.yaml
```

Создан тестовый Pod:

```
kubectl run network-test \
  --image=wbitt/network-multitool:latest \
  --restart=Never
```

Проверка DNS:

```
kubectl exec network-test -- nslookup test-nginx-svc.default.svc.cluster.local.
```

Результат:

```
Server:  10.96.0.10
Name:    test-nginx-svc.default.svc.cluster.local
Address: 10.107.154.208
```

Проверка доступности Service:

```
kubectl exec network-test -- curl -sSI --max-time 10 http://test-nginx-svc
```

Результат:

```
HTTP/1.1 200 OK
Server: nginx/1.28.3
```

<img width="1026" height="383" alt="image" src="https://github.com/user-attachments/assets/97af4363-aea8-412b-823c-4a4f3c73404f" />

### 3. Проверка межнодовой сети

Из тестового Pod, расположенного на k8s-worker2, выполнены HTTP-запросы ко всем четырём репликам nginx.

```
for IP in $(kubectl get pods -l app=test-nginx \
  -o jsonpath='{.items[*].status.podIP}'); do
    echo "=== $IP ==="
    kubectl exec network-test -- curl -sS \
      -o /dev/null \
      -w 'HTTP status: %{http_code}\n' \
      --max-time 10 "http://$IP"
done
```

Результат:

```
=== 10.244.2.3 ===
HTTP status: 200
=== 10.244.3.2 ===
HTTP status: 200
=== 10.244.1.2 ===
HTTP status: 200
=== 10.244.4.2 ===
HTTP status: 200
```

<img width="997" height="192" alt="image" src="https://github.com/user-attachments/assets/f0cc9325-3651-4ae1-81e2-f8d491555fb9" />


Успешное выполнение HTTP-запросов подтверждает работоспособность межнодовой сети Flannel, в том числе взаимодействие Pod, размещённых на разных рабочих нодах.
Все пункты обязательного задания выполнены успешно.

Дополнительное задание 2* по развёртыванию HA-кластера не выполнялось.
