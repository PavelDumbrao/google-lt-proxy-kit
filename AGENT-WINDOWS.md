# Windows: Clash Verge Rev + литовский прокси (подробно, со всеми граблями)

Это продолжение `AGENT.md`. Шаги 1–2 оттуда (файл прокси и проверка) уже сделаны, режим выбран
(`full-lt` по умолчанию или `google-lt`). Здесь — установка и настройка на Windows 10/11.

Цель: Clash Verge Rev работает **всегда** (служба, режим TUN, автозапуск, сторож). Google, Claude, ChatGPT,
Telegram и зарубежные сайты идут через прокси (в режиме google-lt — только Google, Claude и ChatGPT), всё остальное напрямую.
От ученика нужно только нажимать «Да» в окнах Windows «Разрешить этому приложению вносить изменения?».
Таких окон будет 1–2. Предупреди его заранее.

Все команды ниже — для **Windows PowerShell** (5.1, есть в любой Windows).

## Грабли, о которые уже спотыкались (прочитай до начала)

1. **Пустое окружение.** Агенты (Codex, OpenCode) и удалённые терминалы иногда запускают оболочку без
   переменных окружения: не работают даже `whoami` и `hostname`, пусты `PATH`, `SystemRoot`, `USERPROFILE`,
   `APPDATA`, `TEMP`. PowerShell без `SystemRoot` падает с ошибкой `8009001d`. Шаг 0 это лечит.
2. **Кодировка.** Windows PowerShell 5.1 читает UTF-8 без BOM как cp1251. `Get-Content` + `Set-Content`
   портят файл с кириллицей, и Clash остаётся **без правил** (весь трафик идёт напрямую, а проверки
   «вдруг» перестают проходить). Читай и пиши профиль только через
   `[IO.File]::ReadAllText/WriteAllText` с UTF-8. Строки-комментарии (`#`) из шаблона удаляй.
3. **Другой VPN.** Happ, Hiddify, v2rayN и подобные держат свой TUN. У Happ процесс `xray` работает от
   имени системы и держит адаптер `happ-xray`, даже когда окно Happ закрыто. Пока он жив, Claude и Google
   уходят через чужой сервер (например, в Германию), и NotebookLM пишет `location=unsupported`.
4. **Ядро Clash — служба SYSTEM.** После установки службы процесс `verge-mihomo` из-под пользователя не
   остановить («Отказано в доступе») — это нормально. Для перезапуска и применения профиля перезапускай
   только `clash-verge.exe`, оно само перезагрузит ядро. TUN поднимается через 20–40 секунд.
5. **Telegram и российский DPI** (режим full-lt). Обычный SOCKS5-запрос к IP-адресам Telegram провайдер
   рвёт через ~5 секунд: Telegram висит на «connecting…». В шаблоне full-lt для Telegram стоит прокси
   `LT-TG`, вложенный сам в себя (`dialer-proxy: LT`). Не «упрощай» его обратно до `LT`.
6. **Геолокация.** Литовский IP CyberYozh в базах ipinfo/Cloudflare — Вена, Австрия. Claude Desktop может
   показать «Вена». Это нормально, не чини.
7. **Реестр и `*`.** В путях вида `HKCU:\Software\Classes\*\...` звёздочка для PowerShell — шаблон.
   `Test-Path`/`Remove-Item` по такому пути перебирают весь реестр и «висят». Используй `-LiteralPath`
   или `reg.exe`.
8. **Закрепить ярлык на панели задач программно нельзя** (Windows 10 22H2 и новее). Не трать время:
   попроси ученика нажать правой кнопкой на значок → «Закрепить на панели задач».
9. Sberbank и некоторые госсайты в `curl.exe` дают `SEC_E_UNTRUSTED_ROOT` — это сертификаты Минцифры,
   а не прокси.
10. **Режим `mode: global` в runtime Clash Verge.** Даже если в профиле стоит `mode: rule`, в runtime-конфиге
    `clash-verge.yaml` / `config.yaml` может залипнуть `mode: global` — тогда правила и `respect-rules`
    игнорируются. Всегда проверяй, что в runtime-конфиге действительно `mode: rule`.
