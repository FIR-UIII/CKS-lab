# Теория
Кого мы защищаем (spec.podSelector)
```
podSelector:
    matchLabels:
        app: backend
```

Какой тип трафика контролируем (spec.policyTypes)
Главный эффект: в момент применения этого блока включается режим Default Deny для входящего трафика к backend — теперь к нему не может подключиться никто (даже поды из соседних неймспейсов), кроме тех, кто описан ниже.
Ingress означает входящий трафик (кто может стучаться к поду backend).
Egress (исходящий трафик) здесь не указан, сам backend по-прежнему может свободно отправлять запросы куда угодно.
```
  policyTypes:
  - Ingress
```

Кому и куда разрешен вход (spec.ingress)
• from (Источник): разрешаем подключения только от подов с меткой app=frontend в этом же неймспейсе (default).
• ports (Назначение): разрешаем стучаться только на 80-й порт по протоколу TCP. Если на backend поднят еще какой-то сервис (например, метрики на порту 9090), то даже frontend не сможет туда подключиться.
```
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 80
```

Частые ошибки
Обратите внимание на дефисы (-) в секции from — это одна из самых популярных ошибок
Логика «ИЛИ» - доступ получат ВСЕ поды из неймспейса env=prod, А ТАКЖЕ все поды с меткой app=frontend из текущего неймспейса.
```
  from:
  - namespaceSelector:
      matchLabels:
        env: prod
  - podSelector:
      matchLabels:
        app: frontend

```

Логика «И» - • доступ получат ТОЛЬКО поды с меткой app=frontend, которые находятся ВНУТРИ неймспейса env=prod.
```
  from:
  - namespaceSelector:
      matchLabels:
        env: prod
    podSelector:
      matchLabels:
        app: frontend
```

# Практика

Чтобы проверить работу NetworkPolicy, лучше всего поднять три пода (один целевой сервер и два клиента: «разрешенный» и «запрещенный») и выполнить быстрые сетевые запросы через wget или nc с коротким таймаутом.
```
# 1. Целевой под (сервер, который мы защищаем)
kubectl run backend --image=nginx:alpine --labels="app=backend" --expose --port=80

# 2. Клиент №1 (ему доступ БУДЕТ разрешен по метке app=frontend)
kubectl run frontend --image=busybox:1.36 --labels="app=frontend" -- sleep 3600

# 3. Клиент №2 (ему доступ БУДЕТ запрещен, так как метка другая)
kubectl run hacker --image=busybox:1.36 --labels="app=hacker" -- sleep 3600

# Запускам политику сети
kubectl apply -f 3_network-policies/01-allow-frontend.yaml

# Проверка работы политики (с таймаутами)
# 1. Проверка от РАЗРЕШЕННОГО пода (должен вернуть HTTP 200 OK и текст страницы nginx)
kubectl exec frontend -- wget -qO- -T 2 http://backend

# 2. Проверка от ЗАПРЕЩЕННОГО пода (должна завершиться ошибкой "wget: download timed out")
kubectl exec hacker -- wget -qO- -T 2 http://backend

# Удаляем
kubectl delete pod backend frontend hacker && kubectl delete svc backend
kubectl delete svc backend
```