# Google, Claude, ChatGPT и Telegram через литовский прокси (Windows и macOS)

Набор для ИИ-агента ученика: агент сам ставит Clash Verge Rev и настраивает компьютер так, что
**Gemini, NotebookLM, AI Studio, Google Antigravity**, вход в аккаунт Google и **Claude** (Claude Code,
Claude Desktop, claude.ai) и **ChatGPT** (chatgpt.com, OpenAI API, Codex) идут через литовский прокси
(CyberYozh или похожий SOCKS5). Все ИИ-сервисы собраны в одну группу `AI`. Вместе с ними —
**Telegram и все зарубежные сайты**. Российские сайты идут напрямую, как обычно.

Агент сам определяет систему и берёт подробную пошаговую инструкцию для Windows или для macOS.

## Как пользоваться

1. Скачайте файл прокси (в кабинете CyberYozh — кнопка «Скачать .txt», протокол SOCKS5) и сохраните его на компьютер.
2. Откройте своего агента (Claude Code, Codex, OpenCode, ZCode) и вставьте:

```text
Открой https://github.com/PavelDumbrao/google-lt-proxy-kit и выполни задание из файла AGENT.md
(сырой текст: https://raw.githubusercontent.com/PavelDumbrao/google-lt-proxy-kit/main/AGENT.md).
Мой файл прокси: <путь к файлу>
Режим: full-lt.
```

Режим `full-lt` стоит по умолчанию: через прокси идут Google, Claude, ChatGPT, Telegram и все зарубежные сайты.
Если нужны только ИИ-сервисы (Google, Claude, ChatGPT), а остальной интернет пусть идёт напрямую, замените последнюю строку
на `Режим: google-lt.`

3. Делайте то, что попросит агент: на Windows — нажать «Да» в окне Windows (1–2 раза), на macOS —
   один раз ввести пароль от компьютера.
4. В конце перезапустите браузер, Claude и Antigravity.

Если Claude Code у вас пока не запускается, дайте это задание другому агенту (Codex, OpenCode, ZCode).

## Режимы

| Режим | Через прокси | Напрямую |
|---|---|---|
| `full-lt` (по умолчанию) | Google, Claude, ChatGPT, Telegram, все зарубежные сайты | российские сайты, звонки (UDP), Windows Update, Zoom |
| `google-lt` | Google, Claude, ChatGPT | всё остальное |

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
- [`AGENT-CHINA.md`](AGENT-CHINA.md) — особенности для материкового Китая (за GFW): цепочка через рабочий
  VPN (`CN-OUT → LT`) только для ИИ, обход сбросов GFW и `429`, китайский DNS и WeChat/Китай напрямую.
- [`AGENT-SITES.md`](AGENT-SITES.md) — проверить сайт и пустить его напрямую или через прокси (списки ученика).
- [`AGENT-CLAUDE-CODE.md`](AGENT-CLAUDE-CODE.md) — только Claude Code через локальный mihomo.
- [`config/google-lt.template.yaml`](config/google-lt.template.yaml) — профиль: Google, Claude и ChatGPT (группа `AI`) → прокси.
- [`config/full-lt.template.yaml`](config/full-lt.template.yaml) — профиль: ещё Telegram (через вложенный
  прокси, обходит DPI) и все зарубежные сайты.
- [`config/claude-code.template.yaml`](config/claude-code.template.yaml) — конфиг mihomo для задания «только Claude Code».

## Частые вопросы

- **Claude показывает «Вена».** Литовский IP CyberYozh в базах геолокации числится в Австрии. Это нормально.
- **Сайт не открывается, тормозит или пишет «недоступно в вашей стране».** Российские сайты идут напрямую
  (примерно 98% сервисов: `.ru`/`.рф`, общий список российских сервисов и всё на российских адресах),
  остальное через прокси. Если какой-то сайт пошёл не туда, напишите агенту:
  «Проверь сайт example.com по заданию https://raw.githubusercontent.com/PavelDumbrao/google-lt-proxy-kit/main/AGENT-SITES.md».
  Он проверит маршрут и при необходимости внесёт сайт в ваш список «напрямую» или «через прокси».
  Можно и прямо: «Пусти example.ru напрямую» / «Пусти example.com через прокси».
- **ChatGPT не открывается или пишет «unsupported country».** Профиль собран до 04.12.2026, в нём не было
  доменов OpenAI. Попросите агента: «Обнови профиль Clash Verge по свежему шаблону из набора
  google-lt-proxy-kit, режим оставь прежний». Все ИИ-сервисы теперь в одной группе `AI`.
- **Telegram висит на «connecting…».** Скорее всего, профиль собран в режиме `google-lt`. Попросите агента
  переключить на `full-lt`: в нём Telegram идёт через вложенный прокси, который не режет DPI провайдера.
- **Стоит другой VPN (Happ, Hiddify, v2rayN…).** Агент сам остановит его и уберёт из автозапуска: два VPN
  вместе не работают. Программу он не удаляет. Если Clash Verge вдруг перестанет работать, выключите в нём
  «Режим TUN» и откройте прежний VPN вручную.
- **Я нахожусь в Китае (за GFW).** В материковом Китае файрвол режет прямой `SOCKS5` и рвёт Google через
  обычный `HTTP`, поэтому нужен особый профиль с цепочкой через ваш рабочий в Китае VPN (`CN-OUT → LT`,
  подробнее в [`AGENT-CHINA.md`](AGENT-CHINA.md)). Просто допишите в запрос агенту: «Я в Китае, выполни
  также AGENT-CHINA.md» — агент сам встроит ваш сервер из Happ/Hiddify в Clash Verge, пустит через
  литовский прокси только Google/Claude/ChatGPT, а Telegram и остальной интернет — через сервер VPN
  (WeChat и китайские сайты пойдут напрямую).

## Как выключить

Clash Verge Rev → выключить «Режим TUN» или закрыть приложение. Интернет вернётся как был.
Как удалить полностью — в конце инструкции для вашей системы.

## Безопасность

- Файл прокси и готовый профиль — личные. Не публикуйте и не пересылайте.
- В репозитории нет ни одного логина и пароля: агент подставляет их у вас на компьютере.
