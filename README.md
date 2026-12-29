<p><picture>
  <source media="(max-width: 600px)" srcset="docs/banner-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
  <img src="docs/banner-light.svg" width="100%" alt="System Monitor: сводка о сервере">
</picture></p>

Вводите на сервере `s` и сразу видите, как у него дела. Это один файл на Bash, без Python и Node.js.

<p><img src="docs/terminal.svg" width="100%" alt="Сводка в терминале: система, память, диск, Docker, сеть, службы, tmux и обновления"></p>

<sub>Значения на картинке выдуманные.</sub>

## Установка

```bash
curl -fsSL https://raw.githubusercontent.com/KimberlyWay/sys-monitor/main/install.sh | bash
```

Скрипт кладёт себя в `/usr/local/bin/s`, для этого спросит `sudo`.

## Команды

| Команда | Что делает |
|---|---|
| `s` | Показать сводку |
| `s --autostart` | Показывать её при каждом входе по SSH |
| `s --autostart-remove` | Больше не показывать при входе |
| `s --uninstall` | Удалить программу |

## Что в сводке

| Строка | Что показывает |
|---|---|
| **Система** | Пользователь, версия ОС, IP, страна, время работы, нагрузка |
| **Memory, Disk space** | Занято и свободно, с полосками |
| **Activity** | Сколько контейнеров Docker запущено, скорость сети за секунду |
| **Services** | Работают ли UFW, Caddy и SSH. Caddy находит и в Docker |
| **Tmux sessions** | Сколько сессий открыто |
| **Updates** | Сколько пакетов ждут обновления |

## Что нужно

- Linux или WSL. Лучше всего Ubuntu и Debian: обновления считаются через `apt`, в других системах там будет 0.
- `curl`. Docker и tmux не обязательны: без них в этих строках будет 0 и «no sessions».
- Страна определяется по IP через ipinfo.io, а если её нет в коротком списке, через ip-api.com. Поэтому при запуске сервер обращается к этим сайтам.