11. **Ученик в материковом Китае (за GFW).** Прямой `SOCKS5`/`HTTP` в Китае режется файрволом — выполняй
    схему с цепочкой `CN-OUT → LT` и китайским DNS из `AGENT-CHINA.md`.

## Шаг 0. Подготовить оболочку

```powershell
whoami; $env:SystemRoot; $env:USERPROFILE; $env:TEMP
```

Если `whoami` не найден или переменные пусты — восстанови окружение в текущей сессии:

```powershell
$env:SystemRoot='C:\Windows'; $env:windir='C:\Windows'
$env:Path='C:\Windows\System32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0;' + $env:Path
$v = Get-ItemProperty 'HKCU:\Volatile Environment'
foreach($p in $v.PSObject.Properties){ if($p.Name -notlike 'PS*'){ Set-Item "env:$($p.Name)" $p.Value } }
foreach($t in 'Machine','User'){ $e=[Environment]::GetEnvironmentVariables($t)
  foreach($k in $e.Keys){ if($k -ne 'Path'){ Set-Item "env:$k" ([Environment]::ExpandEnvironmentVariables($e[$k])) } } }
$env:Path = [Environment]::ExpandEnvironmentVariables(
  [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User'))
whoami; $env:USERPROFILE; $env:TEMP
```

Если оболочка — `cmd.exe` и PowerShell не запускается (`8009001d`), сначала в cmd:
`set SystemRoot=C:\Windows& set windir=C:\Windows`, затем
`C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NoProfile -ExecutionPolicy Bypass`.

Если ты работаешь в песочнице агента и команды падают с «доступ запрещён» на обычных вещах — попроси
ученика переключить агента в режим полного доступа к компьютеру.

Заведи переменные, ими пользуются следующие шаги:

```powershell
$ProxyFile = 'ПУТЬ\К\ФАЙЛУ.txt'     # из сообщения ученика
$Mode      = 'full-lt'              # по умолчанию; 'google-lt' — только если ученик прямо попросил
$line = (Get-Content -LiteralPath $ProxyFile | Where-Object { $_.Trim() -and $_ -notmatch '^\s*#' } | Select-Object -First 1).Trim()
$H, $P, $U, $W = $line -split ':', 4
"proxy: ${H}:${P}"                   # логин и пароль не выводить
```

## Шаг 1. Осмотреться: другой VPN, системный прокси

```powershell
Get-Process | Where-Object { $_.Name -match 'happ|xray|sing-box|v2ray|hiddify|outline|amnezia|clash|mihomo|wireguard|openvpn|nekoray' } | ForEach-Object { "$($_.Id) $($_.Name) $($_.Path)" }
Get-NetAdapter | Where-Object Status -eq Up | ForEach-Object { "$($_.Name) | $($_.InterfaceDescription)" }
Get-Service | Where-Object { $_.Name -match 'happ|clash|mihomo|v2ray|sing|wireguard|amnezia' } | ForEach-Object { "$($_.Name) $($_.Status) $($_.StartType)" }
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyEnable, ProxyServer, AutoConfigURL
(Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run').PSObject.Properties | Where-Object Name -notlike 'PS*' | ForEach-Object Name
Get-ChildItem ([Environment]::GetFolderPath('Startup')) -EA 0 | ForEach-Object Name
```

Признаки чужого VPN: процессы выше, адаптеры с `Tunnel`, `Wintun`, `TAP`, `WireGuard`, `happ-xray`,
системный прокси `ProxyEnable=1` на `127.0.0.1:...`.

Если чужой VPN есть — выключи его сам, без отдельного вопроса (правило из `AGENT.md`). Скажи ученику
одной строкой: «У вас стоит Happ (или другой VPN). Два VPN вместе не работают, поэтому я его остановлю
и уберу из автозапуска. Программу не удаляю: если Clash Verge перестанет работать, его можно открыть
вручную». Рабочий (корпоративный) VPN не трогай, сначала спроси.

Собери, что выключать. Программы Clash Verge (`verge` в имени) — не чужие. Голые ядра `mihomo` и `clash`
в список не входят: их запускают и другие программы как локальный прокси без TUN, они не мешают.
Если в списке оказалось что-то, что не похоже на VPN-программу ученика, — не трогай это и спроси.

