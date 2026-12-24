# Домашнее задание к занятию «Системы контроля версий» - Нефедов Александр


Задание 1
<details>

Создать и настроить репозиторий для дальнейшей работы на курсе.

Склонируйте репозиторий с README.md, измените файл и проверьте вывод `git status`, `git diff` и `git diff --staged` до и после добавления файла в индекс.

Создайте .gitignore в корне и в каталоге terraform. Опишите своими словами, какие файлы будут проигнорированы.

Добавьте will_be_deleted.txt и will_be_moved.txt. Удалите первый файл, второй переименуйте в has_been_moved.txt.

Проверьте историю с помощью `git log`. В качестве результата отправьте ссылку на репозиторий.

---
</details>

Склонировал локальный репозиторий devops-netology с README.md. Имя и почту задал для этого репозитория через `git config user.name` и `git config user.email`. Сразу после клонирования `git status` выдал `nothing to commit, working tree clean`.

Добавил в README.md строку с именем. У файла появился статус modified. До `git add README.md` новая строка была видна в `git diff`, вывод `git diff --staged` был пустой.

После `git add README.md` эта же строка появилась в `git diff --staged`. Обычный `git diff` уже ничего не показывал. После коммита оба вывода пустые.

![Изменения README.md до и после git add](img/index.png)

В корневом [.gitignore](.gitignore) указал `.idea/` и `*.iml`, чтобы не добавлять настройки IDE.

Для [terraform/.gitignore](terraform/.gitignore) использовал [шаблон с GitHub](https://github.com/github/gitignore/blob/main/Terraform.gitignore). В каталоге terraform и его подкаталогах Git будет игнорировать следующие файлы и папки.

`.terraform/` — скачанные провайдеры и модули.

`*.tfstate` и `*.tfstate.*` — состояние инфраструктуры и его копии. `.terraform.tfstate.lock.info` — временный файл блокировки состояния.

`crash.log` и `crash.*.log` — логи при аварийном завершении Terraform.

`*.tfvars` и `*.tfvars.json` — значения переменных, в том числе пароли и токены.

`override.tf`, `*_override.tf` и их варианты с расширением `.tf.json` — локальные изменения конфигурации.

`.terraformrc` и `terraform.rc` — настройки Terraform CLI.

Проверил через `git check-ignore -v`. Для dev.tfvars и terraform.tfstate.backup Git показал строки из .gitignore. Для main.tf и .terraform.lock.hcl совпадений нет.

Далее добавил два файла. Через `git rm` удалил will_be_deleted.txt, а через `git mv` переименовал will_be_moved.txt в [has_been_moved.txt](has_been_moved.txt). Внутри осталась строка `will_be_moved`. В выводе `git diff --name-status HEAD~1 HEAD` видно `R100`, т.е. содержимое при переименовании полностью совпало.

На этом этапе в `git log --oneline` было пять коммитов.

```text
d01e8f7 Moved and deleted
6645824 Prepare to delete and move
3ad1a3c Added gitignore
d61ad30 First commit
51dc3fa Initial Commit
```

![Пять коммитов, проверка .gitignore и результат переименования](img/history.png)
