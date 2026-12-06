---
title: "Пошагово: свой сервер и клиент"
module: 11
status: draft
language: ru
tags: [vpn, wireguard, vps, guide, ubuntu, practice, course]
created: 2026-11-25
interactive: "[[11-poshagovo-server-i-klient.html]]"
---

# Модуль 11 · Пошагово: свой сервер и клиент

> [!tip] Интерактивная версия
> Полная версия: откройте `vpn/11-poshagovo-server-i-klient.html` в браузере — та же инструкция с кнопками «Копировать» у каждого блока команд. Модули 10–11 — практические гайды: тот же стиль курса, но без игр.

Хаб курса: [[README|VPN: как это работает]] · Прошлый модуль: [[10-praktika-svoi-vpn]] · Это последний модуль курса 🎓

## Содержание

1. [Что понадобится](#что-понадобится)
2. [Часть А: сервер на VPS](#часть-а-сервер-на-vps)
3. [Часть Б: клиент](#часть-б-клиент)
4. [Часть В: проверка](#часть-в-проверка)
5. [Часть Г: типичные ошибки](#часть-г-типичные-ошибки)
6. [Гигиена и безопасность](#гигиена-и-безопасность)
7. [Итог](#итог)
8. [Словарик сокращений](#словарик-сокращений)
9. [Источники](#источники)

---

## Что понадобится

- **VPS (Virtual Private Server — арендованный сервер в дата-центре)** с Ubuntu 24.04 LTS (Long-Term Support — версия с долгой поддержкой) и root-доступом. Хватит 1 vCPU / 512 МБ RAM / 10 ГБ диска (критерии выбора — в модуле [[10-praktika-svoi-vpn]]).
- **SSH (Secure Shell — протокол удалённого управления по шифрованному каналу)**-клиент: в macOS и Linux уже встроен (`ssh` в терминале), для Windows подойдёт PowerShell или PuTTY.
- **20–30 минут** и внимательность: команды копируются целиком, а вот два значения в конфигах нужно заменить на свои — они помечены ⚠️.
- Все команды в части А выполняются **на сервере** (под root или через `sudo`), в части Б — **на твоих устройствах**.

Договорённость по тексту: `VPS_IP` — публичный IP (Internet Protocol — адрес в интернете) твоего сервера, `ИНТЕРФЕЙС` — имя его внешнего сетевого интерфейса (узнаем в шаге 3).

## Часть А: сервер на VPS

### Шаг 1. Подключение и обновление

Подключись к серверу и обнови пакеты:

```bash
ssh root@VPS_IP
```

```bash
apt update && apt upgrade -y
```

### Шаг 2. Установка WireGuard и инструментов

```bash
apt install -y wireguard iptables ufw qrencode curl
```

На Ubuntu 24.04 WireGuard ставится из стандартного репозитория: пакет `wireguard` тянет утилиты (`wg`, `wg-quick`), а сам протокол уже встроен в ядро Linux. `iptables` — для правил NAT (Network Address Translation — подмена адреса источника, модуль [[04-pochemu-menyaetsya-ip]]), `qrencode` — для QR-кода клиентского конфига, `ufw` — файрвол.

### Шаг 3. Узнать внешний интерфейс

Правила NAT в конфиге должны указывать на интерфейс, через который сервер выходит в интернет. Чаще всего это `eth0`, но бывает `ens3`, `enp1s0` и другие. Проверяем:

```bash
ip route get 1.1.1.1
```

**Ожидаемый результат** (пример):

```text
1.1.1.1 via 65.21.120.1 dev eth0 src 95.217.10.42 uid 0
```

Значение после `dev` — и есть твой `ИНТЕРФЕЙС`. Запомни его: он подставляется в шаг 5.

### Шаг 4. Сгенерировать ключи сервера

WireGuard не использует сертификаты — только пары ключей (модуль [[05-shifrovanie-i-kluchi]]). Генерируем пару сервера:

```bash
wg genkey | tee /etc/wireguard/server_private.key | wg pubkey > /etc/wireguard/server_public.key
chmod 600 /etc/wireguard/server_private.key /etc/wireguard/server_public.key
cat /etc/wireguard/server_public.key
```

Последняя команда выведет публичный ключ сервера — он понадобится клиенту (шаг 11). Приватный ключ не показывай никому и никуда не копируй, кроме конфига сервера.

### Шаг 5. Конфиг сервера wg0.conf

Создай конфиг:

```bash
nano /etc/wireguard/wg0.conf
```

Содержимое (⚠️ замени `SERVER_PRIVATE_KEY` на вывод `cat /etc/wireguard/server_private.key`, а `eth0` в двух строках — на свой `ИНТЕРФЕЙС` из шага 3):

```ini
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PreDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```

Сохрани: `Ctrl+O`, `Enter`, выйди: `Ctrl+X`. Закрой доступ посторонним:

```bash
chmod 600 /etc/wireguard/wg0.conf
```

Что здесь что (построчно):

- `Address = 10.8.0.1/24` — адрес сервера внутри туннельной сети; клиентам раздадим соседние (.2, .3, …).
- `ListenPort = 51820` — UDP (User Datagram Protocol — транспорт «без квитанций о доставке») порт WireGuard. Стандартный; если его блокируют — меняй на любой свободный (и не забудь файрвол).
- `PrivateKey` — приватный ключ сервера из шага 4.
- `%i` — wg-quick сам подставит имя интерфейса (`wg0`).
- `PostUp` — команды, которые выполнятся при поднятии туннеля: разрешить пересылку пакетов из туннеля (`FORWARD`) и включить маскарадинг — NAT наружу через твой `ИНТЕРФЕЙС`. Без этих двух правил сервер будет принимать трафик, но не выпускать его в интернет.
- `PreDown` — те же правила снять при остановке (симметрия обязательна, иначе правила будут накапливаться).

⚠️ Формат строгий: `Ключ = Значение`, команды в `PostUp`/`PreDown` разделяются точкой с запятой и пробелом (`;` + пробел), значение — одна строка. Лишние переносы строк внутри значения ломают парсинг (см. часть Г).

### Шаг 6. Включить IP-передачу (forwarding)

По умолчанию Linux не пересылает пакеты между интерфейсами — сервер должен это уметь:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-wireguard.conf
sysctl --system > /dev/null
sysctl net.ipv4.ip_forward
```

**Ожидаемый результат:**

```text
net.ipv4.ip_forward = 1
```

Файл в `/etc/sysctl.d/` гарантирует, что настройка переживёт перезагрузку.

### Шаг 7. Файрвол: сначала SSH, потом всё остальное

```bash
ufw allow OpenSSH
ufw allow 51820/udp
ufw enable
```

На вопрос при `enable` ответь `y`. ⚠️ Порядок критичен: если включить файрвол до разрешения SSH — тебя выкинет из сессии, и заходить придётся через веб-консоль (VNC — Virtual Network Computing — удалённый «экран» сервера) хостера.

Проверь:

```bash
ufw status verbose
```

**Ожидаемый результат:**

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW IN    Anywhere
51820/udp                  ALLOW IN    Anywhere
OpenSSH (v6)               ALLOW IN    Anywhere (v6)
51820/udp (v6)             ALLOW IN    Anywhere (v6)
```

Если у хостера есть ещё и внешний файрвол (панель управления), открой UDP 51820 и там.

### Шаг 8. Запуск и автозапуск

```bash
systemctl enable --now wg-quick@wg0
wg show
```

**Ожидаемый результат:**

```text
interface: wg0
  public key: 3Xic3a...= (твой публичный ключ сервера)
  private key: (hidden)
  listening port: 51820
```

Пиры (peers) пока не перечислены — клиентов ещё нет, это нормально. `systemctl enable` поднимет туннель автоматически после каждой перезагрузки VPS.

**Сервер готов.** ✅ Часть А закончена — переходи к клиенту.

## Часть Б: клиент

### Шаг 9. Ключи клиента (генерируем на сервере)

Проще всего выпустить конфиг клиента прямо на сервере и передать его на устройство через QR-код:

```bash
cd /etc/wireguard
wg genkey | tee client1_private.key | wg pubkey > client1_public.key
chmod 600 client1_private.key client1_public.key
```

### Шаг 10. Зарегистрировать клиента на сервере

Добавь в конец `/etc/wireguard/wg0.conf` блок пира (⚠️ замени `CLIENT1_PUBLIC_KEY` на вывод `cat /etc/wireguard/client1_public.key`):

```ini
[Peer]
PublicKey = CLIENT1_PUBLIC_KEY
AllowedIPs = 10.8.0.2/32
```

`AllowedIPs = 10.8.0.2/32` на сервере означает: «с этим ключом приходит трафик от адреса 10.8.0.2». Каждому следующему устройству — свой блок со своим адресом (.3, .4, …). Перезапусти туннель:

```bash
systemctl restart wg-quick@wg0
wg show
```

**Ожидаемый результат:**

```text
interface: wg0
  public key: 3Xic3a...=
  private key: (hidden)
  listening port: 51820

peer: AbCdEf...= (публичный ключ клиента)
  allowed ips: 10.8.0.2/32
```

Строки `latest handshake` пока нет — клиент ещё не подключался.

### Шаг 11. Конфиг клиента

Создай файл клиента (⚠️ три замены: `CLIENT1_PRIVATE_KEY` — из `cat /etc/wireguard/client1_private.key`; `SERVER_PUBLIC_KEY` — из `cat /etc/wireguard/server_public.key`; `VPS_IP` — адрес твоего сервера):

```bash
nano /etc/wireguard/client1.conf
```

```ini
[Interface]
PrivateKey = CLIENT1_PRIVATE_KEY
Address = 10.8.0.2/32
DNS = 1.1.1.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = VPS_IP:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

Построчно:

- `Address = 10.8.0.2/32` — адрес этого устройства в туннеле (ровно тот, что прописан в `AllowedIPs` пира на сервере).
- `DNS = 1.1.1.1` — **обязательная строка**: DNS (Domain Name System — «телефонная книга интернета») пойдёт через туннель к Cloudflare. Без неё запросы останутся у домашнего провайдера — та самая DNS-утечка из модуля [[09-utechki-i-ogranicheniya]].
- `Endpoint = VPS_IP:51820` — куда стучаться.
- `AllowedIPs = 0.0.0.0/0` — «весь IPv4-трафик через туннель» (полный туннель, модуль [[03-tunnel-i-perehvat-trafika]]).
- `PersistentKeepalive = 25` — пакеты-«пинги» каждые 25 секунд: без них NAT роутера или мобильной сети «забудет» туннель, и он отвалится при первом же входящем пакете.

### Шаг 12. QR-код и установка на устройства

QR (Quick Response — «быстрый отклик», квадратный штрихкод) — самый удобный способ перенести конфиг на телефон, не пересылая ключи через мессенджеры:

```bash
qrencode -t ansiutf8 < /etc/wireguard/client1.conf
```

В терминале появится QR-код. Дальше по устройствам:

- **iPhone / iPad**: WireGuard из App Store → `+` → «Сканировать QR-код».
- **Android**: WireGuard из Play Market или F-Droid → `+` → «Сканировать из QR-кода».
- **macOS**: вариант 1 — приложение WireGuard из App Store (импорт файла `.conf` или zip). Вариант 2 — CLI (Command Line Interface — командная строка): `brew install wireguard-tools`, затем `sudo wg-quick up ~/client1.conf` (выключение: `sudo wg-quick down ~/client1.conf`; файл скопируй с сервера через `scp`).
- **Windows**: установщик с [wireguard.com/install](https://www.wireguard.com/install/) → «Add Tunnel» → вставить содержимое `client1.conf` → Activate.
- **Linux**: `apt install -y wireguard`, затем `sudo wg-quick up ./client1.conf`. Если DNS не подхватился — докупи `apt install -y resolvconf` (wg-quick применяет строку `DNS =` через него).

### Шаг 13. Подключение

В приложении — переключатель в положение «включено». В терминале:

```bash
sudo wg-quick up ~/client1.conf   # macOS/Linux CLI
wg show                            # статус
```

**Ожидаемый результат** (`wg show` на клиенте):

```text
interface: wg0
  public key: ...
  private key: (hidden)
  listening port: ...

peer: 3Xic3a...=
  endpoint: VPS_IP:51820
  allowed ips: 0.0.0.0/0
  latest handshake: 12 seconds ago
  transfer: 1.2 MiB received, 340 KiB sent
```

Ключевой признак здоровья — `latest handshake` с недавним временем (обновляется каждые ~2 минуты) и ненулевой `transfer`.

## Часть В: проверка

Работает — не значит работает **правильно**. Проверяем по чек-листу из модуля 09:

1. **IP подменился?** С клиента:

   ```bash
   curl ifconfig.me
   ```

   С включённым туннелем — IP твоего VPS. С выключенным — IP домашнего провайдера. Совпало с VPS — поздравляю, ты «из дата-центра» (модуль [[04-pochemu-menyaetsya-ip]]).

2. **DNS не протекает?** Открой browserleaks.com/dns с включённым VPN: резолвер должен определяться как Cloudflare (1.1.1.1), а не твой провайдер.

3. **WebRTC не светит настоящий IP?** browserleaks.com/webrtc: публичный IP — адрес VPS (или пусто), локальные — вида `*.local`.

4. **Туннель жив с обеих сторон?** На сервере `wg show`: у пира появились `latest handshake` и `transfer`.

5. **Скорость приемлемая?** Любой спидтест. Просадка 10–30% — норма (шифрование и лишний прыжок), в разы медленнее — смотри MTU и локацию VPS (часть Г).

## Часть Г: типичные ошибки

| Симптом | Причина | Лечение |
|---|---|---|
| `Line unrecognized: PostUp=...` при запуске | строки `PostUp`/`PreDown` повреждены при копировании (слиплись пробелы, перенос строки внутри значения) | перепиши строки вручную: `PostUp = iptables ...; iptables -t nat ...` — ровно как в шаге 5 |
| `Warning: AllowedIP has nonzero host part: 10.8.0.2/24` | неверная маска: для одного устройства нужен `/32`, а не `/24` | `[Peer]` на сервере: `AllowedIPs = 10.8.0.2/32`; `Address` клиента: `10.8.0.2/32` |
| Клиент подключён (`handshake` есть), но сайты не открываются | не включён forwarding или NAT указан не для того интерфейса | `sysctl net.ipv4.ip_forward` должно быть `= 1`; в `PostUp` стоит твой `ИНТЕРФЕЙС` из шага 3 (проверка: `ip route get 1.1.1.1`) |
| `handshake` не появляется вообще | UDP-порт не доходит до сервера | `ufw status`; внешний файрвол в панели хостера; провайдер режет UDP → поменяй `ListenPort` (например, на 443/udp) и добавь его в `ufw` |
| После `ufw enable` SSH отвалился | файрвол включён до разрешения SSH | заходи через веб-консоль (VNC) хостера → `ufw disable` → `ufw allow OpenSSH` → `ufw enable` |
| Сайты открываются, но browserleaks/dns показывает провайдера | в конфиге клиента нет `DNS =` | добавь `DNS = 1.1.1.1` в `[Interface]` клиента, переподключи туннель |
| Часть трафика идёт мимо VPN | дома есть IPv6, а туннель только IPv4 | выключи IPv6 на адаптере устройства (macOS: System Settings → Wi-Fi → Details → TCP/IP → Configure IPv6 → Link-local only; Windows: свойства адаптера → снять галку IPv6) или настрой IPv6-туннель отдельной задачей |
| Страницы подвисают, большие загрузки рвутся | MTU (Maximum Transmission Unit — максимальный размер пакета) туннеля 1420 не влезает в канал | в `[Interface]` клиента добавь `MTU = 1280`, переподключи |
| После ребута VPS туннель не поднялся | не включён автозапуск | `systemctl enable wg-quick@wg0`; диагностика: `systemctl status wg-quick@wg0` и `journalctl -u wg-quick@wg0 -n 30` |
| Работало, потом перестало на мобильном | NAT оператора «забыл» туннель | в конфиге клиента `PersistentKeepalive = 25` |

## Гигиена и безопасность

- **Права**: `chmod 600` на все файлы в `/etc/wireguard/` — приватные ключи читаются только root.
- **Бэкап**: сохрани `/etc/wireguard/` (ключи + конфиги) в зашифрованный архив вне сервера. Потеряешь приватный ключ сервера — пересоздавай всё.
- **Каждому устройству — своя пара ключей.** Общий ключ на телефон и ноутбук «чтобы быстрее» ломает учёт (`AllowedIPs` на сервере привязан к ключу) и гигиену отзыва.
- **Отзыв устройства**: `wg set wg0 peer <ПУБЛИЧНЫЙ_КЛЮЧ> remove` плюс удалить его блок `[Peer]` из `wg0.conf` (иначе вернётся при рестарте).
- **Обновления**: `unattended-upgrades` включены по умолчанию в Ubuntu Server; раз в месяц заглядывай `apt update && apt upgrade -y`.
- **Приватный ключ клиента** — на устройстве и больше нигде: ни в облаке, ни в чатах, ни в «поддержку».

## Итог

Поздравляю — ты повторил весь курс руками: сгенерировал ключи ([[05-shifrovanie-i-kluchi]]), поднял туннель на UDP ([[06-protokoly-vpn]]), построил архитектуру «road warrior» ([[07-arhitektury-vpn]]), включил NAT на выходе ([[04-pochemu-menyaetsya-ip]]) и проверил утечки ([[09-utechki-i-ogranicheniya]]). Твой единственный посредник теперь — ты сам: ни логов, ни «партнёрских» вставок рекламы, ни юрисдикционных сюрпризов коммерческих провайдеров. Осталось настроить остальные устройства по шагам 9–12 (каждому — свой адрес и ключ) и не забывать про гигиену. Курс завершён 🎓

## Словарик сокращений

| Сокращение | Расшифровка | По-простому |
|---|---|---|
| VPN | Virtual Private Network | приватный туннель (модуль 01) |
| VPS | Virtual Private Server | арендованный сервер в дата-центре |
| SSH | Secure Shell | удалённая консоль по шифрованному каналу |
| ОС | Операционная система | Ubuntu / Debian / macOS / … |
| LTS | Long-Term Support | версия ОС с долгой поддержкой |
| IP | Internet Protocol | адрес в интернете |
| DNS | Domain Name System | телефонная книга интернета |
| UDP | User Datagram Protocol | быстрый транспорт «без квитанций» |
| NAT | Network Address Translation | подмена адреса источника (модуль 04) |
| MTU | Maximum Transmission Unit | максимальный размер пакета канала |
| QR | Quick Response | квадратный штрихкод |
| CLI | Command Line Interface | командная строка |
| VNC | Virtual Network Computing | удалённый «экран» сервера |
| RAM | Random Access Memory | оперативная память |
| vCPU | virtual CPU | виртуальное процессорное ядро |
| scp | secure copy | копирование файлов поверх SSH |

## Источники

- [WireGuard Quickstart](https://www.wireguard.com/quickstart/) — каноническая инструкция от автора протокола
- [WireGuard Install](https://www.wireguard.com/install/) — официальные пакеты и приложения для всех платформ
- [wg-quick(8) — man page](https://man.archlinux.org/man/wg-quick.8.en) — формат конфигов, PostUp/PreDown, DNS, MTU
- [wg(8) — man page](https://man.archlinux.org/man/wg.8.en) — управление интерфейсом и пирами
- [WireGuard — ArchWiki](https://wiki.archlinux.org/title/WireGuard) — разбор настроек, IPv6, форвардинг, типичные проблемы
- [WireGuard — Wikipedia](https://en.wikipedia.org/wiki/WireGuard) — устройство протокола и аудиты
- [BrowserLeaks — DNS test](https://browserleaks.com/dns) и [WebRTC test](https://browserleaks.com/webrtc) — проверка утечек после настройки
- [ifconfig.me](https://ifconfig.me) — «какой у меня IP» для проверки подмены адреса
