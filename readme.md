1. [terraform --version.](00.png)

2. Можно хранить в personal.auto.tfvars

3.
```
    "result": "o3GPAnFgIgb0Q9zo",
```

4. нет имени ресурса, имя начинается с цифры, ссылка на несуществующее имя, FAKE и resulT (опечатки)
5. [docker ps -a](01.png)
```
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
    }
  }
  required_version = "~>1.17.0" /*Многострочный комментарий.
 Требуемая версия terraform */
}
provider "docker" {}

#однострочный комментарий

resource "random_password" "random_string" {
  length      = 16
  special     = false
  min_upper   = 1
  min_lower   = 1
  min_numeric = 1
}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}"

  ports {
    internal = 80
    external = 9090
  }
}
```
6. [docker ps -a](03.png)
-auto-approve может быть полезен в автоматизациях и CI/CD, скрипты, ansible, экономия времени в тестовых контурах.
Опасность в случайном удалении данных, неоторые параметры при изменении не обновляют, а полностью пересоздают ресурс. Перетирание ручных изменений.
7. [terraform destroy](04.png)
[result](05.png)

8. Образ не удалён из-за keep_locally = true в коде
[docs](06.png)