```powershell
$VpnRx    = 'happ|xray|sing-box|v2ray|hiddify|outline|amnezia|wireguard|nekoray|clashx|flclash|clash-win|clash for windows'
$VpnProcs = @(Get-Process | Where-Object { $_.Name -match $VpnRx -and $_.Name -notmatch 'verge' } | ForEach-Object Name | Sort-Object -Unique)
$VpnSvcs  = @(Get-Service | Where-Object { $_.Name -match $VpnRx -and $_.Name -notmatch 'verge' } | ForEach-Object Name)
$RunKey   = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run'
$VpnRun   = @((Get-ItemProperty $RunKey).PSObject.Properties | Where-Object { $_.Name -notlike 'PS*' -and $_.Name -match $VpnRx -and $_.Name -notmatch 'verge' } | ForEach-Object Name)
$Startup  = [Environment]::GetFolderPath('Startup')
$VpnLnk   = @(Get-ChildItem $Startup -EA 0 | Where-Object { $_.Name -match $VpnRx -and $_.Name -notmatch 'verge' } | ForEach-Object Name)
"processes: $($VpnProcs -join ', ') | services: $($VpnSvcs -join ', ') | run: $($VpnRun -join ', ') | startup: $($VpnLnk -join ', ')"
```

Убери из автозапуска пользователя (без прав администратора) и запиши, что было. Автозапуск выключается
так же, как кнопкой «Отключить» в Диспетчере задач → «Автозагрузка»: запись остаётся, ученик может
включить её обратно там же.

```powershell
if ($VpnProcs + $VpnSvcs + $VpnRun + $VpnLnk) {
$Backup = "$env:USERPROFILE\vpn-autostart-backup.txt"
$off = [byte[]](3,0,0,0,0,0,0,0,0,0,0,0)      # «Отключено» в Диспетчере задач
$ap  = 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\StartupApproved'
foreach ($k in "$ap\Run", "$ap\StartupFolder") { if (-not (Test-Path $k)) { New-Item $k -Force | Out-Null } }   # -Force по существующему разделу стёр бы его
$lines = @("$(Get-Date -Format s) выключено агентом (программы не удалены)")
foreach ($n in $VpnRun) { $lines += "Run: $n = $((Get-ItemProperty $RunKey).$n)"; Set-ItemProperty "$ap\Run" -Name $n -Value $off -Type Binary }
foreach ($n in $VpnLnk) { $lines += "Startup: $Startup\$n"; Set-ItemProperty "$ap\StartupFolder" -Name $n -Value $off -Type Binary }
foreach ($n in $VpnSvcs) { $s = Get-Service $n; $lines += "Service: $n $($s.Status) $($s.StartType)" }
$lines += "Processes: $($VpnProcs -join ', ')"
Add-Content -LiteralPath $Backup -Value $lines -Encoding UTF8
if ($VpnProcs) { Get-Process -Name $VpnProcs -EA 0 | Stop-Process -Force -EA 0 }   # процессы от имени системы остановит шаг 2
}
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name ProxyEnable -Value 0
```

Службы чужого VPN (у Happ — `HappService`, его `xray` работает от имени системы) останавливаются и
переводятся в `Disabled` в шаге 2, в том же окне администратора, что и установка. Если Clash Verge уже
установлен и шаги 2–3 ты пропускаешь, а у чужого VPN есть служба — запусти отдельно только блок
«другой VPN» из скрипта шага 2 (одно окно UAC).

Clash Verge Rev уже установлен? Тогда шаги 2–3 пропусти, если служба `clash_verge_service` есть и
работает; переходи к шагу 4 (профиль).

## Шаг 2. Скачать и установить Clash Verge Rev, поставить службу (одно окно UAC)

Официальные релизы: https://github.com/clash-verge-rev/clash-verge-rev/releases

```powershell
$latest = curl.exe -sI -o NUL -w "%{redirect_url}" https://github.com/clash-verge-rev/clash-verge-rev/releases/latest
$tag = $latest.Split('/')[-1]                 # например v2.5.10
$ver = $tag.TrimStart('v')
$arch = if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') { 'arm64' } else { 'x64' }
$setup = "$env:TEMP\ClashVerge-setup.exe"
curl.exe -sSL -m 600 -o $setup "https://github.com/clash-verge-rev/clash-verge-rev/releases/download/$tag/Clash.Verge_${ver}_${arch}-setup.exe"
"$tag $((Get-Item $setup).Length) bytes"      # должно быть десятки МБ
```

