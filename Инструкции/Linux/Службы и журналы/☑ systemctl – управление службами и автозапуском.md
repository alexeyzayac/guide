# Команда `systemctl` – управление службами и автозапуском

**`systemctl`** управляет юнитами systemd. Полезно отдельно проверять, запущена ли служба сейчас (`is-active`) и включена ли она в автозапуск (`is-enabled`). Примеры с работающим менеджером рассчитаны на Linux с systemd.

## ⚙️ Популярные команды

```bash
systemctl --no-pager --failed
systemctl list-unit-files --type=service --no-pager
systemctl show systemd-journald.service -p ActiveState -p SubState -p MainPID
```

## 📖 Полезные опции

| Опция или команда | Описание                                                             |
| ----------------- | -------------------------------------------------------------------- |
| `--failed`        | Показать юниты в состоянии failed                                    |
| `--type=service`  | Выбрать службы                                                       |
| `--no-pager`      | Печатать прямо в терминал                                            |
| `-p ИМЯ`          | Выбрать свойство для show                                            |
| `--root=КАТАЛОГ`  | Работать с файлами юнитов в другом корне для поддерживаемых операций |

## 🧪 Примеры команд с пояснениями

```bash
# Проверить включение автозапуска на учебном дереве
lab=$(mktemp -d)
mkdir -p "$lab/etc/systemd/system"
cat > "$lab/etc/systemd/system/demo.service" <<'UNIT'
[Service]
Type=oneshot
ExecStart=/bin/true
[Install]
WantedBy=multi-user.target
UNIT
systemctl --root="$lab" enable demo.service
systemctl --root="$lab" is-enabled demo.service
systemctl --root="$lab" disable demo.service
```

`enable` создаёт связи для автозапуска. Для одновременного запуска используют `enable --now`. После изменения файла юнита выполните `systemctl daemon-reload`, затем примените изменение к нужной службе. Команда `reload` просит саму службу перечитать её конфигурацию, если служба это поддерживает.
