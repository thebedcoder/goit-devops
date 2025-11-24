# Завдання

У цьому завданні потрібно виконати такі кроки:

 1. Переконатися, що всі частини інфраструктури, створені за допомогою Terraform, працюють так, як очікується.
 2. Перевірити модулі Terraform і впевнитися, що їх конфігурації валідні.
 3. Запустити повне розгортання інфраструктури командою terraform apply.
 4. Перевірити роботу основних сервісів через port forwarding.
 5. Продемонструвати роботу CI/CD за допомогою Jenkins і Argo CD.
 6. Переконатися, що моніторинг працює через Grafana і Prometheus.

# Підготовка

Оскільки більша частина роботи була виконана в попередніх домашніх завданнях (створення VPC, кластеру, репозиторіїв, CI CD модулів тощо), я відразу переходжу до етапу розгортання.

Також я переніс застосунок у окремий репозиторій, оскільки в реальних проєктах код і інфраструктура зазвичай розділені. Репозиторій з Dockerfile і Jenkinsfile:
<https://github.com/thebedcoder/goit-devops-app>

Початок: коментую backend.tf і всі модулі, крім тих, які відповідають за початкові ресурси, після чого запускаю звичний цикл:

```
terraform init
terraform apply
```

Після того, як створився бакет і DynamoDB, повертаю всі коментарі назад і запускаю:

```
terraform init -reconfigure
terraform apply
```

Розгортання я робив у два раунди, тому що EBS CSI Driver іноді некоректно встановлюється. На першому циклі я створив основні модулі без Jenkins, Argo CD і без EBS драйвера. На другому циклі додав їх.
Не забуваю оновити kubeconfig:

```
aws eks --region eu-central-1 update-kubeconfig --name eks-cluster-demo
```

Після створення інфраструктури можна перейти в Jenkins і запустити job seed-job. Після виконання pipeline застосунок буде запушений в ECR, а Argo CD підтягне зміну і виконає оновлення у кластері.

Окремий пункт завдання передбачає встановлення Prometheus та Grafana.

## Встановлення Prometheus

```
helm install prometheus prometheus-community/prometheus --namespace monitoring
```

Перегляд інтерфейсу Prometheus:

```
export POD_NAME=$(kubectl get pods --namespace monitoring -l "app.kubernetes.io/name=prometheus,app.kubernetes.io/instance=prometheus" -o jsonpath="{.items[0].metadata.name}")
kubectl --namespace monitoring port-forward $POD_NAME 9090
```

## Встановлення Grafana

```
helm install grafana grafana/grafana --namespace monitoring --create-namespace --set adminPassword=admin123
```

Доступ до Grafana:

```
export POD_NAME=$(kubectl get pods --namespace monitoring -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=grafana" -o jsonpath="{.items[0].metadata.name}")
kubectl --namespace monitoring port-forward $POD_NAME 3000
```

## Перевірка доступності сервісів через port forwarding

### Jenkins

```
kubectl port-forward svc/jenkins 8080:8080 -n jenkins
```

### ArgoCD

```
kubectl port-forward svc/argocd-server 8081:443 -n argocd
```

### Grafana

```
kubectl port-forward svc/grafana 3000:80 -n monitoring
```