Если после установки окно Clash Verge не открывается (на старых Windows 10 нет компонента WebView2) —
скачай вместо обычного установщик `Clash.Verge_${ver}_${arch}_fixed_webview2-setup.exe` из того же релиза.

Установщик не подписан цифровой подписью (`Get-AuthenticodeSignature` пустой) — для этого проекта это
нормально, главное, что файл скачан с `github.com/clash-verge-rev`.

Все действия с правами администратора — **одним** скриптом, чтобы ученик нажал «Да» один раз.
Скажи ученику: «Сейчас появится окно Windows — нажмите „Да“».

```powershell
$admin = @'
$log = 'C:\Users\Public\clash-admin.log'; Start-Transcript $log -Force | Out-Null
Start-Process -FilePath '__SETUP__' -ArgumentList '/S' -Wait
& 'C:\Program Files\Clash Verge\resources\clash-verge-service-install.exe'
"service installer exit: $LASTEXITCODE"
# --- другой VPN (шаг 1): остановить и убрать из автозапуска, программу не удалять ---
foreach ($n in '__VPN_SVCS__'.Split(',', [StringSplitOptions]::RemoveEmptyEntries)) {
  Get-Service $n -EA 0 | % { Stop-Service $_.Name -Force -EA 0; Set-Service $_.Name -StartupType Disabled; "vpn service off: $($_.Name)" } }
foreach ($n in '__VPN_PROCS__'.Split(',', [StringSplitOptions]::RemoveEmptyEntries)) { Get-Process $n -EA 0 | Stop-Process -Force -EA 0 }
Get-Service clash_verge_service | % { "clash service: $($_.Status) $($_.StartType)" }
Stop-Transcript | Out-Null
'@
$admin = $admin.Replace('__SETUP__', $setup)     # полный путь: у окна администратора может быть другой TEMP
$admin = $admin.Replace('__VPN_SVCS__', ($VpnSvcs -join ',')).Replace('__VPN_PROCS__', ($VpnProcs -join ','))
[IO.File]::WriteAllText('C:\Users\Public\clash-admin.ps1', $admin)
Start-Process powershell -Verb RunAs -Wait -WindowStyle Hidden -ArgumentList '-NoProfile -ExecutionPolicy Bypass -File "C:\Users\Public\clash-admin.ps1"'
Get-Content 'C:\Users\Public\clash-admin.log' | Select-String 'exit|service|vpn|error|Exception'
Remove-Item 'C:\Users\Public\clash-admin.ps1', 'C:\Users\Public\clash-admin.log' -EA 0
```

Ожидается: `C:\Program Files\Clash Verge\clash-verge.exe` существует, служба
`clash_verge_service` — `Running Automatic`. Если ученик нажал «Нет» — объясни и повтори.

## Шаг 3. Первый запуск (создаёт папку настроек)

```powershell
$Exe = 'C:\Program Files\Clash Verge\clash-verge.exe'
$DD  = "$env:APPDATA\io.github.clash-verge-rev.clash-verge-rev"
if (-not (Test-Path "$DD\verge.yaml")) { Start-Process $Exe; Start-Sleep 15 }
Get-Process clash-verge -EA 0 | Stop-Process -Force -EA 0
Start-Sleep 2
Get-ChildItem $DD | ForEach-Object Name
```

Если ты в песочнице агента и окно Clash не появляется или сразу закрывается — запускай через Проводник,
тогда программа получит обычное окружение пользователя: `explorer.exe "C:\Program Files\Clash Verge\clash-verge.exe"`.

## Шаг 4. Профиль (без кликов)

