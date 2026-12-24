# Домашнее задание к занятию «Ветвления в Git» - Нефедов Александр


Задание 1
<details>

Ветвление, merge и rebase.

Создайте в каталоге branching два скрипта, merge.sh и rebase.sh, для вывода параметров запуска.

От коммита `prepare for merge and rebase` создайте ветки git-merge и git-rebase. В git-merge измените merge.sh, в main и git-rebase внесите разные изменения в rebase.sh.

Слейте git-merge с main. Для git-rebase выполните интерактивный rebase на main, объедините два коммита с помощью fixup и разрешите конфликты.

Обновите git-rebase в репозитории и слейте её с main простой перемоткой.

В качестве результата приложите ссылки на файл с ответом и граф веток.

---
</details>

Изначально [merge.sh](branching/merge.sh) и [rebase.sh](branching/rebase.sh) были одинаковые. В цикле использовался `"$*"`, из-за этого все переданные параметры выводились одной строкой.

Обе ветки создал от коммита `034989f prepare for merge and rebase`.

В git-merge сначала заменил `"$*"` на `"$@"`, затем переделал цикл на while с использованием shift. На каждой итерации выводится первый аргумент, после shift его место занимает следующий.

```text
117d21f merge: @ instead *
2fbe10f merge: use shift
```

В main изменил rebase.sh, добавил вывод номера параметра и разделитель `=====`. В git-rebase в этом же месте сначала указал `Parameter:`, затем `Next parameter:`.

При выполнении `git merge git-merge` конфликтов не было, т.к. в ветках менялись разные файлы. У коммита слияния `4a032cf` два родителя, `aa3e933` и `2fbe10f`.

![Ветки до и после git merge](img/before.png)

Далее перешёл в git-rebase и выполнил `git rebase -i main`. Для второго коммита указал fixup.

```text
pick 00abc12 git-rebase 1
fixup 1baee26 git-rebase 2
```

При переносе первого коммита получил конфликт в branching/rebase.sh. В обеих ветках изменена одна и та же строка. Оставил вариант из main.

```bash
    echo "\$@ Parameter #$count = $param"
```

![Первый конфликт в rebase.sh](img/conflict.png)

После `git add branching/rebase.sh` разницы с main уже не было. Поэтому сохранил первый коммит пустым через `git commit --allow-empty -C 00abc12`, чтобы к нему применился fixup.

После `git rebase --continue` получил второй конфликт. В этот раз оставил строку из git-rebase.

```bash
    echo "Next parameter: $param"
```

Ещё раз выполнил `git add branching/rebase.sh` и `git rebase --continue`. Вместо двух коммитов получился один `d815097 git-rebase 1`.

![Второй конфликт и завершение rebase](img/resolve.png)

Обычный push в локальную копию репозитория был отклонён с ошибкой `non-fast-forward`. До rebase ветка указывала на `1baee26`, а в новой истории этого коммита уже нет.

Обновил только ветку git-rebase с проверкой старого состояния и вернулся в main.

```bash
git push --force-with-lease origin git-rebase
git switch main
git merge --ff-only git-rebase
```

В результате main переместилась с `4a032cf` на `d815097`. Дополнительного коммита слияния не было.

![Отказ при обычном push, fast-forward и итоговый граф](img/after.png)

Граф репозитория — [GitHub Network](https://github.com/ffsprod/8-03-homework/network) и [GitLab, ветка 02-03](https://gitlab.com/ffsprod/8-03-homework/-/network/02-03).

На графе в GitLab видно, что `git-merge` вошла в `main` отдельным коммитом слияния. После перемотки `main` и `git-rebase` указывают на один коммит `d815097`.

![Ветки git-merge, git-rebase и main на графе GitLab](img/network.png)

Для проверки передал скриптам три параметра, второй с пробелом. В исходном варианте получил одну строку. После изменений merge.sh вывел три пронумерованных параметра, а rebase.sh вывел каждый с подписью `Next parameter:` и в конце добавил разделитель. В обоих случаях «два слова» остались одним параметром.

![Проверка скриптов с аргументом из двух слов](img/args.png)
