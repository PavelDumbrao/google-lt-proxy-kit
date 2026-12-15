# Китай (за GFW): Clash Verge Rev + цепочка через рабочий VPN и литовский прокси

Это дополнение к `AGENT.md`, `AGENT-MACOS.md` и `AGENT-WINDOWS.md` для учеников, которые находятся
в **материковом Китае** (Шэньчжэнь, Пекин, Шанхай и т. д., за Великим китайским файрволом — GFW).
Гонконг и Макао за GFW не сидят: там работает обычная схема из `AGENT.md`.

## Как понять, что нужен именно этот сценарий

- Ученик прямо сказал, что находится в Китае; **или**
- Прямой запрос `curl -s https://ipinfo.io/json` (при выключенном VPN) возвращает `"country": "CN"`; **или**
- После отключения прежнего VPN (Happ, Hiddify, v2rayN и т. п.) прямой `SOCKS5` до литовского прокси
  уходит в таймаут 20–25 с (хотя обычный интернет работает), либо на `google.com` / `chatgpt.com`
  в логе mihomo летят сбросы `read: connection reset by peer`.

## Почему стандартная схема (`full-lt` напрямую) в Китае не работает

Проверено на живом кейсе на macOS в материковом Китае (15.12.2026):

1. **GFW режет прямой незашифрованный `SOCKS5` наружу.** Пока выключен VPN ученика, `curl --proxy socks5h://...`
   висит до таймаута, даже если сам прокси полностью исправен.
2. **Переход на прямой `HTTP`-прокси не спасает:**
   - `HTTP CONNECT` отправляет домен назначения открытым текстом — GFW мгновенно рвёт соединения до
     Google, Gmail и ChatGPT пакетом RST (`read: connection reset by peer`);
   - В режиме `full-lt` весь фоновый трафик системы (Chrome, почта, Telegram и т. д.) валится в один
     резидентский прокси, и провайдер прокси (CyberYozh) начинает отвечать **`429 Too Many Requests`**
     (лимит одновременных соединений).
3. **DNS `8.8.8.8` и `1.1.1.1` напрямую в Китае заблокированы.** Без китайских `default-nameserver` и
   `proxy-server-nameserver` ядро не может зарезолвить даже адрес самого VPN-сервера.

## Рабочая архитектура для Китая (один Clash Verge Rev, без конфликта двух VPN)

Вместо двух VPN одновременно всё собирается **внутри одного Clash Verge Rev (`mihomo`)**:

```text
Компьютер (Clash Verge Rev, mode: rule, TUN вкл)
  ├── Китай (GEOSITE,cn / GEOIP,CN / WeChat) и Россия (.ru / ya.ru) ──► DIRECT (быстро, напрямую)
  ├── Google, Antigravity, NotebookLM, Claude, ChatGPT (группа AI) ──► CN-OUT ──► LT (SOCKS5)
  └── Telegram и весь остальной зарубежный трафик (MATCH)          ──► CN-OUT (напрямую, без LT)
```

Где:
- **`CN-OUT`** — рабочий зашифрованный сервер из VPN ученика, который уже пробивает GFW в Китае
  (обычно `VLESS + Reality`, `Trojan`, `Shadowsocks` или `Hysteria2` из подписки Happ / Hiddify / v2rayN).
- **`LT`** — литовский резидентский прокси ученика (`type: socks5`), завёрнутый внутрь `CN-OUT` через
  `dialer-proxy: CN-OUT`.

**Что это даёт сразу:**
- GFW видит только зашифрованный `CN-OUT` (никаких таймаутов `SOCKS5` и никаких `connection reset by peer` на Google/ChatGPT);
- Google, Antigravity, NotebookLM, Claude и ChatGPT видят чистый европейский резидентский IP (`LT`, обычно `AT / Vienna`);
- Telegram, YouTube и фоновые приложения не идут через `LT` — ошибка **`429 Too Many Requests` исчезает полностью**;
- WeChat, Alipay, Baidu и российские сервисы идут напрямую (`DIRECT`), без лишних скачков.

## Пошаговый порядок действий для агента

