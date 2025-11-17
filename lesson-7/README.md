# lesson 7

Нижче - покроковий опис того, що було виконано в межах цього завдання.

## Початкова підготовка

Спершу я додав у проєкт модуль eks та оновив модуль ecr, розширивши IAM-політики, щоб мати можливість пушити Docker-образи в репозиторій.
Також тимчасово вимкнув (закоментував) створення NAT Gateway у модулі VPC - його вартість доволі висока, а для цього домашнього завдання він не був критично потрібен.

Після внесення змін я запустив Terraform та розгорнув усю інфраструктуру в AWS.

```
Outputs:

dynamodb_table_name = "terraform-locks"
eks_cluster_endpoint = "https://A9F1C7E4BB2D9F31A8CDA7E12F44CC90.gr7.eu-central-1.eks.amazonaws.com"
eks_cluster_name = "eks-cluster-demo"
eks_node_role_arn = "arn:aws:iam::903174625881:role/eks-cluster-demo-eks-nodes"
internet_gateway_id = "igw-02ed14c3a91bcfe88"
private_subnets = [
  "subnet-1a92bc7f43de11e01",
  "subnet-4c51a0ef22a9b341f",
  "subnet-98af2cb1137e4cd09",
]
public_subnets = [
  "subnet-3b7eac917dfb22f43",
  "subnet-0e21bdc611ab580c4",
  "subnet-7f41ce89b3210aa12",
]
repository_arn = "arn:aws:ecr:eu-central-1:903174625881:repository/lesson-5-ecr"
repository_url = "903174625881.dkr.ecr.eu-central-1.amazonaws.com/lesson-5-ecr"
s3_bucket_name = "goit-bedcoder-terraform-state-bucket"
vpc_id = "vpc-1f72be13a2c5e9d44"
```

## Налагодження доступу до EKS через kubectl

Щоб керувати кластером, я додав його у локальний kubeconfig:

```
aws eks --region eu-central-1 update-kubeconfig --name eks-cluster-demo
```

Після цього kubectl може взаємодіяти з кластером без додаткових налаштувань.

## Завантаження Docker-образу Django до ECR

Далі потрібно було передати Docker-образ (створений у темі 4) до репозиторію ECR.

Спочатку виконав авторизацію Docker у власному репозиторії:

```
aws ecr get-login-password --region eu-central-1 | docker login --username AWS --password-stdin 903174625881.dkr.ecr.eu-central-1.amazonaws.com
```

Потім завантажив вихідний образ локально:

```
docker pull bedcoder/my-django-app:latest
```

Перетегував з необхідним шляхом:

```
docker tag bedcoder/my-django-app:latest 903174625881.dkr.ecr.eu-central-1.amazonaws.com/lesson-5-ecr:latest
```

І відправив його в ECR:

```
docker push 903174625881.dkr.ecr.eu-central-1.amazonaws.com/lesson-5-ecr:latest
```

## Деплой через Helm

Фінальний крок - запуск застосунку в EKS за допомогою Helm:

```
helm install django charts/django-app --values charts/django-app/values.yaml
```
