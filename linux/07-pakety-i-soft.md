---
title: "Пакеты и софт"
module: 7
status: draft
language: ru
tags: [linux, apt, packages, repositories, dnf, pacman, ppa, unattended-upgrades, supply-chain]
interactive: "[[07-pakety-i-soft.html]]"
created: 2026-12-10
---

# Модуль 07 · Пакеты и софт

> Интерактивная версия с играми: [[07-pakety-i-soft.html]] (открывается двойным кликом, без интернета).
> Хаб курса: [[README|Linux: как устроена система]].

В Linux программы не «качают с сайта»: пакетный менеджер берёт их из проверенного репозитория, сам разруливает зависимости и обновляет. `apt install` заменяет поисковик, антивирус и установщик сразу. Каталог /usr — из [[03-faylovaya-sistema|модуля 03]], sudo — из [[05-prava-i-polzovateli|модуля 05]].

## Содержание

1. [apt: базовые команды](#apt-базовые-команды)
2. [Как устроена установка пакета](#как-устроена-установка-пакета)
3. [Репозитории и цепочка доверия](#репозитории-и-цепочка-доверия)
4. [PPA и сторонние источники](#ppa-и-сторонние-источники)
5. [Другие семейства: dnf, pacman](#другие-семейства-dnf-pacman)
6. [Сборка из исходников](#сборка-из-исходников)
7. [Обновления и гигиена](#обновления-и-гигиена)
8. [Источники](#источники)
9. [Словарик сокращений](#словарик-сокращений)

---

## apt: базовые команды

```bash
sudo apt update          # скачать СВЕЖИЕ ИНДЕКСЫ (НЕ обновляет софт!)
sudo apt upgrade         # обновить установленные пакеты
apt search nginx         # найти пакет
apt show nginx           # карточка: версия, зависимости, размер
sudo apt install nginx   # поставить + зависимости
sudo apt remove nginx    # удалить (конфиги останутся)
sudo apt purge nginx     # удалить вместе с конфигами
sudo apt autoremove      # вымести осиротевшие зависимости
sudo apt clean           # очистить кэш .deb (/var/cache/apt)
apt list --upgradable    # что можно обновить
sudo apt --fix-broken install  # починить прерванную установку
```

**Мантра:** сначала `update` (узнать, что нового), потом `upgrade` (поставить новое).

## Как устроена установка пакета

Шесть стадий `apt install nginx`:

1. **Resolver**: строит дерево зависимостей (nginx → libssl, libpcre2, zlib…), проверяет конфликты, показывает план `[Y/n]`.
2. **Скачивание**: .deb-файлы с ближайшего зеркала в /var/cache/apt/archives, проверка GPG-подписи индекса.
3. **dpkg распаковывает**: бинарники → /usr/sbin, конфиги → /etc/nginx, библиотеки → /usr/lib. Все файлы учтены: `dpkg -L nginx` — список.
4. **postinst-скрипт**: создаёт системного пользователя nginx (без права входа), регистрирует systemd-юнит, включает автозапуск.
5. **Готово**: `nginx -v`, `systemctl status nginx` — active.
6. **Учёт**: система знает, что установлено из репо — обновления придут сами.

Полезно знать: `dpkg -S /usr/bin/что` — какой пакет дал файл; `apt-file search файл` — в каком пакете файл (пакет apt-file).

## Репозитории и цепочка доверия

Уровни доверия источников (сверху вниз):

| Источник | Доверие | Заметки |
|----------|---------|---------|
| Официальные репо (main/universe) | максимальное | собраны мейнтейнерами дистрибутива, подписаны |
| Репо вендора (nginx, docker, vscode) | высокое | свежие версии от авторов; подключаются со своим GPG-ключом |
| Проверенные PPA (git-core, graphics-drivers) | среднее | известные мейнтейнеры, но формально «кто угодно» |
| Случайные PPA / .deb из гугла | низкое | postinst-скрипт выполняется от root — «выполнить не читая» |
| `curl … \| bash` | лотерея | если очень надо: скачать, ПРОЧЕСТЬ (less), потом запускать |

Цепочка доверия apt: **GPG-ключ репозитория** → подписанные индексы → проверенные .deb → учёт в dpkg. Ключи лежат в /etc/apt/keyrings, адреса — в /etc/apt/sources.list и sources.list.d/.

## PPA и сторонние источники

```bash
sudo add-apt-repository ppa:git-core/ppa   # добавить PPA (Ubuntu)
sudo apt update && sudo apt install git    # и ставить как обычно
sudo add-apt-repository --remove ppa:…     # убрать
```

PPA = Personal Package Archive на Launchpad: завести может кто угодно. Добавляй только известные и понимая зачем (обычно — свежая версия конкретной программы).

snap/flatpak — пакеты-«контейнеры» со своими зависимостями: работают на любом дистрибутиве, тяжелее обычных, живут в песочнице. flatpak — десктоп-приложения (Flathub), snap — спорный, но вездесущий (Ubuntu ставит chromium только так).

## Другие семейства: dnf, pacman

| Действие | Debian/Ubuntu (apt) | Fedora/RHEL (dnf) | Arch (pacman) |
|----------|--------------------|--------------------|----------------|
| Обновить индексы | apt update | dnf check-update | pacman -Sy |
| Обновить систему | apt upgrade | dnf upgrade | pacman -Syu |
| Установить | apt install X | dnf install X | pacman -S X |
| Удалить | apt remove X | dnf remove X | pacman -R X |
| Найти | apt search X | dnf search X | pacman -Ss X |
| Информация | apt show X | dnf info X | pacman -Si X |
| Кто дал файл | dpkg -S файл | dnf provides файл | pacman -F файл |

Полная таблица соответствий — Pacman/Rosetta в Arch Wiki (ссылка в источниках). Знание одного семейства переносится на другие на 90%.

Языковые менеджеры: pip (Python — только в venv, не в системный python!), npm (Node), cargo (Rust), go install. Они НЕ интегрированы с системным учётом пакетов — ставь в окружения проектов.

## Сборка из исходников

Когда пакета нет или нужна нестандартная конфигурация:

```bash
sudo apt build-dep программа    # зависимости для сборки (enable deb-src в sources.list)
sudo apt install build-essential  # gcc, make и базовый набор
./configure --prefix=/usr/local # проверка системы + Makefile
make -j$(nproc)                 # сборка на всех ядрах
sudo make install               # установка в /usr/local
# ЛУЧШЕ: sudo checkinstall — соберёт .deb, пакет станет на учёт apt
```

Минусы ручной сборки: обновления безопасности не приходят сами — ты становишься мейнтейнером. Используй только когда действительно нужно.

## Обновления и гигиена

- **unattended-upgrades** — автопатчи БЕЗОПАСНОСТИ в день выхода: `sudo dpkg-reconfigure unattended-upgrades`. На сервере без присмотра — обязательно.
- **Плановый upgrade** раз в неделю: `sudo apt update && sudo apt upgrade`.
- **Перед крупными обновлениями** — бэкап/снапшот ([[09-diski-logi-backup|модуль 09]]).
- **Уборка**: `apt autoremove` (сироты), `apt clean` (кэш .deb), `journalctl --vacuum-size=200M` (журнал).
- **Держать пакет на версии**: `sudo apt-mark hold nginx` (снять: `unhold`).
- Релизы Ubuntu: LTS каждые 2 года, поддержка 5 лет (+10 с Ubuntu Pro). Debian stable — консервативнее некуда, идеален для серверов.

> [!warning] «Обновления сломают»
> Миф из 2008-го. Необновляемая система — музей уязвимостей: эксплойты под закрытые дыры публикуются через дни после патча. Страховка от поломок — не отказ от обновлений, а бэкапы и снапшоты.

## Источники

- apt(8) — man-страница Debian: <https://manpages.debian.org/bookworm/apt/apt.8.en.html>
- Debian APT — wiki: <https://wiki.debian.org/Apt>
- Pacman/Rosetta — соответствие команд пакетных менеджеров: <https://wiki.archlinux.org/title/Pacman/Rosetta>
- Unattended-upgrades — Debian wiki: <https://wiki.debian.org/UnattendedUpgrades>
- Personal Package Archive — Wikipedia: <https://en.wikipedia.org/wiki/Personal_Package_Archive>

## Словарик сокращений

| Термин | Значение |
|--------|----------|
| Пакет (.deb/.rpm) | Архив с программой + метаданные: зависимости, скрипты установки |
| Репозиторий | Сервер с пакетами и подписанными индексами |
| Зависимости | Пакеты/библиотеки, необходимые программе для работы |
| Resolver | Модуль apt: строит дерево зависимостей и план установки |
| dpkg | Низкоуровневый установщик .deb в Debian-семействе |
| postinst | Скрипт пакета, выполняемый после распаковки (настройка) |
| GPG-подпись | Криптографическая проверка подлинности индексов и пакетов |
| PPA | Personal Package Archive: пользовательский репозиторий Launchpad |
| snap / flatpak | Универсальные пакеты-контейнеры со своими зависимостями |
| LTS | Long Term Support: релиз Ubuntu с 5+ годами поддержки |
| autoremove | Удаление пакетов, установленных как зависимости и больше не нужных |
| hold | Закрепление пакета на текущей версии (apt-mark hold) |
| build-essential | Мета-пакет: gcc, make и всё для сборки из исходников |
