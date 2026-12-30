# Теория

Pod Security Standards (PSS) — набор встроенных требований. Есть три уровня:
- privileged не ограничивает параметры Pod через PSS. 
- Baseline блокирует, например, hostNetwork и privileged-контейнеры. 
- Restricted добавляет к Baseline ограничения на пользователя, seccomp, capabilities, повышение привилегий и типы томов.

Pod Security Admission (PSA) политика что задается нужный уровень PSS на API Server. 

| Режим | Что произойдёт при нарушении |
|---|---|
| enforce | API отклонит создание Pod |
| warn | Клиент увидит предупреждение. Сам режим не блокирует запрос |
| audit | PSA добавит аннотацию к событию аудита. Сохранение зависит от настроек API Server |

# Практика

```bash
# проверка что кластер запущен и работает
kubectl config use-context kind-cks-lab
kubectl get nodes -o wide
kubectl get pods -A
kubectl auth can-i create namespaces

# создаем новый namespace
kubectl create -f 00-namespace.yaml
kubectl get namespace psa-lab --show-labels
kubectl -n psa-lab get serviceaccount default
```

Если учётная запись ещё создаётся, повтори последнюю команду через несколько секунд. В 00-namespace.yaml задано enforce=baseline, warn=restricted и audit=restricted. В лаборатории latest выбирает реализацию PSS установленной версии API Server. Для воспроизводимого развёртывания зафиксируй поддерживаемую сервером minor-версию правил и проверяй изменения при обновлении.

```bash
# проверяем политики PSS
kubectl create --dry-run=server -f 01-hostnetwork.yaml
kubectl create --dry-run=server -f 02-baseline-only.yaml
kubectl create --dry-run=server -f 03-restricted.yaml
kubectl -n psa-lab get pods
```

| Пример | Результат на первом этапе | Причина |
|---|---|---|
| 01 | Отказ с violates PodSecurity и hostNetwork | Pod запрашивает сетевое пространство имён узла |
| 02 | Запрос проходит с предупреждением Restricted | allowPrivilegeEscalation задан как true |
| 03 | Запрос проходит без предупреждения PSA | Указано false, остальные требования выполнены |

В первом примере hostNetwork даёт Pod сетевое пространство имён узла. При отрицательном тесте убедись, что отказ вызван именно PSA. Ошибку RBAC или недоступность API нельзя засчитывать как успешный тест.

### Включаем более сильную политику
```bash
kubectl label namespace psa-lab --overwrite --dry-run=server pod-security.kubernetes.io/enforce=restricted
kubectl label namespace psa-lab --overwrite pod-security.kubernetes.io/enforce=restricted
kubectl get namespace psa-lab --show-labels

# заново проверяем как поведет себя политика для 
kubectl create --dry-run=server -f 01-hostnetwork.yaml
kubectl create --dry-run=server -f 02-baseline-only.yaml
kubectl create --dry-run=server -f 03-restricted.yaml
```

### Проверка Deployment

Выполни только после успешного restricted. Манифест 04 создаёт настоящий учебный Deployment. Его шаблон повторяет нарушение из примера 02.

```bash
kubectl apply -f 04-deployment-broken.yaml
    > Warning: would violate PodSecurity 
kubectl -n psa-lab get deployments,replicasets,pods
kubectl -n psa-lab describe replicasets -l app=psa-demo
kubectl -n psa-lab get events --field-selector reason=FailedCreate
```

Дай контроллерам несколько секунд. Найди FailedCreate и текст о нарушении Restricted в событиях ReplicaSet. Успешное создание Deployment возможно, потому что PSA проверяет шаблон для warn и audit. Проверка enforce срабатывает при создании самого Pod контроллером ReplicaSet. Если Pod вообще не был создан, у него ещё нет логов.

Исправь ровно одно поле. Файл 05 обновляет тот же Deployment.

```bash
diff -u 04-deployment-broken.yaml 05-deployment-fixed.yaml
kubectl  apply -f 05-deployment-fixed.yaml
kubectl  -n psa-lab rollout status deployment/psa-demo --timeout=180s
kubectl  -n psa-lab get pods -o wide
```

Ожидай 1/1 Ready. При ImagePullBackOff проверь доступ к реестру. При Pending посмотри события Pod. Старые события FailedCreate могут остаться после исправления.

### Проверь процесс внутри контейнера

```bash
kubectl  -n psa-lab exec deployment/psa-demo -- id
kubectl  -n psa-lab exec deployment/psa-demo -- grep -E '^(Uid|NoNewPrivs|CapEff|Seccomp):' /proc/1/status
kubectl  -n psa-lab exec deployment/psa-demo -- touch /psa-write-test
```

| Признак | Ожидаемое наблюдение |
|---|---|
| Uid | 10001 задан в runAsUser. runAsNonRoot требует ненулевого пользователя |
| NoNewPrivs | 1 для процесса с allowPrivilegeEscalation=false |
| CapEff | Нулевая маска эффективных capabilities после drop ALL |
| Seccomp | 2 означает режим фильтрации. Само значение не идентифицирует профиль |
| touch | Ожидается Read-only file system. Один лишь Permission denied не доказывает, что корневая файловая система доступна только для чтения |

Для самостоятельной проверки сделай копию 03, удали только readOnlyRootFilesystem и проверь её через create --dry-run=server. Затем повтори с исходной копией, удалив только allowPrivilegeEscalation. Почему результаты различаются? Первый параметр даёт дополнительное ограничение. Для Linux Pod Restricted требует явно задать второй параметр в false для каждого контейнера, в том числе init-контейнеров. Отключение automountServiceAccountToken также является дополнительной мерой.

### Что показывает audit именно в этом кластере

Параметр extraMounts в kind подключает каталог хоста внутрь узла control-plane. Проверь реальные аргументы API Server без изменения его конфигурации.

```bash
kubectl  -n kube-system get pods -l component=kube-apiserver -o jsonpath='{range .items[*].spec.containers[*].command[*]}{.}{"\n"}{end}' | grep -E '^--(audit-|encryption-provider-config|disable-admission-plugins)'
```

Пустой вывод grep возможен. Если отсутствует --audit-policy-file, аудит API Server не записывает события. Для файлового журнала нужен также --audit-log-path. Возможен другой получатель, например webhook. При настроенном аудите проверь событие запроса из 02 на этапе baseline или создания Deployment из 04. Ищи аннотацию pod-security.kubernetes.io/audit-violations на стадии ResponseComplete при подходящей политике аудита. Обычные события Kubernetes и журнал аудита API Server — разные источники. Если журнал выключен, отметь проверку записи как «не проверено».

Каталог encryption сам по себе не включает шифрование данных в etcd. Каталог seccomp смонтирован только на control-plane. Для профиля Localhost файл нужен на каждом узле, куда может попасть Pod. В этом упражнении используется RuntimeDefault, поэтому локальные файлы профилей не требуются.

### Результат и очистка

Занятие завершено, когда ты можешь объяснить, почему 02 сначала получил предупреждение, затем отказ, где искать причину 0/1 у Deployment и что подтверждает NoNewPrivs. Сохрани результаты обеих проверок, событие FailedCreate и вывод /proc/1/status.

По желанию удали только созданное для упражнения пространство имён вместе с его содержимым. Для продолжения можно его оставить.

```bash
kubectl  delete namespace psa-lab
```

## Материалы

- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Настройка SecurityContext](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Аннотации аудита](https://kubernetes.io/docs/reference/labels-annotations-taints/audit-annotations/)
- [Аудит API Server](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Профили seccomp в kind](https://kubernetes.io/docs/tutorials/security/seccomp/)
