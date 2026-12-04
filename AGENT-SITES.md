# Задание для ИИ-агента: сайт напрямую или через прокси

Прокси уже настроен по `AGENT.md` (Clash Verge Rev, профиль `full-lt` или `google-lt`). Ученик пишет,
например:

- «Сайт example.com не открывается» / «тормозит» / «пишет, что недоступно в моей стране».
- «Проверь сайт example.ru: он идёт через прокси или напрямую?»
- «Пусти example.ru напрямую» / «Пусти example.com через прокси» / «Убери example.com из списка».

Твоя задача: проверить сайт, объяснить ученику простыми словами, что с ним, и, если нужно, поправить
**только списки ученика**. Профиль целиком не переписывай.

## Как устроен профиль (прочитай до начала)

**full-lt** (по умолчанию):
- **Напрямую:** российские сайты, примерно 98% российских сервисов. В профиле работают четыре слоя:
  1. домены `.ru`, `.su`, `.рф`, `.рус`, `.дети`;
  2. известные российские домены вне `.ru` (Яндекс, VK, Mail.ru, Wildberries, 2ГИС, Kaspersky);
  3. общий список `geosite:category-ru`: банки, госсайты, маркетплейсы, операторы связи, СМИ и др.
     Около 1000 записей, список ведёт сообщество v2fly, он лежит в файле `geosite.dat` рядом с профилем;
  4. любой сайт, который стоит на российском IP-адресе (`GEOIP,RU`).
  Ещё напрямую идут звонки (UDP), обновления Windows и macOS, Zoom.
- **Через прокси:** Google, Claude, ChatGPT (группа `AI`), Telegram и все остальные зарубежные сайты.

**google-lt:** через прокси только Google, Claude и ChatGPT, всё остальное напрямую.

**Списки ученика.** Свои правки ученика хранятся в двух файлах в папке Clash Verge. Эти правила стоят
в профиле первыми и побеждают все остальные:

| Файл | Что в нём |
|---|---|
| `rules/my-direct.yaml` | сайты, которые должны идти **напрямую** |
| `rules/my-proxy.yaml` | сайты, которые должны идти **через прокси** |

Папка Clash Verge:
- Windows: `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev`
- macOS: `~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev`

Формат файла (YAML). Одна строка — один домен, `DOMAIN-SUFFIX` захватывает и все поддомены:

```yaml
payload:
  - DOMAIN-SUFFIX,example.ru
  - DOMAIN-SUFFIX,example.com
```

Пустой список — одна строка `payload:`. Если файла или папки `rules` нет (прокси ставили до 04.12.2026),
создай их с одной строкой `payload:`. Если в профиле нет блока `rule-providers` с `my-direct` и
`my-proxy`, сначала обнови профиль по свежему шаблону (раздел «Обновить профиль» ниже).

Правила безопасности из `AGENT.md` действуют и здесь: логин и пароль прокси не выводи, профиль никуда
не отправляй.

## Шаг 1. Узнай у ученика сайт и что не так

Попроси ссылку на сайт, если её нет. Возьми из ссылки домен: из `https://lk.example.ru/login` — `example.ru`.
Узнай, что именно не так: не открывается, долго грузится, пишет про страну, просит отключить VPN.

## Шаг 2. Проверь, куда идёт сайт и открывается ли он

### macOS

```bash
SITE="example.ru"                               # домен из шага 1
S=/tmp/verge/verge-mihomo.sock                  # управление ядром Clash Verge, пароль не нужен
curl -s -m 20 -o /dev/null -w "ответ: %{http_code}, время: %{time_total} с\n" "https://$SITE/"
(sleep 5 | nc "$SITE" 443 >/dev/null 2>&1 &); sleep 1.5
curl -s --unix-socket "$S" http://localhost/connections | python3 -c '
import json, sys
site = sys.argv[1]
for c in json.load(sys.stdin).get("connections") or []:
    m = c["metadata"]; h = m.get("host") or m.get("sniffHost") or ""
    if h == site or h.endswith("." + site):
        print(h, "| маршрут:", " > ".join(c["chains"][::-1]), "| правило:", c["rule"], c.get("rulePayload", ""))' "$SITE"
```

