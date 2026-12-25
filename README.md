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

В корневом [.gitignore](.gitignore) указал `.idea/` и `*.iml`. Git будет игнорировать все папки с именем `.idea` со всем содержимым и все имена, заканчивающиеся на `.iml`.

Правила из [terraform/.gitignore](terraform/.gitignore) действуют в папке `terraform` и во всех её подпапках. На файлы, которые Git уже отслеживает, эти правила не влияют.

Звёздочка `*` заменяет любое количество символов в имени, в том числе ноль. Через разделитель папок `/` она не переходит. Точка и подчёркивание в этих правилах означают именно точку и подчёркивание. Слеш в конце ограничивает правило папками, без него под правило могут попасть и файлы, и папки. Строки с `#` в начале — комментарии.

`.terraform/` — игнорируются все папки с точным именем `.terraform` и всё, что в них лежит. Например, `terraform/test/.terraform/a.txt`. Обычный файл с именем `.terraform` под это правило не попадает.

`*.tfstate` — все имена, которые заканчиваются на `.tfstate`, например `dev.tfstate`.

`*.tfstate.*` — все имена, в которых встречается `.tfstate.` с точками с обеих сторон. До и после этой части могут быть любые символы. Например, `dev.tfstate.backup` и `prod.tfstate.1.old`.

`.terraform.tfstate.lock.info` — точное совпадение имени. Этот файл также подходит под `*.tfstate.*`.

`crash.log` — только имя `crash.log`. По правилу `crash.*.log` имя должно начинаться с `crash.` и заканчиваться на `.log`. Между двумя точками может быть любая строка, например `crash.123.log` или `crash.dev.1.log`. У `crash.log` всего одна точка, поэтому оно указано отдельно.

`*.tfvars` и `*.tfvars.json` — все имена с окончанием `.tfvars` или `.tfvars.json`. Например, `dev.tfvars` и `prod.tfvars.json`. Файл `dev.tfvars.bak` останется виден в Git.

`override.tf` и `override.tf.json` — два точных имени.

`*_override.tf` и `*_override.tf.json` — все имена, которые заканчиваются на `_override.tf` или `_override.tf.json`. Подчёркивание обязательно. Например, `test_override.tf` и `_override.tf.json` подходят, а `test-override.tf` не подходит.

`.terraformrc` и `terraform.rc` — только эти два имени. В первом случае точка стоит в начале, во втором — перед `rc`.

Проверил через `git check-ignore -v`. Внутри `terraform` для `dev.tfvars` и `terraform.tfstate.backup` Git показал соответствующие правила. Для `main.tf` и `.terraform.lock.hcl` совпадений нет.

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
