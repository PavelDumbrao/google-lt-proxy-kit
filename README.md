# Google, Claude и Telegram через литовский прокси (Windows и macOS)

Набор для ИИ-агента ученика: агент сам ставит Clash Verge Rev и настраивает компьютер так, что
**Gemini, NotebookLM, AI Studio, Google Antigravity**, вход в аккаунт Google и **Claude** (Claude Code,
Claude Desktop, claude.ai) идут через литовский прокси (CyberYozh или похожий SOCKS5). По желанию —
ещё **Telegram и все зарубежные сайты**. Российские сайты и остальной интернет идут как обычно.

Агент сам определяет систему и берёт подробную пошаговую инструкцию для Windows или для macOS.

## Как пользоваться

1. Скачайте файл прокси (в кабинете CyberYozh — кнопка «Скачать .txt», протокол SOCKS5) и сохраните его на компьютер.
2. Откройте своего агента (Claude Code, Codex, OpenCode, ZCode) и вставьте:

```text
Открой https://github.com/PavelDumbrao/google-lt-proxy-kit и выполни задание из файла AGENT.md
(сырой текст: https://raw.githubusercontent.com/PavelDumbrao/google-lt-proxy-kit/main/AGENT.md).
Мой файл прокси: <путь к файлу>
Режим: google-lt (только Google и Claude) или full-lt (ещё Telegram и все зарубежные сайты).
```

3. Делайте то, что попросит агент: на Windows — нажать «Да» в окне Windows (1–2 раза), на macOS —
   один раз ввести пароль от компьютера.
4. В конце перезапустите браузер, Claude и Antigravity.

Если Claude Code у вас пока не запускается, дайте это задание другому агенту (Codex, OpenCode, ZCode).

## Режимы

| Режим | Через прокси | Напрямую |
|---|---|---|
| `google-lt` (по умолчанию) | Google, Claude | всё остальное |
| `full-lt` | Google, Claude, Telegram, все зарубежные сайты | российские сайты, звонки (UDP), Windows Update, Zoom |

## Только Claude Code, без Clash Verge Rev

Если нужен только Claude Code в терминале и ставить Clash Verge Rev нельзя (нет прав администратора),
вставьте агенту:

```text
Открой https://raw.githubusercontent.com/PavelDumbrao/google-lt-proxy-kit/main/AGENT-CLAUDE-CODE.md
и выполни это задание от начала до конца.
Мой прокси (SOCKS5, host:port:login:password): <строка прокси>
```

## Что внутри

- [`AGENT.md`](AGENT.md) — точка входа: файл прокси CyberYozh, проверка, выбор режима и системы.
- [`AGENT-WINDOWS.md`](AGENT-WINDOWS.md) — подробно для Windows 10/11: установка, служба, профиль без
  кликов, автозапуск, сторож, проверки, все известные грабли.
- [`AGENT-MACOS.md`](AGENT-MACOS.md) — то же для macOS (Apple Silicon и Intel).
- [`AGENT-CLAUDE-CODE.md`](AGENT-CLAUDE-CODE.md) — только Claude Code через локальный mihomo.
- [`config/google-lt.template.yaml`](config/google-lt.template.yaml) — профиль: Google и Claude → прокси.
- [`config/full-lt.template.yaml`](config/full-lt.template.yaml) — профиль: ещё Telegram (через вложенный
  прокси, обходит DPI) и все зарубежные сайты.
- [`config/claude-code.template.yaml`](config/claude-code.template.yaml) — конфиг mihomo для задания «только Claude Code».

## Частые вопросы

- **Claude показывает «Вена».** Литовский IP CyberYozh в базах геолокации числится в Австрии. Это нормально.
- **Telegram висит на «connecting…».** Нужен режим `full-lt`: в нём Telegram идёт через вложенный прокси,
  который не режет DPI провайдера.
- **Стоит другой VPN (Happ, Hiddify, v2rayN…).** Агент спросит разрешение и выключит его: два VPN вместе
  не работают.

## Как выключить

Clash Verge Rev → выключить «Режим TUN» или закрыть приложение. Интернет вернётся как был.
Как удалить полностью — в конце инструкции для вашей системы.

## Безопасность

- Файл прокси и готовый профиль — личные. Не публикуйте и не пересылайте.
- В репозитории нет ни одного логина и пароля: агент подставляет их у вас на компьютере.