Если `python3` нет, выведи сырой JSON и найди в нём свой домен глазами: поля `chains` и `rule`.

### Windows (PowerShell)

```powershell
$Site = 'example.ru'                             # домен из шага 1
'ответ: ' + (curl.exe -s -m 20 -o NUL -w '%{http_code}, время: %{time_total} с' "https://$Site/")
function Invoke-Mihomo([string]$Method, [string]$Path) {
  $p = New-Object IO.Pipes.NamedPipeClientStream('.', 'verge-mihomo', [IO.Pipes.PipeDirection]::InOut)
  $p.Connect(3000)
  $w = New-Object IO.StreamWriter($p); $w.AutoFlush = $true
  $w.Write("$Method $Path HTTP/1.0`r`nHost: localhost`r`nContent-Length: 0`r`n`r`n")
  $r = (New-Object IO.StreamReader($p)).ReadToEnd(); $p.Dispose()
  ($r -split "`r`n`r`n", 2)[1]
}
$tcp = New-Object Net.Sockets.TcpClient; $tcp.Connect($Site, 443)      # держим одно соединение открытым
(Invoke-Mihomo GET '/connections' | ConvertFrom-Json).connections | Where-Object {
  $h = if ($_.metadata.host) { $_.metadata.host } else { $_.metadata.sniffHost }
  $h -eq $Site -or $h -like "*.$Site" } | ForEach-Object {
  "$($_.metadata.host) | маршрут: $([string]::Join(' > ', $_.chains)) | правило: $($_.rule) $($_.rulePayload)" }
$tcp.Close()
```

Если подключиться к ядру не вышло (ошибка про `verge-mihomo` или таймаут), попроси ученика:
открыть Clash Verge → «Подключения», открыть сайт в браузере и прислать строку с этим сайтом
(скриншот или столбцы «Правило» и «Цепочка»).

### Как читать результат

- Маршрут `LT` или `LT > LT-TG` — сайт идёт **через прокси**.
- Маршрут `DIRECT` — **напрямую**.
- Ответ `200`, `301`, `302`, `403` за пару секунд — сайт отвечает. `000` или таймаут — не отвечает.
  `403` на главной у многих сайтов — защита от программ вроде curl, а не блокировка. Решай по браузеру
  ученика.

## Шаг 3. Реши, что делать

| Что видно | Что делать |
|---|---|
| Российский сайт (банк, госуслуги, магазин, доставка) идёт **через прокси** и не открывается, ругается на страну или просит отключить VPN | добавить домен в `my-direct` |
| Зарубежный сайт идёт **напрямую** и не открывается или пишет «недоступно в вашей стране» | добавить домен в `my-proxy` |
| Сайт идёт как положено, но не открывается | дело не в маршруте. Проверь, открывается ли сайт у других (сайт может лежать). Если ученик разрешит, выключи TUN на минуту и проверь без прокси. В списки наугад не добавляй |
| Большие загрузки (игры, торренты, обновления программ) тормозят через прокси | `my-direct`: прокси общий на группу и не для тяжёлых файлов |
| Ученик просит конкретное действие («пусти X напрямую») | сделай, как просит. Предупреди, если это сломает ИИ-сервисы (см. ниже) |

Осторожно:
- Домены Google, Claude, ChatGPT (`google.com`, `googleapis.com`, `anthropic.com`, `claude.ai`,
  `openai.com`, `chatgpt.com` и т. п.) в `my-direct` не клади. Из России они напрямую не работают,
  а аккаунт может получить метку «Россия». Если ученик настаивает, объясни это и сделай только после
  повторного «да».
- Сервис часто тянет картинки и видео с других доменов (CDN). Если после правки сайт открылся
  наполовину, повтори шаг 2 для доменов из «Подключений» и добавь нужные.
- Один домен держи только в одном файле. При переносе убери его из другого.
- Кириллические домены пиши в punycode (`xn--...`). Сайты `.рф` и так идут напрямую.

## Шаг 4. Скажи ученику, что сделаешь, и внеси правку