```powershell
$tplUrl = "https://raw.githubusercontent.com/PavelDumbrao/google-lt-proxy-kit/main/config/$Mode.template.yaml"
$tpl = "$env:TEMP\lt.template.yaml"
curl.exe -sSL -o $tpl $tplUrl
$utf8 = New-Object Text.UTF8Encoding $false
$t = [IO.File]::ReadAllText($tpl, $utf8)
$t = (($t -split "`r?`n") | Where-Object { $_ -notmatch '^\s*#' }) -join "`n"     # без комментариев
$t = $t.Replace('server: HOST', "server: $H").Replace('port: PORT', "port: $P")
$t = $t.Replace('username: LOGIN', "username: '" + $U.Replace("'", "''") + "'").Replace('password: PASSWORD', "password: '" + $W.Replace("'", "''") + "'")
if ($t -cmatch 'server: HOST|LOGIN|PASSWORD|port: PORT') { throw 'placeholders left' }
if ($t -match '[^\x00-\x7F]') { throw 'non-ASCII in profile' }

New-Item "$DD\profiles" -ItemType Directory -Force | Out-Null
$Uid = 'Lltproxy01'
$Prof = "$DD\profiles\$Uid.yaml"
[IO.File]::WriteAllText($Prof, $t, $utf8)
[IO.File]::WriteAllText("$env:USERPROFILE\lt-proxy.yaml", $t, $utf8)      # копия для ученика

# Свои списки ученика (AGENT-SITES.md): создать пустыми, существующие не трогать
New-Item "$DD\rules" -ItemType Directory -Force | Out-Null
foreach ($n in 'my-direct', 'my-proxy') { if (-not (Test-Path "$DD\rules\$n.yaml")) { [IO.File]::WriteAllText("$DD\rules\$n.yaml", "payload:`n", $utf8) } }
# Список российских сайтов geosite.dat: Clash Verge кладёт его сам при первом запуске
if (-not (Test-Path "$DD\geosite.dat")) { Copy-Item 'C:\Program Files\Clash Verge\resources\geosite.dat' $DD -EA 0 }

& 'C:\Program Files\Clash Verge\verge-mihomo.exe' -t -d $DD -f $Prof 2>&1 | Select-Object -Last 1
```

Последняя строка должна заканчиваться на `test is successful`. Иначе исправь профиль, ничего не
включай дальше.

Подключи профиль и включи TUN, автозапуск и тихий старт:

```powershell
$pf = "$DD\profiles.yaml"
if (Test-Path $pf) { Copy-Item $pf "$pf.bak" -Force }
$ts = [int][double]::Parse((Get-Date -UFormat %s))
$profiles = "current: $Uid`nitems:`n- uid: $Uid`n  type: local`n  name: $Mode`n  desc: LT proxy`n  file: $Uid.yaml`n  updated: $ts`n"
[IO.File]::WriteAllText($pf, $profiles, $utf8)

$vf = "$DD\verge.yaml"
$v = if (Test-Path $vf) { Copy-Item $vf "$vf.bak" -Force; [IO.File]::ReadAllText($vf, $utf8) } else { '' }
foreach ($kv in @(@('enable_tun_mode','true'), @('enable_auto_launch','true'), @('enable_silent_start','true'), @('enable_system_proxy','false'))) {
  $k = $kv[0]; $val = $kv[1]
  if ($v -match "(?m)^${k}:") { $v = [regex]::Replace($v, "(?m)^${k}:.*$", "${k}: $val") } else { $v = $v.TrimEnd() + "`n${k}: $val`n" }
}
[IO.File]::WriteAllText($vf, $v, $utf8)
```

Если у ученика в Clash уже были свои профили — не затирай `profiles.yaml`: добавь в `items` новую запись
и поменяй только `current:`. Запасной вариант без правки файлов: ученик сам в Clash Verge →
«Профили» → «Новый» → «Локальный» → выбрать `%USERPROFILE%\lt-proxy.yaml` → нажать на профиль;
«Настройки» → «Режим TUN» вкл., «Автозапуск» вкл.

## Шаг 5. Автозапуск и сторож

```powershell
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run' -Name 'Clash Verge' -Value "`"$Exe`""
Set-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name ProxyEnable -Value 0

$vbs = "$env:USERPROFILE\clash-watchdog.vbs"
$code = 'Set s=GetObject("winmgmts:").ExecQuery("select * from Win32_Process where Name=''clash-verge.exe''")' + "`r`n" +
        'If s.Count=0 Then CreateObject("WScript.Shell").Run """C:\Program Files\Clash Verge\clash-verge.exe""",0,False' + "`r`n"