### Шаг 1. Не отключай прежний VPN ученика, пока не соберёшь профиль
В Китае без рабочего VPN у самого ИИ-агента может отвалиться API. Поэтому:
- Сначала установи Clash Verge Rev и службу по `AGENT-MACOS.md` или `AGENT-WINDOWS.md` (шаги 2–3),
  **не выключая** прежний VPN ученика до шага 5 ниже.
- Прокси из файла ученика (`host:port:login:password`) проверяй **поверх** включённого VPN или после сборки
  цепочки `CN-OUT → LT` (прямая проверка `SOCKS5` без VPN в Китае даст ложный таймаут).

### Шаг 2. Получи рабочий узел `CN-OUT`
1. Проверь, нет ли читаемого конфига рабочего VPN (Happ / Hiddify / v2rayN / Clash) в локальных файлах
   ученика. **Никогда не выводи ссылки подписки, UUID, ключи и пароли в чат.**
2. Если конфига в читаемом виде нет — остановись и попроси ученика скопировать ссылку подписки или ключ
   рабочего в Китае VPN (`vless://...`, `trojan://...`, `ss://...`, `hysteria2://...` или URL подписки).
3. Если это URL подписки с несколькими серверами:
   - скачай список во временный файл;
   - выбери самый быстрый рабочий узел (желательно `VLESS + Reality` / `Trojan` / `Hysteria2` с минимальным
     пинг-ответом);
   - **сразу удали временный файл подписки** после того, как перенесёшь узел в профиль Clash Verge.

### Шаг 3. Собери профиль Clash Verge Rev под Китай
Возьми за основу `config/full-lt.template.yaml` и внеси ровно 4 изменения:

#### 1) Секция `dns:` (под Китай)
Замени DNS-блок так, чтобы локальный и стартовый резолв шли через китайские DNS (они работают без GFW и
позволяют зарезолвить домен узла `CN-OUT`), а зарубежный DoH шёл с учётом правил:

```yaml
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  respect-rules: true
  fake-ip-filter:
    - "*.lan"
    - "+.local"
    - "+.msftconnecttest.com"
    - "+.msftncsi.com"
    - "time.*.com"
    - "+.ntp.org"
  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  proxy-server-nameserver:
    - 223.5.5.5
    - 119.29.29.29
  nameserver:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query
  nameserver-policy:
    "geosite:cn":
      - 223.5.5.5
      - 119.29.29.29
    "+.cn,+.weixin.qq.com,+.qq.com,+.alipay.com,+.taobao.com,+.baidu.com":
      - 223.5.5.5
      - 119.29.29.29
    "geosite:category-ru":
      - 77.88.8.8
      - 77.88.8.1
    "+.ru,+.su,+.xn--p1ai,+.xn--p1acf,+.yandex.net,+.yandex.com,+.ya.ru,+.yastatic.net,+.vk.com,+.userapi.com,+.mail.ru,+.ok.ru,+.mycdn.me":
      - 77.88.8.8
      - 77.88.8.1
```

#### 2) Секция `proxies:` (цепочка `CN-OUT → LT`)
- Добавь рабочий узел ученика под именем `CN-OUT`.
- У прокси `LT` оставь **`type: socks5`** и добавь **`dialer-proxy: CN-OUT`**.
- `LT-TG` в правилах не нужен (удали его использование из правил — Telegram пойдёт напрямую через `CN-OUT`).

```yaml
proxies:
  - name: CN-OUT
    # параметры рабочего узла ученика (VLESS/Reality, Trojan, SS, Hysteria2...)
    ...
  - name: LT
    type: socks5
    server: HOST
    port: PORT
    username: LOGIN
    password: PASSWORD
    udp: false
    dialer-proxy: CN-OUT
```

#### 3) Секция `proxy-groups:`
```yaml
proxy-groups:
  - name: AI
    type: select
    proxies: [LT]
  - name: PROXY
    type: select
    proxies: [CN-OUT, DIRECT]
```

#### 4) Секция `rules:` (строгий порядок!)
1. Локальные сети (`127.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`, `local`, `lan`) → `DIRECT`.
2. **Китай напрямую** (до зарубежных правил!):
   - `GEOSITE,cn,DIRECT`
   - `GEOIP,CN,DIRECT,no-resolve`
