# macOS: Clash Verge Rev + литовский прокси (подробно, со всеми граблями)

Это продолжение `AGENT.md`. Шаги 1–2 оттуда (файл прокси и проверка) уже сделаны, режим выбран
(`full-lt` по умолчанию или `google-lt`). Здесь — установка и настройка на macOS (Apple Silicon и Intel).

Цель: Clash Verge Rev работает **всегда** (служба, режим TUN, автозапуск, сторож). Google, Claude, ChatGPT,
Telegram и зарубежные сайты идут через прокси (в режиме google-lt — только Google, Claude и ChatGPT), всё остальное напрямую.
От ученика нужен **пароль от Mac один раз** — при установке службы. Предупреди его заранее.

Команды — для Terminal (zsh). `sudo` сам не вызывай: где нужны права, macOS покажет окно для пароля.

## Грабли, о которые уже спотыкались (прочитай до начала)

1. **Другой VPN.** Happ, Hiddify, v2rayN, Outline, AmneziaVPN, другой Clash/mihomo, WireGuard держат свой
   туннель (`utun`) или системный прокси. Пока он включён, Claude и Google уходят через чужой сервер:
   NotebookLM пишет `location=unsupported`, Claude видит другую страну.
2. **Gatekeeper.** Скачанное приложение macOS может назвать «повреждённым» — снять карантин (шаг 2).
3. **Служба обязательна для TUN.** Без службы `clash-verge-service` режим TUN не включится. Её установка —
   единственное место, где нужен пароль от Mac.
4. **Профиль только целиком и проверенный.** После любой правки — проверка ядром `verge-mihomo -t`.
   Испорченный профиль = Clash без правил = весь трафик напрямую. Комментарии (`#`) из шаблона удаляй.
5. **Telegram и российский DPI** (режим full-lt). Обычный SOCKS5-запрос к IP-адресам Telegram провайдер
   рвёт через ~5 секунд: Telegram висит на «connecting…». В шаблоне full-lt для Telegram стоит прокси
   `LT-TG`, вложенный сам в себя (`dialer-proxy: LT`). Не «упрощай» его обратно до `LT`.
6. **Геолокация.** Литовский IP CyberYozh в базах ipinfo/Cloudflare — Вена, Австрия. Claude может показать
   «Вена». Это нормально, не чини.
7. **TUN поднимается 20–40 секунд** после запуска Clash. Не делай выводов по первой проверке.
8. **Фоновые объекты.** macOS покажет уведомление «Добавлен фоновый объект» (служба, сторож) — это
   нормально, скажи ученику.
9. `curl` на macOS иногда падает с `SSL_ERROR_SYSCALL` при скачивании с GitHub — просто повтори.

## Шаг 0. Подготовка

```bash
uname -m                 # arm64 = Apple Silicon, x86_64 = Intel
sw_vers -productVersion
PROXY_FILE="ПУТЬ/К/ФАЙЛУ.txt"   # из сообщения ученика, в кавычках
MODE="full-lt"                  # по умолчанию; google-lt — только если ученик прямо попросил
LINE=$(grep -v '^[[:space:]]*#' "$PROXY_FILE" | grep ':' | head -1 | tr -d '\r')
IFS=: read -r PH PP PU PW <<<"$LINE"
echo "proxy: $PH:$PP"           # логин и пароль не выводить
DD="$HOME/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev"
APP="/Applications/Clash Verge.app"
```

## Шаг 1. Осмотреться: другой VPN, системный прокси

```bash
pgrep -fl -i 'happ|xray|sing-box|v2ray|hiddify|outline|amnezia|clash|mihomo|wireguard|openvpn|nekoray'
scutil --nc list                                   # VPN-подключения macOS
for s in "Wi-Fi" "Ethernet"; do networksetup -getwebproxy "$s" 2>/dev/null; networksetup -getsocksfirewallproxy "$s" 2>/dev/null; done
ls /Library/LaunchDaemons ~/Library/LaunchAgents 2>/dev/null | grep -i -E 'happ|xray|sing|v2ray|hiddify|clash|mihomo|wireguard|amnezia'
```

