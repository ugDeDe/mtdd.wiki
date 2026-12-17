# API и мониторинг

Для быстрой проверки на сервере используйте `sudo mtdd-ctl status`. Для наблюдения в реальном времени — `sudo mtdd-ctl metrics --watch`.

## Что проверять в панели

| Запрос | Что показывает |
| --- | --- |
| `GET /v1/health` | Отвечает ли процесс управления |
| `GET /v1/ready` | Есть ли включённый пользователь и готовое соединение с Middle-End (ME) Telegram |
| `GET /v1/status` | Состояние прокси, счётчики и пулы ME |
| `GET /v1/stats/users` | Нагрузка по пользователям |
| `GET /v1/web` | Сессии и потоки WEB-шлюза |

После штатной установки можно проверить готовность локально, не копируя токен в историю команд:

```bash
sudo bash -c 'source /etc/mtdd/credentials.env
curl -sS -i -H "Authorization: Bearer $MTDD_API_TOKEN" http://127.0.0.1:9090/v1/ready'
```

Для панели наблюдения используйте отдельный токен `read`. Он не позволяет изменять пользователей или получать ссылки с секретами. Управляющий API работает по HTTP: оставьте его на loopback и подключайтесь с другого сервера через защищённый туннель.

## Метрики Prometheus

Отдельный слушатель по умолчанию — `127.0.0.1:9091`, путь `/metrics`. Если задан токен `metrics`, передавайте его в заголовке `Authorization: Bearer …`. Токен `read` для этого порта не подходит.

| Что заметили | Что проверить |
| --- | --- |
| Клиенты долго подключаются | Сопоставьте `mtdd_me_pool_ready` с `mtdd_me_pool_target` по DC. Проверьте рост `mtdd_me_creation_failures_total`. |
| Растёт расход памяти | Сравните `mtdd_buffer_budget_bytes` с `global_buffer_bytes`. Этот счётчик отражает буферы, а не весь RSS процесса. |
| Новые соединения принимаются с паузами | Проверьте прирост `mtdd_buffer_budget_refusals_total` по `kind`. Значение `accept` относится к приёму, `client_read` — к чтению клиентов. |

[Справочник API](https://github.com/ugDeDe/mtdd/blob/main/docs/API.md) · [Все метрики](https://github.com/ugDeDe/mtdd/blob/main/docs/METRICS.md)
