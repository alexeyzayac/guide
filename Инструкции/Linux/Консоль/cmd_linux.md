# Шпаргалка по командам Linux

## Первые шаги

Откройте приложение «Терминал». Когда появится приглашение к вводу, напечатайте первую команду и нажмите Enter. Затем по очереди выполните следующие. Копировать символ приглашения `$` не нужно. Строки с `#` — комментарии.

```bash
# Узнать, в какой папке вы находитесь
pwd
# Показать календарную дату
date +%F
# Напечатать приветствие
echo 'Терминал работает'
```

Сначала появится путь, начинающийся с `/`, затем дата вида `2026-04-01` и строка `Терминал работает`. Когда приглашение появилось снова, команда завершилась и можно вводить следующую.

### Команда date

```console
$ date
Ср 01 апр 2026 15:59:28 MSK

$ date +%Y:%m:%d
2026:04:01

$ date +%D
04/01/26

$ date +%H:%M:%S
16:03:03

$ date +%Z
MSK
```

---

### Команда seq

```console
$ seq 1 5
1
2
3
4
5

$ seq 1 0.5 2
1,0
1,5
2,0

$ seq -s/ 1 5
1/2/3/4/5

$ seq -s: 2 4 12
2:6:10

$ seq -w 1 4 10
01
05
09
```

---

### Команда echo

```console
$ echo {10..01}
10 09 08 07 06 05 04 03 02 01

$ echo {1..1000..100}
1 101 201 301 401 501 601 701 801 901

$ echo {01..1000..100}
0001 0101 0201 0301 0401 0501 0601 0701 0801 0901

$ echo {A..Z}
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
```

---

### Команда tr

```console
$ echo {A..Z} | tr -d " "
ABCDEFGHIJKLMNOPQRSTUVWXYZ

$ echo {A..D} | tr " " "\n"
A
B
C
D
```

---

### Команда ls

```console
$ alias ll
alias ll='ls -AlhF --color'

$ ll
итого 0
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file2
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file3
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file4
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file5
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file7

$ ll file[2..7]
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file2
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file7

$ ll file[2-7]
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file2
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file3
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file4
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file5
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file7

$ ll file{2..7}
ls: невозможно получить доступ к 'file6': Нет такого файла или каталога
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file2
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file3
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file4
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file5
-rw-rw-r-- 1 user-host user-host 0 апр  1 17:37 file7


$ ll file{2-7}
ls: невозможно получить доступ к 'file{2-7}': Нет такого файла или каталога
```

## 💡 Практика

Конструкции с фигурными скобками раскрывает Bash. Кавычки сохраняют их как обычный текст. Для примеров, которые должны повторяться на разных системах, задавайте формат даты и локаль явно.

```bash
printf '<%s>\n' {03..01}
printf '<%s>\n' '{03..01}'
LC_ALL=C seq -s ':' 2 2 8
date -u -d '@0' +%F
```

## Маршрут диагностики сервиса
Начните с наблюдаемого симптома и времени события. Проверьте состояние процесса, журнал, доступное место, память и слушающий сокет. В системе с systemd подставьте имя своей службы. Один и тот же сервис может называться по-разному в разных дистрибутивах.

```bash
unit=ssh.service
systemctl show "$unit" -p LoadState -p ActiveState -p SubState -p MainPID
journalctl -u "$unit" --since '30 minutes ago' --no-pager -n 100
df -h /var/log
free -h
ss -ltn
```

### Зафиксировать состояние перед изменением

Для сравнения двух замеров сохраняйте время и часовой пояс. Если приложение работает в контейнере, выясните, к какой системе относятся пути, PID и сетевые порты.

```bash
report=$(mktemp -d)
date -u +%FT%TZ > "$report/time"
ps -eo pid,ppid,stat,etime,comm > "$report/processes"
findmnt -rno TARGET,SOURCE,FSTYPE > "$report/mounts"
wc -l "$report/processes" "$report/mounts"
```

### Проверить резервную копию восстановлением

В учебном примере данные восстанавливаются в отдельный каталог. Для реального сервиса дополнительно проверяйте согласованность базы данных, права и возможность запустить приложение после восстановления.

```bash
lab=$(mktemp -d)
mkdir "$lab/source" "$lab/restore"
printf 'workers=4\n' > "$lab/source/app.conf"
tar -C "$lab/source" -czf "$lab/config.tgz" .
tar -tzf "$lab/config.tgz"
tar -C "$lab/restore" -xzf "$lab/config.tgz"
cmp "$lab/source/app.conf" "$lab/restore/app.conf"
```

### Узнать, откуда взялся исполняемый файл

Для Debian и Ubuntu путь из `PATH` и путь в базе пакетов могут различаться из-за символических ссылок. Проверяйте версию пакета и реальное расположение программы.

```bash
command -v awk
readlink -f "$(command -v awk)"
dpkg-query -S /usr/bin/sed
dpkg-query -W sed
```
