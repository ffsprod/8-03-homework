# devops-netology

Домашние задания по Git - Нефедов Александр

В каталоге terraform Git пропустит папку .terraform с загруженными модулями и провайдерами,
файлы состояния *.tfstate, их копии и временный файл блокировки .terraform.tfstate.lock.info.

Также в коммит не попадут crash.log, crash.*.log, файлы с переменными *.tfvars и *.tfvars.json,
локальные переопределения override.tf, *_override.tf и их варианты с .json,
а также настройки .terraformrc и terraform.rc.

В корневом .gitignore указал .idea/ и *.iml, чтобы не добавлять настройки IDE.

Для проверки использовал `git check-ignore -v terraform/dev.tfvars`.

Файлы main.tf и .terraform.lock.hcl под эти правила не попадают.
