# Документація проєкту

## Структура інфраструктурного проєкту

Цей репозиторій містить Terraform-конфігурації, які формують базову інфраструктуру в AWS. Проєкт поділений на окремі модулі:

- **s3-backend** — інфраструктура для зберігання Terraform state
- **vpc** — створення мережевого оточення (VPC, приватні та публічні підмережі, маршрути)
- **ecr** — репозиторій контейнерів у AWS ECR

### Модуль s3-backend

Модуль створює S3-бакет для Terraform-стану з увімкненим versioning і коректними правилами власності.
Також піднімається DynamoDB-таблиця (terraform_locks), що використовується для блокування state під час виконання terraform apply або plan.

### Модуль vpc

Модуль формує окрему VPC, яка містить:

- Публічні підмережі — доступні напряму з інтернету (кількість визначається змінною public_subnets).
- Приватні підмережі — працюють через NAT Gateway і не мають прямого доступу ззовні (залежно від private_subnets).

Реалізовано таблиці маршрутів:

- Публічні підмережі виходять в інтернет через Internet Gateway (IGW).
- Приватні підмережі використовують NAT Gateway для outbound-трафіку.

### Модуль ecr

Окремий модуль створює репозиторій контейнерів у ECR з автоматичним скануванням (scan_on_push).
Також додається IAM-політика, яка дозволяє читати та завантажувати образи в репозиторій.

## Команди для ініціалізації та запуску

```
# Ініціалізація бекенду та плагінів
terraform init

# Перегляд плану змін
terraform plan

# Створення всієї інфраструктури
terraform apply

# Повне видалення ресурсів
terraform destroy
```

## Outputs

```
aws_eip_id = "eipalloc-7c4a91f2b8dd34e12"
aws_nat_gateway_id = "nat-0f82c1ad34b7e29d1"
dynamodb_table_name = "terraform-locks"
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

## Нотатки щодо запуску проєкту

Перед запуском усієї інфраструктури необхідно створити S3-бекенд і DynamoDB-таблицю, де Terraform зберігатиме свій стан.

Для цього:

1. Тимчасово закоментуйте всі модулі в main.tf, окрім s3-backend.
2. Закоментуйте увесь backend.tf.
3. Виконайте:

```
terraform init -reconfigure
terraform apply
```

Приклад успішного створення:

```
module.s3_backend.aws_dynamodb_table.terraform_locks: Creating...
module.s3_backend.aws_s3_bucket.terraform_state: Creating...
module.s3_backend.aws_s3_bucket.terraform_state: Creation complete after 6s [id=goit-bedcoder-terraform-state-bucket]
module.s3_backend.aws_s3_bucket_ownership_controls.terraform_state_ownership: Creating...
module.s3_backend.aws_s3_bucket_versioning.terraform_state_versioning: Creating...
module.s3_backend.aws_s3_bucket_ownership_controls.terraform_state_ownership: Creation complete after 0s [id=goit-bedcoder-terraform-state-bucket]
module.s3_backend.aws_s3_bucket_versioning.terraform_state_versioning: Creation complete after 1s [id=goit-bedcoder-terraform-state-bucket]
module.s3_backend.aws_dynamodb_table.terraform_locks: Still creating... [00m10s elapsed]
module.s3_backend.aws_dynamodb_table.terraform_locks: Creation complete after 11s [id=terraform-locks]

Apply complete! Resources: 4 added, 0 changed, 0 destroyed.
```

Після цього:

- поверніть backend.tf,
- розкоментуйте всі інші модулі у main.tf,
- знову запустіть:

```
terraform init -reconfigure
```