3. **QUIC / UDP 443** → `REJECT` (`AND,((NETWORK,UDP),(DST-PORT,443)),REJECT`).
4. Списки ученика (`AGENT-SITES.md`):
   - `RULE-SET,my-direct,DIRECT`
   - `RULE-SET,my-proxy,CN-OUT` (если ученик попросит конкретный сайт именно через европейский IP — переноси в `AI`/`LT`).
5. **Только ИИ и Google → `AI` (то есть цепочка `CN-OUT → LT`):**
   - все домены Google, Anthropic/Claude, OpenAI/ChatGPT из `full-lt.template.yaml`;
   - плюс проверочные домены, чтобы ученик видел реальный IP цепочки:
     - `DOMAIN,ipinfo.io,AI`
     - `DOMAIN,api.ipify.org,AI`
6. **Telegram** (все домены и IP-диапазоны из `full-lt.template.yaml`) → **`CN-OUT`** (НЕ `LT`!).
7. Остальной `UDP` → `DIRECT`.
8. Российские сайты (`ru`, `su`, `ya.ru`, `vk.com`, `GEOSITE,category-ru`, `GEOIP,RU`) → `DIRECT`.
9. `MATCH,PROXY` (то есть через **`CN-OUT`**).

### Шаг 4. Проверь профиль и убедись, что в runtime Clash Verge стоит `mode: rule`
1. Прогони профиль через `verge-mihomo -t -f <путь_к_профилю>` — должно быть `test is successful`.
2. **Критическая проверка (частая грабля!):** проверь runtime-конфиг Clash Verge (`clash-verge.yaml` / `config.yaml` в папке данных Clash Verge). Там может залипнуть **`mode: global`**, даже если в самом профиле написано `mode: rule`!
   - Если стоит `mode: global` — **все правила и `respect-rules` игнорируются**, всё (включая `UDP` и DNS) валится в группу `GLOBAL`, и сеть падает.
   - Обязательно выставь `mode: rule` в настройках/runtime-конфиге Clash Verge и проверь, что после перезапуска `mode: rule` сохранился.

### Шаг 5. Переключись с прежнего VPN на Clash Verge Rev
1. Останови прежний VPN ученика (Happ / Hiddify / v2rayN) и убери его из автозапуска (сохрани список в `vpn-autostart-backup.txt`, программу не удаляй — см. `AGENT-MACOS.md` / `AGENT-WINDOWS.md`).
   - На macOS у Happ системный туннель может оставаться активным (`scutil --nc list`) даже после закрытия окна, или приложение само перезапускается из объектов входа — убедись, что его `utun` погашен и единственный активный `utun` с маршрутами принадлежит Clash Verge.
2. Запусти Clash Verge Rev, включи режим TUN и подожди 25–30 секунд.

### Шаг 6. Финальные проверки (все должны пройти без `429` и `connection reset by peer`)
Проверь:
- `curl -s -m 20 https://ipinfo.io/json` → IP литовского прокси (обычно `country: AT`, `city: Vienna`, `Lumina broadband UAB`);
- `curl -s -m 20 https://api.ipify.org` → тот же IP литовского прокси;
- `accounts.google.com` → `HTTP 200`;
- `notebooklm.google.com` → `HTTP 200`;
- `claude.ai` → отвечает (не таймаут и не сброс; `403` от Cloudflare для `curl` — нормальный ответ);
- Telegram (домен/IP) → отвечает быстро (~1 с);
- `baidu.com` → `HTTP 200` напрямую (< 0.5 с);
- `ya.ru` → `HTTP 200` / `302` напрямую.
- В логе ядра (`mihomo`) **нет** `connection reset by peer` и **нет** `err code: 429`.

**Защита от обрыва интернета:** если после включения TUN проверки не прошли за 2 попытки — сразу выключи TUN в Clash Verge (и при необходимости подскажи ученику включить прежний VPN), чтобы не оставить его без сети, и покажи точную ошибку из лога `mihomo`.

## Важно сказать ученику в конце
- Прежний VPN (Happ и т. п.) больше включать **не нужно**: его сервер уже встроен внутрь Clash Verge, а два VPN одновременно будут конфликтовать.
- Если сервер из подписки когда-нибудь протухнет или сменится тариф — достаточно дать агенту новую ссылку подписки и попросить обновить узел `CN-OUT` в профиле Clash Verge.
- Временные файлы подписки удалены, логины/пароли прокси и ключи VPN в чат не выводились.
