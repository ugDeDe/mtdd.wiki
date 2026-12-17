# Конфигурация и обновления

Пути при установке штатным скриптом:

| Файл | Назначение |
| --- | --- |
| `/etc/mtdd/config.json` | Адреса, порты, режимы, лимиты и параметры соединений |
| `/etc/mtdd/credentials.env` | Токены управления |
| `/var/lib/mtdd/users.json` | Пользователи, секреты и политики |

## Изменить настройки

```bash
sudo cp -a /etc/mtdd/config.json /etc/mtdd/config.json.bak
sudoedit /etc/mtdd/config.json
sudo mtdd-ctl check-config
```

Если проверка завершилась ошибкой, исправьте файл до применения настроек. При успешной проверке выберите **одну** команду:

- `sudo systemctl reload mtdd` — для параметров пула `me_clients_per_writer`, `me_connections_per_dc`, `me_connections_per_dc_total` и правил `shaping`. Соединения сохраняются.
- `sudo systemctl restart mtdd` — для остальных параметров, включая адреса и порты. Текущие соединения прервутся.

Проверьте результат: `sudo mtdd-ctl status`. Если после изменения прокси не запускается, восстановите копию через `sudo cp -a /etc/mtdd/config.json.bak /etc/mtdd/config.json`, проверьте её и перезапустите службу.

## Обновить mtdd

Запишите текущую версию и сохраните резервную копию конфигурации, токенов и данных пользователей в закрытом хранилище. Для обновления до последнего стабильного релиза:

```bash
mtdd --version
sudo mtdd-ctl update --branch main
mtdd --version
sudo mtdd-ctl status
```

Для тестового канала используйте `sudo mtdd-ctl update --branch dev`. Перед возвратом на `main` убедитесь, что в конфигурации нет параметров, доступных только в `dev`.

[Все параметры конфигурации](https://github.com/ugDeDe/mtdd/blob/main/docs/CONFIG.md) · [Релизы](https://github.com/ugDeDe/mtdd/releases)
