# Yandex Wordstat PHP SDK

Добро пожаловать в документацию Yandex Wordstat PHP SDK! Здесь вы найдёте подробные руководства по работе с PHP SDK для взаимодействия с REST API Яндекс Wordstat.

## Что такое Яндекс Wordstat?

Яндекс Wordstat — сервис для анализа поисковых запросов в Яндексе. REST API позволяет:

- **Получать популярные запросы** по ключевой фразе с показателями частотности
- **Анализировать динамику** поисковых запросов за выбранный период
- **Изучать региональное распределение** интереса к фразе
- **Получать информацию** о лимитах и квотах пользователя
- **Использовать дерево регионов** для фильтрации данных по нужным географиям

## Быстрые ссылки

### Начало работы
- [REST API Overview](REST-API) — установка, аутентификация, быстрый старт

### Эндпоинты API
- [/topRequests — Популярные запросы](top-requests) — получение топ запросов и ассоциаций по фразе
- [/dynamics — Динамика запросов](dynamics) — исторические данные о частотности
- [/regions — Региональная статистика](regions) — распределение интереса по регионам
- [/userInfo — Информация о пользователе](user-info) — квоты и лимиты
- [/getRegionsTree — Дерево регионов](get-regions-tree) — иерархия регионов Яндекса

## Установка

```bash
composer require shanginn/yandex-wordstat
```

## Быстрый пример

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;
use Shanginn\YandexWordstat\Requests\TopRequestsRequest;

$client = new WordstatClient(
    oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']
);

$wordstat = new YandexWordstat($client);

// Получить популярные запросы
$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс'
));

echo "Всего показов: {$result->totalCount}\n";
foreach ($result->topRequests as $req) {
    echo "{$req->phrase} — {$req->count}\n";
}
```

## Аутентификация

Для начала работы необходим OAuth-токен Яндекса с доступом к Wordstat API. Установите переменную окружения:

```bash
export YANDEX_OAUTH_TOKEN=your_oauth_token_here
```

## Возможности

- **PHP 8.2+** со строгой типизацией и readonly-свойствами
- **Async-ready** на базе `amphp/http-client` для высокой производительности
- **Строго типизированные запросы** через DTO с `crell/serde`
- **Гибкая фильтрация** по регионам, устройствам и периодам
- **Пакетные запросы** для нескольких фраз одновременно
- **Гранулярная обработка ошибок** с собственными классами исключений

## Требования

- PHP >= 8.2
- ext-json

## Лицензия

MIT