[IO.File]::WriteAllText($vbs, $code)
schtasks /Create /TN 'Clash Verge watchdog' /SC MINUTE /MO 3 /TR "wscript.exe `"$vbs`"" /F | Out-Null
```

Сторож раз в 3 минуты поднимает Clash, если его закрыли, без мигающих окон.

## Шаг 6. Запустить и дождаться TUN

```powershell
Get-Process clash-verge -EA 0 | Stop-Process -Force -EA 0     # ядро verge-mihomo не трогай
Start-Sleep 2; Start-Process $Exe
for ($i = 0; $i -lt 25; $i++) {
  $tun = Get-NetAdapter -EA 0 | Where-Object { $_.Status -eq 'Up' -and $_.InterfaceDescription -match 'Meta' }
  $loc = (curl.exe -s -m 10 https://api.anthropic.com/cdn-cgi/trace) -match '^loc=' -replace 'loc=',''
  if ($tun -and $loc -and $loc -ne 'RU') { "TUN up, Claude sees: $loc"; break }
  Start-Sleep 3
}
```

Если ты сам работаешь через сетевое подключение (удалённый терминал, облачный агент), связь может
пропасть на несколько секунд при включении TUN — это нормально.

## Шаг 7. Проверить

```powershell
'NotebookLM : ' + (curl.exe -s -m 20 -L -o NUL -w '%{url_effective}' https://notebooklm.google.com/)
'Gemini     : ' + (curl.exe -s -m 20 -o NUL -w '%{http_code}' https://gemini.google.com/app)
'Claude API : ' + (((curl.exe -s -m 20 https://api.anthropic.com/cdn-cgi/trace) -match '^(ip|loc)=') -join ' ')
'claude.ai  : ' + (((curl.exe -s -m 20 https://claude.ai/cdn-cgi/trace) -match '^(ip|loc)=') -join ' ')
'ipinfo     : ' + (curl.exe -s -m 20 https://ipinfo.io/country)
'Госуслуги  : ' + (curl.exe -s -m 20 -o NUL -w '%{http_code}' https://www.gosuslugi.ru/)
# только для full-lt:
'Telegram IP: ' + (curl.exe -s -m 10 -o NUL -w '%{http_code} %{time_total}s' http://149.154.167.92/api)
'YouTube    : ' + (curl.exe -s -m 20 -o NUL -w '%{http_code}' https://www.youtube.com/)
```

| Проверка | google-lt | full-lt |
|---|---|---|
| NotebookLM | `https://notebook.google.com/` без `location=unsupported` | то же |
| Gemini | `200` | `200` |
| Claude API / claude.ai | `ip=` адрес прокси, `loc=` не `RU` (обычно `AT`) | то же |
| ipinfo (обычный зарубежный сайт) | `RU` — остальной интернет напрямую | страна прокси (`AT`/`LT`) |
| Госуслуги | `200` | `200` (напрямую) |
| Telegram по IP | — | `404` меньше чем за секунду |

`claude.ai/login` в `curl.exe` может отдать `403` — это защита Cloudflare от не-браузеров, не блокировка.

## Шаг 8. Claude Code и Claude Desktop

TUN перехватывает их трафик сам: **прокси в `settings.json` Claude Code не прописывай**, логин и пароль
прокси туда не клади. Если там уже есть чужой `HTTPS_PROXY`, спроси ученика, убрать ли его.

Если ученик просит поставить:
- **Claude Code** (без прав администратора): `irm https://claude.ai/install.ps1 | iex`. Установщик может
  написать, что `C:\Users\...\.local\bin` нет в PATH — добавь сам:
  ```powershell
  $lb = "$env:USERPROFILE\.local\bin"; $up = [Environment]::GetEnvironmentVariable('Path','User')
  if ($up -notmatch [regex]::Escape($lb)) { [Environment]::SetEnvironmentVariable('Path', ($up.TrimEnd(';') + ';' + $lb), 'User') }
  ```
  Git for Windows желателен (даёт Bash для Claude Code): `winget install --id Git.Git -e --silent --accept-package-agreements --accept-source-agreements` (будет окно UAC).