Если есть чужой VPN — объясни ученику, что два туннеля не уживаются, его VPN надо выключить и убрать из
автозапуска, а Clash в режиме full-lt его заменит. **Спроси разрешение.** После «да»: выключить VPN в его
приложении, закрыть приложение, убрать из «Системные настройки → Основные → Объекты входа», выключить
системный прокси (`networksetup -setwebproxystate "Wi-Fi" off`, `-setsecurewebproxystate`, `-setsocksfirewallproxystate`).
Что было — записать в `~/vpn-autostart-backup.txt`.

Clash Verge Rev уже стоит и служба есть (`ls /Library/LaunchDaemons | grep clash-verge`)? Переходи к шагу 4.

## Шаг 2. Скачать и установить Clash Verge Rev

Вариант с Homebrew (если `brew` есть): `brew install --cask clash-verge-rev`.

Иначе — официальный релиз:
```bash
TAG=$(curl -sI -o /dev/null -w "%{redirect_url}" https://github.com/clash-verge-rev/clash-verge-rev/releases/latest | awk -F/ '{print $NF}')
VER=${TAG#v}
ARCH=$([ "$(uname -m)" = arm64 ] && echo aarch64 || echo x64)
curl -fL --retry 3 -o /tmp/ClashVerge.dmg "https://github.com/clash-verge-rev/clash-verge-rev/releases/download/$TAG/Clash.Verge_${VER}_${ARCH}.dmg"
MNT=$(hdiutil attach -nobrowse /tmp/ClashVerge.dmg | awk -F'\t' '/\/Volumes\//{print $NF}')
cp -R "$MNT/Clash Verge.app" /Applications/ && hdiutil detach "$MNT" -quiet
xattr -dr com.apple.quarantine "/Applications/Clash Verge.app"
rm -f /tmp/ClashVerge.dmg
```
Имя файла в релизе сверь со страницей релиза, если скачивание дало 404 (формат может меняться).

## Шаг 3. Служба (пароль от Mac, один раз)

Скажи ученику: «Сейчас появится окно macOS — введите пароль от компьютера».
```bash
osascript -e "do shell script quoted form of \"$APP/Contents/Resources/resources/clash-verge-service-install\" with administrator privileges"
ls /Library/LaunchDaemons | grep -i clash-verge      # должна появиться ...clash-verge-rev.service.plist
pgrep -fl clash-verge-service
```
Если этот способ не сработал — в Clash Verge: «Настройки» → «Служебный режим» → установить (тот же пароль).

## Шаг 4. Первый запуск (создаёт папку настроек), затем закрыть

```bash
[ -f "$DD/verge.yaml" ] || { open -ga "Clash Verge"; sleep 15; }
osascript -e 'quit app "Clash Verge"'; sleep 3
pkill -x clash-verge 2>/dev/null
ls "$DD"
```

## Шаг 5. Профиль (без кликов)

