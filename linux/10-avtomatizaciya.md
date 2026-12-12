---
title: "Автоматизация"
module: 10
status: draft
language: ru
tags: [linux, bash, scripts, shellcheck, cron, crontab, systemd, timer, automation, set-euo-pipefail]
interactive: "[[10-avtomatizaciya.html]]"
created: 2026-12-10
---

# Модуль 10 · Автоматизация

> Интерактивная версия с играми: [[10-avtomatizaciya.html]] (открывается двойным кликом, без интернета).
> Хаб курса: [[README|Linux: как устроена система]].

Лень — двигатель админского прогресса: один раз написал скрипт — и больше никогда не делаешь руками. Bash-скрипты, cron и systemd-таймеры превращают рутину в фон. Действие руками больше двух раз — кандидат в автоматизацию.

## Содержание

1. [Основы bash-скриптов](#основы-bash-скриптов)
2. [Жизнь скрипта: шесть станций](#жизнь-скрипта-шесть-станций)
3. [Шаблон боевого скрипта](#шаблон-боевого-скрипта)
4. [cron: расписание задач](#cron-расписание-задач)
5. [systemd-юниты и таймеры](#systemd-юниты-и-таймеры)
6. [Что автоматизировать первым](#что-автоматизировать-первым)
7. [Источники](#источники)
8. [Словарик сокращений](#словарик-сокращений)

---

## Основы bash-скриптов

```bash
#!/usr/bin/env bash          # shebang: КЕМ выполнять (всегда первая строка)
set -euo pipefail            # -e стоп на ошибке; -u ошибка на пустой переменной; pipefail ловит провал в пайпе

NAME="мир"                   # присваивание БЕЗ пробелов вокруг =
echo "Привет, $NAME"         # двойные кавычки подставляют переменные, одинарные — нет
echo "Файлов: $(ls | wc -l)" # $() — результат команды

if [[ -f /etc/hosts ]]; then echo "есть"; fi   # -f файл, -d каталог, -z пусто
for f in *.txt; do echo "$f"; done             # glob безопаснее парсинга ls
while read -r line; do echo "$line"; done < file

myfunc(){ echo "аргумент: $1"; }
myfunc "привет"
exit 0                       # 0 = успех, 1–255 = ошибки
```

Магические переменные: `$1 $2` — аргументы, `$@` — все, `$#` — количество, `$?` — код возврата последней команды, `$$` — PID скрипта, `$!` — PID последнего фонового процесса.

> [!warning] Кавычки — не косметика
> `rm -rf $DIR/` при пустой DIR превращается в `rm -rf /`. Всегда `"$VAR"`, и `set -u` ловит неинициализированные переменные до беды. Вывод `ls` не парсить — только glob или `find -print0`.

## Жизнь скрипта: шесть станций

1. **Написан**: shebang первой строкой; храни в ~/bin или /usr/local/bin (они в PATH — модуль 02).
2. **shellcheck**: статический анализ до запуска (`apt install shellcheck`) — ловит 90% граблей; `bash -n` — хотя бы синтаксис.
3. **chmod +x**: новый файл rw-r--r-- (модуль 05), без бита x не запустится; альтернатива — явный `bash script.sh`.
4. **Ручной прогон**: `bash -x script.sh` — трассировка, каждая команда печатается перед выполнением. Необкатанный скрипт в cron не ставят.
5. **exit-код**: 0 успех; `trap 'echo "падение: строка $LINENO" >&2' ERR` — ловушка с номером строки.
6. **crontab/таймер**: автоматический запуск с логом.

## Шаблон боевого скрипта

```bash
#!/usr/bin/env bash
set -euo pipefail
trap 'echo "ОШИБКА на строке $LINENO (код $?)" >&2' ERR

SRC="/home"; DST="/backup/$(date +%F)"
LOG="/var/log/backup.log"

[[ -d "$SRC" ]] || { echo "нет $SRC" >&2; exit 1; }
mkdir -p "$DST"                      # -p: идемпотентно, не падает если есть
rsync -a --delete "$SRC/" "$DST/"    # только изменения (модуль 09)

echo "$(date '+%F %T') OK: бэкап $DST" >> "$LOG"
exit 0
```

Идемпотентность: повторный запуск не должен ломать — `mkdir -p`, `rsync` вместо `cp`, проверки `-f/-d`. Скрипт может перезапуститься после сбоя.

## cron: расписание задач

```bash
crontab -e    # редактировать свои задачи (sudo crontab -e — root)
crontab -l    # список задач
```

Формат: `минута час день-месяца месяц день-недели команда`

| Запись | Значение |
|--------|----------|
| `0 3 * * *` | каждую ночь в 03:00 |
| `*/15 * * * *` | каждые 15 минут |
| `30 8 * * 1-5` | по будням в 08:30 |
| `0 0 1 * *` | первое число каждого месяца в полночь |
| `@reboot` | один раз при загрузке (для сервисов лучше systemd!) |

Гигиена cron:

- **абсолютные пути везде**: cron живёт с куцым PATH (/usr/bin:/bin);
- **лог**: `>> /var/log/x.log 2>&1` — без 2>&1 stderr молча теряется;
- **двойной запуск**: `flock -n /tmp/x.lock /usr/local/bin/x.sh` — если прошлый ещё работает, новый не стартует;
- **проверка**: `grep CRON /var/log/syslog` — запускалась ли задача вообще.

## systemd-юниты и таймеры

cron — «выполнил и забыл» без контроля. Для сервисов и умных расписаний — systemd (модуль 06):

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Ежедневный бэкап
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
User=backup
```

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Ночной запуск бэкапа

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
systemctl list-timers            # все таймеры + следующие запуски
journalctl -u backup.service     # лог конкретной задачи
```

Почему таймер круче cron-строки: `Persistent=true` догоняет пропущенный запуск (машина спала/была выключена); лог в journal с кодами возврата; зависимости и песочница (User=, After=); для долгоживущих процессов — `Restart=always`.

## Что автоматизировать первым

1. Бэкапы (модуль 09): restic/rsync по таймеру.
2. Уборка: journalctl --vacuum, apt clean, docker prune — раз в неделю.
3. Обновления безопасности: unattended-upgrades (модуль 07).
4. Мониторинг диска: df + уведомление (mail/telegram) при >90%.
5. Деплой своих проектов: сборка + rsync + restart сервиса одной командой.

## Источники

- Bash Guide — Greg's Wiki: <https://mywiki.wooledge.org/BashGuide>
- bash(1) — man: <https://man7.org/linux/man-pages/man1/bash.1.html>
- ShellCheck — статический анализатор: <https://www.shellcheck.net/>
- crontab(5) — man формата: <https://man7.org/linux/man-pages/man5/crontab.5.html>
- systemd.timer(5) — man таймеров: <https://man7.org/linux/man-pages/man5/systemd.timer.5.html>
- Advanced Bash-Scripting Guide: <https://tldp.org/LDP/abs/html/>

## Словарик сокращений

| Термин | Значение |
|--------|----------|
| shebang (#!) | Первая строка скрипта: каким интерпретатором выполнять |
| set -euo pipefail | Предохранители: стоп на ошибке, ошибка на пустой переменной, провал пайпа виден |
| $? | Код возврата последней команды: 0 успех |
| trap | Ловушка сигнала/ошибки: `trap … ERR`, `trap … EXIT` |
| shellcheck | Линтер bash-скриптов: ловит грабли до запуска |
| bash -x | Трассировка: печатает каждую команду перед выполнением |
| идемпотентность | Повторный запуск не ломает: mkdir -p, rsync, проверки |
| cron / crontab | Демон расписаний / таблица задач пользователя |
| flock | Блокировка от двойного запуска задачи |
| 2>&1 | Направить stderr туда же, куда stdout (в лог) |
| systemd timer | Расписание systemd: Persistent догоняет пропуски, лог в journal |
| Type=oneshot | Юнит «выполнил задачу и вышел» (для скриптов по расписанию) |
| Restart=always | Автоперезапуск долгоживущего сервиса при падении |
| list-timers | Список таймеров systemd с датами следующих запусков |
