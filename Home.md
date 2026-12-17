![mtdd — MTProto proxy for Telegram](https://raw.githubusercontent.com/ugDeDe/mtdd/main/docs/mtdd-banner.svg)

**mtdd** — MTProto-прокси для Telegram на Linux. Один сервер может обслуживать несколько пользователей. Каждому можно выдать отдельную ссылку, настроить лимиты и при необходимости отозвать доступ.

**Первый запуск?** Откройте [[Установку|Installation]]. Для начала достаточно публичного IP и одного открытого TCP-порта. Собственный домен понадобится, если вы выберете WEB-прокси.

## Что вы хотите сделать?

| Задача | Инструкция |
| --- | --- |
| Установить mtdd и подключить Telegram | [Установка и первый запуск](https://github.com/ugDeDe/mtdd/wiki/Installation) |
| Выбрать между FakeTLS, dd и WEB | [Режимы подключения](https://github.com/ugDeDe/mtdd/wiki/Modes) |
| Подключить свой домен и выпустить сертификат | [WEB-прокси](https://github.com/ugDeDe/mtdd/wiki/Web-Proxy) |
| Выдать ссылку, сменить секрет или отключить пользователя | [Управление пользователями](https://github.com/ugDeDe/mtdd/wiki/Users) |
| Изменить настройки или обновить бинарник | [Конфигурация и обновления](https://github.com/ugDeDe/mtdd/wiki/Configuration) |
| Подключить панель или Prometheus | [API и мониторинг](https://github.com/ugDeDe/mtdd/wiki/Monitoring) |
| Разобраться, почему Telegram не подключается | [Диагностика](https://github.com/ugDeDe/mtdd/wiki/Troubleshooting) |

## Где искать точные параметры

Инструкции рассчитаны на установку из канала `main`. Для него доступны [справочник конфигурации](https://github.com/ugDeDe/mtdd/blob/main/docs/CONFIG.md), [описание API](https://github.com/ugDeDe/mtdd/blob/main/docs/API.md) и [каталог метрик](https://github.com/ugDeDe/mtdd/blob/main/docs/METRICS.md). Если используете `dev`, сверяйтесь с [документацией этой ветки](https://github.com/ugDeDe/mtdd/tree/dev/docs).