```bash
curl -fsSL --retry 3 -o /tmp/lt.template.yaml "https://raw.githubusercontent.com/PavelDumbrao/google-lt-proxy-kit/main/config/$MODE.template.yaml"
UID_P="Lltproxy01"; PROF="$DD/profiles/$UID_P.yaml"; mkdir -p "$DD/profiles"
H="$PH" P="$PP" U="$PU" W="$PW" perl -0pe '
  BEGIN { ($u, $w) = map { (my $x = $_) =~ s/\x27/\x27\x27/g; $x } ($ENV{U}, $ENV{W}) }
  s/^[ \t]*#.*\n//mg;
  s/server: HOST/server: $ENV{H}/g; s/port: PORT/port: $ENV{P}/g;
  s/username: LOGIN/username: \x27$u\x27/g; s/password: PASSWORD/password: \x27$w\x27/g;' \
  /tmp/lt.template.yaml > "$PROF"
chmod 600 "$PROF"; cp "$PROF" "$HOME/lt-proxy.yaml"; chmod 600 "$HOME/lt-proxy.yaml"; rm -f /tmp/lt.template.yaml
# Свои списки ученика (AGENT-SITES.md): создать пустыми, существующие не трогать
mkdir -p "$DD/rules"; for n in my-direct my-proxy; do [ -f "$DD/rules/$n.yaml" ] || printf 'payload:\n' > "$DD/rules/$n.yaml"; done
# Список российских сайтов geosite.dat: Clash Verge кладёт его сам при первом запуске
[ -f "$DD/geosite.dat" ] || cp "$APP/Contents/Resources/resources/geosite.dat" "$DD/"
grep -cE 'server: HOST|LOGIN|PASSWORD|port: PORT' "$PROF"   # должно быть 0
"$APP/Contents/MacOS/verge-mihomo" -t -d "$DD" -f "$PROF" 2>&1 | tail -1   # ...test is successful
```

Подключи профиль и включи TUN, автозапуск, тихий старт (если у ученика были свои профили — не затирай
`profiles.yaml`, а добавь запись и поменяй `current:`):

```bash
[ -f "$DD/profiles.yaml" ] && cp "$DD/profiles.yaml" "$DD/profiles.yaml.bak"
printf 'current: %s\nitems:\n- uid: %s\n  type: local\n  name: %s\n  desc: LT proxy\n  file: %s.yaml\n  updated: %s\n' \
  "$UID_P" "$UID_P" "$MODE" "$UID_P" "$(date +%s)" > "$DD/profiles.yaml"
VF="$DD/verge.yaml"; cp "$VF" "$VF.bak" 2>/dev/null; touch "$VF"
for kv in enable_tun_mode:true enable_auto_launch:true enable_silent_start:true enable_system_proxy:false; do
  k=${kv%%:*}; v=${kv#*:}
  if grep -q "^$k:" "$VF"; then perl -i -pe "s/^$k:.*/$k: $v/" "$VF"; else echo "$k: $v" >> "$VF"; fi
done
grep -E '^(enable_tun_mode|enable_auto_launch|enable_silent_start|enable_system_proxy):' "$VF"
```

Запасной вариант с кликами: Clash Verge → «Профили» → «Новый» → «Локальный» → `~/lt-proxy.yaml` →
нажать на профиль; «Настройки» → «Режим TUN» и «Автозапуск» вкл.

## Шаг 6. Автозапуск и сторож

Сторож — LaunchAgent: при входе в систему и каждые 3 минуты запускает Clash, если он не запущен.

```bash
cat > ~/Library/LaunchAgents/local.clash-verge-watchdog.plist <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>local.clash-verge-watchdog</string>
  <key>ProgramArguments</key><array>
    <string>/bin/sh</string><string>-c</string>
    <string>pgrep -xq clash-verge || open -ga "Clash Verge"</string>
  </array>
  <key>RunAtLoad</key><true/>
  <key>StartInterval</key><integer>180</integer>
</dict></plist>
EOF
launchctl bootout "gui/$(id -u)/local.clash-verge-watchdog" 2>/dev/null
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/local.clash-verge-watchdog.plist
```

## Шаг 7. Запустить и дождаться TUN

```bash
open -ga "Clash Verge"
for i in $(seq 1 25); do
  LOC=$(curl -s -m 10 https://api.anthropic.com/cdn-cgi/trace | awk -F= '/^loc=/{print $2}')
  [ -n "$LOC" ] && [ "$LOC" != RU ] && { echo "Claude sees: $LOC"; break; }
  sleep 3
done
```
Если ты сам работаешь через сеть (облачный агент), связь может пропасть на несколько секунд — это нормально.

## Шаг 8. Проверить

