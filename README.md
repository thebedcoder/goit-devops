# Підготовка

## Створення DB Subnet Group, Security Group та Parameter Group

Оскільки мережеві ресурси для RDS і Aurora практично однакові, `DB Subnet Group` і `Security Group` формуються в окремому файлі `shared.tf`.  
Водночас параметричні групи для кожного типу БД різні, тому вони описані окремо в:

- `rds.tf` — параметри для стандартної RDS
- `aurora.tf` — параметри для Aurora

## Приклад використання модуля (module "rds" { ... })

У головному файлі `main.tf` ключовим є параметр `use_aurora`.  
Саме він визначає, який тип СУБД буде створено: звичайний RDS instance або Aurora cluster.

Приклад:

```hcl
module "rds" {
  source                    = "./modules/rds"
  name                      = "myapp-db"
  use_aurora                = true
  aurora_instance_count     = 2
  ...
}
```

## Пояснення змінних модуля

### Основні параметри для створення бази даних

- **name** — імʼя інстансу або кластера.
- **engine** — тип СУБД для звичайної RDS (postgres, mysql).
- **engine_version** — версія бази, якщо створюється RDS instance.
- **instance_class** — клас машини (наприклад, `db.t3.micro`).
- **allocated_storage** — обсяг диска в ГБ (актуально лише для RDS instace).
- **engine_cluster** — тип Aurora engine (наприклад, `aurora-postgresql` або `aurora-mysql`).
- **engine_version_cluster** — версія Aurora (залежить від підтримуваних AWS релізів).
- **parameter_group_family_aurora** — зазначається відповідно до engine/версії (наприклад, `aurora-postgresql15`).

### Параметри безпеки та мережі

- **subnet_public_ids** — список сабнетів, які використовує БД.
- **vpc_id** — ідентифікатор VPC.
- **publicly_accessible** — визначає, чи доступна БД з інтернету.
- **multi_az** — створення резервного інстансу в іншій AZ.

### Parameter Group

- **parameter_group_family** — група параметрів, що відповідає вибраній версії engine.
- **parameters** — словник значень, які ляжуть у параметричну групу.

### Архітектурні налаштування

- **use_aurora** — якщо встановити `true`, модуль розгортає Aurora cluster; якщо `false` — створюється RDS instance.

## Як перемикати тип СУБД

### Звичайна RDS

- `use_aurora = false`
- `engine` та `engine_version` — postgres або mysql  
- `instance_class` — вибір розміру інстансу

### Aurora

- `use_aurora = true`
- `engine_cluster` — aurora-postgresql або aurora-mysql  
- `engine_version_cluster` — відповідна версія Aurora  
- `aurora_instance_count` — кількість реплік
