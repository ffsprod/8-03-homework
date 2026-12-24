# Домашнее задание к занятию «Инструменты Git» - Нефедов Александр


Задание 1
<details>

Склонируйте [репозиторий](https://github.com/hashicorp/terraform) с исходным кодом Terraform.

Найдите полный хеш и комментарий коммита, хеш которого начинается на `aefea`.

Какому тегу соответствует коммит `85024d3`?

Сколько родителей у коммита `b8d720`? Напишите их хеши.

Перечислите хеши и комментарии всех коммитов, которые были сделаны между тегами v0.12.23 и v0.12.24.

Найдите коммит, в котором была создана функция `func providerSource`.

Найдите все коммиты, в которых была изменена функция `globalPluginDirs`.

Кто автор функции `synchronizedWriters`?

В качестве решения ответьте на вопросы и опишите, как были получены эти ответы.

---
</details>

Склонировал [репозиторий Terraform](https://github.com/hashicorp/terraform) с ключом `--bare`. Для проверки истории достаточно самих объектов Git.

1. Полный хеш и комментарий получил командой `git show -s --format="%H %s" aefea`.

```text
aefead2207ef7e2aa5dc81a34aedf0cad4c32545 Update CHANGELOG.md
```

2. Коммит `85024d3` соответствует тегу `v0.12.23`. Проверил через `git describe --tags --exact-match 85024d3`.

3. У коммита `b8d720` два родителя. Это слияние pull request #23916. Команда `git show -s --format="%P" b8d720` вывела оба хеша.

```text
56cd7859e05c36c06b56d013b55a252d0bb7e158
9ea88f22fc6269854151c571162c5bcf958bee2b
```

4. Для сравнения тегов использовал `git log --format="%H %s" v0.12.23..v0.12.24`.

Получил 10 коммитов. В этот диапазон попал сам релиз v0.12.24. Если считать строго между двумя релизами, получается 9 коммитов со второй строки.

```text
33ff1c03bb960b332be3af2e333462dde88b279e v0.12.24
b14b74c4939dcab573326f4e3ee2a62e23e12f89 [Website] vmc provider links
3f235065b9347a758efadc92295b540ee0a5e26e Update CHANGELOG.md
6ae64e247b332925b872447e9ce869657281c2bf registry: Fix panic when server is unreachable
5c619ca1baf2e21a155fcdb4c264cc9e24a2a353 website: Remove links to the getting started guide's old location
06275647e2b53d97d4f0a19a0fec11f6d69820b5 Update CHANGELOG.md
d5f9411f5108260320064349b757f55c09bc4b80 command: Fix bug when using terraform login on Windows
4b6d06cc5dcb78af637bbb19c198faff37a066ed Update CHANGELOG.md
dd01a35078f040ca984cdd349f18d0b67e486c35 Update CHANGELOG.md
225466bc3e5f35baa5d07197bbc079345b77525e Cleanup after v0.12.23 release
```

![Хеш, тег, родители и история между релизами](img/tf-info.png)

Для поиска функций сначала посмотрел, в каких файлах менялись их объявления.

```bash
git log --name-status -G'^func (providerSource|globalPluginDirs|synchronizedWriters)\(' HEAD -- '*.go'
```

5. Функция `providerSource` появилась в [коммите 8c928e8](https://github.com/hashicorp/terraform/commit/8c928e83589d90a031f811fae52a81be7153e82f).

```text
8c928e83589d90a031f811fae52a81be7153e82f main: Consult local directories as potential mirrors of providers
```

Искал именно объявление функции с помощью `git log -S'func providerSource(' -- provider_source.go`. Через `git show 8c928e8 -- provider_source.go` проверил, что в этом коммите добавлен сам файл с функцией.

6. Поиск `git log --oneline -S'func globalPluginDirs(' -- plugins.go` показал добавление функции и удаление её старого объявления. Чтобы увидеть изменения внутри функции, выполнил `git log -s --format="%H %s" -L :globalPluginDirs:plugins.go 7c4aeac5^`.

Получилось пять коммитов, включая создание функции.

```text
78b12205587fe839f10d946ea3fdc06719decb05 Remove config.go and update things using its aliases
52dbf94834cb970b510f2fba853a5b49ad9b1a46 keep .terraform.d/plugins for discovery
41ab0aef7a0fe030e84018973a64135b11abcd70 Add missing OS_ARCH dir to global plugin paths
66ebff90cdfaa6938f26f908c7ebad8d547fea17 move some more plugin search path logic to command
8364383c359a6b738a436d1b7745ccdce178df47 Push plugin discovery down into command package
```

Версию `7c4aeac5^` взял потому, что это состояние файла перед переносом. В [коммите 7c4aeac5](https://github.com/hashicorp/terraform/commit/7c4aeac5f30aed09c5ef3198141b033eea9912be) файл перенесли в `internal/command/cliconfig/plugins.go`, а функция стала называться `GlobalPluginDirs` с большой буквы.

Проверил и по новому имени через `git log -s --oneline -L :GlobalPluginDirs:internal/command/cliconfig/plugins.go`. К списку выше добавился сам перенос.

```text
7c4aeac5f30aed09c5ef3198141b033eea9912be stacks: load credentials from config file on startup (#35952)
```

7. Автор функции `synchronizedWriters` — Martin Atkins.

```bash
git log --format="%h %an %s" -S'func synchronizedWriters(' -- synchronized_writers.go
```

```text
bdfea50cc8 James Bardin remove unused
5ac311e2a9 Martin Atkins main: synchronize writes to VT100-faker on Windows
```

Проверил изменения через `git show 5ac311e2a9` и `git show bdfea50cc8`. В [первом коммите](https://github.com/hashicorp/terraform/commit/5ac311e2a91e381e2f52234668b49ba670aa0fe5) Martin Atkins добавил файл с функцией, а позже James Bardin его удалил.

![Поиск по объявлениям функций и история globalPluginDirs](img/tf-func.png)