```bash
echo "NotebookLM: $(curl -s -m 20 -L -o /dev/null -w '%{url_effective}' https://notebooklm.google.com/)"
echo "Gemini    : $(curl -s -m 20 -o /dev/null -w '%{http_code}' https://gemini.google.com/app)"
echo "Claude API: $(curl -s -m 20 https://api.anthropic.com/cdn-cgi/trace | grep -E '^(ip|loc)=' | tr '\n' ' ')"
echo "ipinfo    : $(curl -s -m 20 https://ipinfo.io/country)"
echo "Госуслуги : $(curl -s -m 20 -o /dev/null -w '%{http_code}' https://www.gosuslugi.ru/)"
# только для full-lt:
echo "Telegram  : $(curl -s -m 10 -o /dev/null -w '%{http_code} %{time_total}s' http://149.154.167.92/api)"
```

| Проверка | google-lt | full-lt |
|---|---|---|
| NotebookLM | `https://notebook.google.com/` без `location=unsupported` | то же |
| Gemini | `200` | `200` |
| Claude API | `ip=` адрес прокси, `loc=` не `RU` (обычно `AT`) | то же |
| ipinfo | `RU` — остальной интернет напрямую | страна прокси (`AT`/`LT`) |
| Госуслуги | `200` | `200` (напрямую) |
| Telegram по IP | — | `404` меньше чем за секунду |

## Шаг 9. Claude Code и Claude Desktop

TUN перехватывает их трафик сам: **прокси в `~/.claude/settings.json` не прописывай**, логин и пароль туда
не клади. Если там уже есть чужой `HTTPS_PROXY` — спроси ученика, убрать ли его.

Если ученик просит поставить: Claude Code — `curl -fsSL https://claude.ai/install.sh | bash`;
Claude Desktop — https://claude.ai/download. Вход в аккаунт делает ученик. После включения TUN
полностью перезапустить Claude Desktop / Claude Code.

## Шаг 10. Попросить ученика проверить руками

1. Перезапустить браузер (`Cmd+Q`), открыть https://notebooklm.google.com и https://gemini.google.com, войти.
2. Если есть Google Antigravity — перезапустить и войти.
3. Claude — перезапустить, отправить сообщение.
4. Режим full-lt: Telegram сам переподключится за 10–30 секунд.

## Если что-то не так

| Симптом | Причина | Что делать |
|---|---|---|
| NotebookLM `location=unsupported`, Claude видит другую страну | включён чужой VPN / системный прокси | шаг 1 |
| Claude `loc=RU` | TUN не поднялся / нет службы / профиль не принят | шаг 3 (служба), `verge-mihomo -t`, перезапуск Clash, подождать 40 с |
| Вдруг всё пошло напрямую после правки профиля | профиль испорчен | переписать шагом 5, проверить `-t` |
| «Приложение повреждено» | карантин Gatekeeper | `xattr -dr com.apple.quarantine "/Applications/Clash Verge.app"` |
| Telegram «connecting», `http://149.154.167.92/api` → `000` за 5 с | DPI рвёт SOCKS к IP Telegram | профиль full-lt с `LT-TG` |
| Telegram «connecting» при живом прокси | в Telegram прописан прокси старого VPN | Telegram → Настройки → Данные и память → Прокси → выключить |
| Claude показывает «Вена» | так геобазы видят литовский IP | норма |
| Всё перестало работать, интернет напрямую есть | кончился/сменился прокси в CyberYozh | новый файл → шаг 5 → перезапуск |

## Как выключить и удалить (сказать ученику)

- Выключить: значок Clash Verge в строке меню → выключить «Режим TUN» или выйти (сторож через 3 минуты
  запустит снова; чтобы не запускал —
  `launchctl bootout "gui/$(id -u)/local.clash-verge-watchdog"`).
- Удалить: убрать сторож (команда выше и файл `~/Library/LaunchAgents/local.clash-verge-watchdog.plist`),
  в Clash Verge «Настройки» → «Служебный режим» → удалить службу (пароль от Mac), затем перенести
  «Clash Verge» из «Программ» в корзину.
- Вернуть прежний VPN — по записям в `~/vpn-autostart-backup.txt`.