Одной строкой, например: «Добавлю example.ru в список „напрямую“: банк не пускает с иностранного
адреса». Если ученик прямо попросил это действие, его «да» уже есть. Если решение твоё, дождись «да».

### macOS

```bash
R="$HOME/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/rules"
LIST="my-direct"                                 # или my-proxy
SITE="example.ru"
mkdir -p "$R"
for f in my-direct my-proxy; do [ -f "$R/$f.yaml" ] || printf 'payload:\n' > "$R/$f.yaml"; done
# убрать домен из обоих списков (на случай переноса), затем добавить в нужный
for f in my-direct my-proxy; do grep -v -x "  - DOMAIN-SUFFIX,$SITE" "$R/$f.yaml" > "$R/$f.tmp"; mv "$R/$f.tmp" "$R/$f.yaml"; done
printf '  - DOMAIN-SUFFIX,%s\n' "$SITE" >> "$R/$LIST.yaml"
cat "$R/my-direct.yaml" "$R/my-proxy.yaml"
```

Чтобы только **убрать** домен, выполни всё, кроме строки с `printf ... >> "$R/$LIST.yaml"`.

### Windows (PowerShell)

```powershell
$R = "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev\rules"
$List = 'my-direct'                              # или 'my-proxy'
$Site = 'example.ru'
$utf8 = New-Object Text.UTF8Encoding $false
New-Item $R -ItemType Directory -Force | Out-Null
$line = "  - DOMAIN-SUFFIX,$Site"
foreach ($f in 'my-direct', 'my-proxy') {
  $p = "$R\$f.yaml"
  $rows = if (Test-Path $p) { [IO.File]::ReadAllText($p, $utf8) -split "`r?`n" } else { @('payload:') }
  $rows = @($rows | Where-Object { $_ -and $_ -ne $line })          # убрать домен (на случай переноса)
  if ($f -eq $List) { $rows += $line }                              # для «только убрать» эту строку пропусти
  [IO.File]::WriteAllText($p, (($rows -join "`n") + "`n"), $utf8)
}
Get-Content "$R\my-direct.yaml", "$R\my-proxy.yaml"
```

Пиши файлы только так (`ReadAllText`/`WriteAllText`): `Set-Content` в Windows PowerShell 5.1 портит
кодировку.

## Шаг 5. Применить и проверить

macOS (перезагрузка списков без перезапуска Clash, ответ `204`):
```bash
for f in my-direct my-proxy; do curl -s -o /dev/null -w "$f: %{http_code}\n" --unix-socket /tmp/verge/verge-mihomo.sock -X PUT "http://localhost/providers/rules/$f"; done
```

Windows:
```powershell
Invoke-Mihomo PUT '/providers/rules/my-direct'; Invoke-Mihomo PUT '/providers/rules/my-proxy'
```
Если не сработало, перезапусти `clash-verge.exe`, как в шаге 6 `AGENT-WINDOWS.md`: ядро перечитает
профиль и списки сам.

Списки не подхватились (в «Подключениях» прежнее правило)? Проверь профиль:
`verge-mihomo -t -d <папка Clash Verge> -f <папка>/profiles/Lltproxy01.yaml`. Нет `rule-providers` с
`my-direct` и `my-proxy` — обнови профиль (ниже).

Затем повтори шаг 2 и попроси ученика обновить страницу. Если не помогло, полностью перезапустить
браузер: старые соединения живут несколько минут.

## Шаг 6. Отчёт ученику

Коротко и простыми словами:
- что было с сайтом (шёл через прокси или напрямую, отвечал или нет);
- что поменял («example.ru теперь идёт напрямую»);
- результат проверки;
- как вернуть: «Напиши мне „убери example.ru из списка“».

## Обновить профиль по свежему шаблону

Если ученик просит обновить профиль или в профиле нет `rule-providers`: выполни шаг «Профиль» из
инструкции своей системы (`AGENT-WINDOWS.md`, шаг 4; `AGENT-MACOS.md`, шаг 5) с прежним режимом и
файлом прокси, затем шаг «Запустить и дождаться TUN». Файлы `rules/my-direct.yaml` и
`rules/my-proxy.yaml` при этом не трогай: правки ученика сохранятся.
