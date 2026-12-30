# Теория
```
# Быстро создать Role
kubectl create role my-role --verb=get,list --resource=pods,services -n prod --dry-run=client -o yaml > role.yaml

# Быстро привязать Role к ServiceAccount
kubectl create rolebinding my-rb --role=my-role --serviceaccount=prod:app-sa -n prod --dry-run=client -o yaml > rb.yaml
```

# Практика
Разверните стенд и посмотрите, что умеет сервисный аккаунт app-sa
```
# Шаг 1. Создаем дефолтную узявимую конфигурацию
kubectl apply -f 1_rbac/01-overprivileged-setup.yaml

# Выводим полную таблицу прав этого ServiceAccount в неймспейсе prod
kubectl auth can-i --list --as=system:serviceaccount:prod:app-sa -n prod

# Шаг 2. Имитация атаки изнутри пода
# Проверяем наличие токена внутри пода
kubectl exec -n prod web-app -- ls -la /var/run/secrets/kubernetes.io/serviceaccount/

kubectl exec -it -n prod web-app -- sh                                                      
/ # TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
/ # echo $TOKEN
/ # curl -k -H "Authorization: Bearer $TOKEN" https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT/api/v1/namespaces/prod/secrets
/ # exit

# Шаг 3. Устранение уязвимостей (Hardening)
# Отредактируйте роль (kubectl edit role app-role -n prod), оставив только право на просмотр подов (resources: ["pods"], verbs: ["get", "list"]). Уберите доступ к secrets, deployments и pods/exec.

# Примените точечный доступ к app-config из второго файла:powershell
kubectl apply -f 1_rbac/02-resource-names-limit.yaml

# Проверяем
kubectl auth can-i get secrets --as=system:serviceaccount:prod:app-sa -n prod                 # no
kubectl auth can-i create pods/exec --as=system:serviceaccount:prod:app-sa -n prod            # no
kubectl auth can-i get configmaps/app-config --as=system:serviceaccount:prod:app-sa -n prod    # yes
kubectl auth can-i get configmaps/secret-config --as=system:serviceaccount:prod:app-sa -n prod # no


Шаг 4. Полное отключение токена (если приложению вообще не нужен API Kubernetes)
# Пропатчите ServiceAccount, чтобы запретить авто-монтирование токена для всех новых подов:
kubectl patch serviceaccount app-sa -n prod -p '{\"automountServiceAccountToken\": false}'
kubectl delete pod web-app -n prod
kubectl apply -f 1_rbac/01-overprivileged-setup.yaml

# Чтобы убедиться, что токен и директория действительно не смонтировались
kubectl exec -n prod web-app -- ls -la /var/run/secrets/kubernetes.io/serviceaccount
kubectl describe pod web-app -n prod | Select-String -Pattern "kube-api-access" -Context 2,2
```