- **Claude Desktop** (приложение, вкладка Code внутри): https://claude.ai/download или Microsoft Store.
  Устанавливается как приложение Store, ярлык на рабочий стол сам не кладёт. Сделать ярлык:
  ```powershell
  $id = (Get-StartApps | Where-Object Name -eq 'Claude' | Select-Object -First 1).AppID
  $l = (New-Object -ComObject WScript.Shell).CreateShortcut((Join-Path ([Environment]::GetFolderPath('Desktop')) 'Claude.lnk'))
  $l.TargetPath = 'C:\Windows\explorer.exe'; $l.Arguments = "shell:AppsFolder\$id"; $l.Save()
  ```
  Рабочий стол может быть не на `C:` — всегда бери путь из `GetFolderPath('Desktop')`.

Вход в аккаунт Claude делает ученик сам. После включения TUN полностью перезапустить Claude Desktop /
Claude Code (старые соединения живут пару минут).

## Шаг 9. Попросить ученика проверить руками

1. Перезапустить браузер, открыть https://notebooklm.google.com и https://gemini.google.com, войти.
2. Если есть Google Antigravity — перезапустить и войти.
3. Claude Desktop / Claude Code — перезапустить, отправить любое сообщение.
4. Режим full-lt: Telegram Desktop сам переподключится за 10–30 секунд.

## Если что-то не так

| Симптом | Причина | Что делать |
|---|---|---|
| `whoami` не найден, PowerShell падает `8009001d` | пустое окружение | шаг 0 |
| NotebookLM `location=unsupported`, Claude `loc=DE`/другая страна | жив чужой VPN (`xray`, адаптер `happ-xray`) | шаг 1–2: остановить процесс от администратора, службу в `Disabled` |
| Claude `loc=RU` | TUN не поднялся / профиль не принят | `Get-NetAdapter` (адаптер `Meta`), проверить профиль `verge-mihomo -t`, перезапуск `clash-verge.exe`, подождать 40 с |
| Вдруг всё пошло напрямую после правки профиля | профиль испорчен кодировкой | переписать профиль заново шагом 4 (только `ReadAllText/WriteAllText`) |
| `Stop-Process verge-mihomo`: «Отказано в доступе» | ядро — служба SYSTEM | норма; перезапускать только `clash-verge.exe` |
| Telegram висит на «connecting», `http://149.154.167.92/api` → `000` за 5 с | DPI рвёт SOCKS к IP Telegram | профиль full-lt с `LT-TG` (`dialer-proxy: LT`) и `skip-dst-address` |
| Telegram «connecting» при прямом подключении к IP | в самом Telegram прописан прокси старого VPN (`127.0.0.1:10809`) | Telegram → Настройки → Продвинутые → Тип соединения → «Без прокси» |
| Claude показывает «Вена» | так геобазы видят литовский IP | норма |
| Сбербанк в `curl.exe`: `SEC_E_UNTRUSTED_ROOT` | нет сертификата Минцифры | не про прокси |
| Всё перестало работать, интернет напрямую есть | кончился/сменился прокси в CyberYozh | новый файл → шаг 4 → шаг 6 |

## Как выключить и удалить (сказать ученику)

- Выключить: в трее Clash Verge → «Настройки» → выключить «Режим TUN» или закрыть приложение
  (сторож через 3 минуты запустит его снова; чтобы не запускал — отключить задачу «Clash Verge watchdog»).
- Удалить: удалить задачу `schtasks /Delete /TN "Clash Verge watchdog" /F`, значение `Clash Verge` в
  `HKCU\...\Run`, файл `%USERPROFILE%\clash-watchdog.vbs`, затем «Параметры → Приложения → Clash Verge →
  Удалить» (служба удалится вместе с программой).
- Прежний VPN не удалён. Если Clash Verge перестал работать: в Clash Verge выключить «Режим TUN», потом
  открыть прежний VPN вручную из меню «Пуск». Вернуть его в автозапуск: Диспетчер задач → «Автозагрузка»
  → «Включить»; его службу — «Службы» → тип запуска «Автоматически» (что было — в
  `%USERPROFILE%\vpn-autostart-backup.txt`). Перед этим убрать Clash Verge из автозапуска, иначе два VPN
  будут спорить.
