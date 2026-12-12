# Команда `curl` – проверка HTTP и загрузка файлов

## Первые шаги

`curl` обращается к адресу сайта из терминала. Скопируйте первую команду и нажмите Enter. Вы увидите текст HTML, из которого браузер строит страницу. У следующих команд другие задачи: сохранить страницу или узнать, ответил ли сервер.

```bash
# Получить страницу и показать её в терминале
curl https://example.org/
# Создать отдельную учебную папку
demo=$(mktemp -d)
# Скачать ту же страницу в файл page.html
curl -o "$demo/page.html" https://example.org/
# Проверить размер файла и посмотреть начало текста
wc -c "$demo/page.html"
head -c 120 "$demo/page.html"
# Напечатать перевод строки после первых 120 байт
printf '\n'
# Показать только заголовки ответа
curl -I https://example.org/
```

В начале ответа `-I` ищите HTTP-статус. `200` означает успешный ответ, `301` или `302` — переход на другой адрес, `404` — запрошенный ресурс не найден. Для перехода по перенаправлениям добавьте `-L`. Нажмите Ctrl+C, чтобы остановить долгую загрузку.

**`curl`** помогает проверить HTTP-ответ, отделить заголовки от тела и измерить время запроса. Для автоматизации задавайте предел времени, проверяйте код завершения и сохраняйте загрузку во временный файл.

## ⚙️ Популярные команды

```bash
# Запросить заголовки методом HEAD
curl -sS -I --max-time 10 https://example.org/
# Вывести HTTP-код и время GET без тела
curl -sS -o /dev/null --max-time 10 -w 'HTTP %{http_code}, время %{time_total} с\n' https://example.org/
```

## 📖 Полезные опции

| Опция или команда     | Описание                                                      |
| --------------------- | ------------------------------------------------------------- |
| `-I`                  | Отправить HEAD и вывести заголовки                            |
| `-sS`                 | Скрыть индикатор прогресса и показать ошибки                  |
| `-f`                  | Завершиться с ошибкой при большинстве HTTP-ответов 400 и выше |
| `-L`                  | Переходить по перенаправлениям                                |
| `--connect-timeout N` | Ограничить этап соединения                                    |
| `--max-time N`        | Ограничить всё выполнение                                     |
| `-o ФАЙЛ`             | Записать тело в файл                                          |

## 🧪 Примеры команд с пояснениями

```bash
# Сохранить успешный ответ и отдельно его заголовки
dir=$(mktemp -d)
# Сохранить заголовки и опубликовать тело после успешного запроса
curl -fsSL --connect-timeout 5 --max-time 15 -D "$dir/headers" \
    -o "$dir/body.tmp" https://example.org/ && mv "$dir/body.tmp" "$dir/body"
# Проверить размер полученного файла
wc -c < "$dir/body"
```

HEAD и GET могут обрабатываться сервером по-разному. Для проверки конкретного endpoint используйте тот же метод, что и клиент. Без `-f` успешная передача страницы с ошибкой 404 обычно даёт код завершения 0.

## 🛠 Повседневные задачи

### Выполнить GET и измерить этапы запроса

```bash
# Получить тело обычным GET с ограничением времени
curl -fsS --max-time 10 https://example.org/
# Отбросить тело и измерить накопленное время от начала запроса
curl -sS -o /dev/null --max-time 10 \
    -w 'HTTP=%{http_code} DNS=%{time_namelookup} TCP=%{time_connect} TLS=%{time_appconnect} FIRST=%{time_starttransfer} TOTAL=%{time_total}\n' \
    https://example.org/
```

Для прямого HTTPS-соединения разность TLS и TCP помогает оценить этап TLS. Прокси и переходы по редиректам меняют картину. HTTP-код 000 означает, что клиент не получил HTTP-статус. Опция `-I` использует HEAD, который сервер может обрабатывать иначе, чем GET.

### Воспроизвести редирект на локальном сервере

Следующие три блока рассчитаны на одну оболочку. Python выбирает свободный порт, а сервер слушает только loopback.

```bash
# Создать страницу с заранее известным содержимым
site=$(mktemp -d)
mkdir -p "$site/public/docs"
printf 'ready\n' > "$site/public/docs/index.html"
# Запустить локальный стенд и сохранить выбранный порт
python3 - "$site" <<'PY' > "$site/server.log" 2>&1 &
from functools import partial
from http.server import SimpleHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
import sys
lab = Path(sys.argv[1])
# Публикуем только учебную папку public
handler = partial(SimpleHTTPRequestHandler, directory=lab / 'public')
with ThreadingHTTPServer(('127.0.0.1', 0), handler) as server:
    (lab / 'port').write_text(str(server.server_port))
    server.serve_forever()
PY
# Дождаться готовности сервера и собрать адрес
server_pid=$!
for i in {1..50}; do [[ -s "$site/port" ]] && break; sleep 0.1; done
base="http://127.0.0.1:$(cat "$site/port")"
# Увидеть 301 и адрес назначения без перехода
curl --noproxy '*' -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "$base/docs"
# Разрешить переход и получить ready
curl --noproxy '*' -fsSL --max-redirs 2 "$base/docs"
```

### Разобрать ошибку HTTP вместе с телом ответа

```bash
# Сохранить и ответ сервера, и код ошибки curl
rc=0
curl --noproxy '*' -sS --fail-with-body --max-time 5 \
    -D "$site/headers" -o "$site/error.html" "$base/missing" || rc=$?
# Проверить статус 404, код curl 22 и наличие диагностического тела
head -n 1 "$site/headers"
test "$rc" -eq 22 && test -s "$site/error.html"
```

Код 6 означает ошибку разрешения имени, 7 — подключения, 28 — тайм-аут. Перед включением повторов учитывайте, может ли повтор запроса ещё раз изменить состояние сервера.

### Проверить результат до публикации файла

```bash
# Принять ответ во временный файл и проверить содержимое
curl --noproxy '*' -fsS --max-time 5 "$base/docs/" -o "$site/result.tmp" &&
    grep -Fxq 'ready' "$site/result.tmp" &&
    mv "$site/result.tmp" "$site/result"
# Посмотреть результат и остановить тестовый сервер
cat "$site/result"
kill "$server_pid"
wait "$server_pid" || true
```

Даже с HTTP 200 в теле может оказаться страница входа. Для JSON проверьте структуру парсером, для файла — контрольную сумму из доверенного источника.
