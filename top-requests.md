---
title: /topRequests — Популярные запросы · Yandex Wordstat PHP SDK
description: Эндпоинт /topRequests возвращает список популярных поисковых запросов и ассоциаций для заданной фразы.
---

Эндпоинт `/topRequests` возвращает список популярных поисковых запросов (включающих заданную фразу) и ассоциированных запросов, а также общее число показов фразы.

## Обязательные параметры

- `phrase` (string или string[]) — исходная фраза или массив фраз

## Основное использование

### Запрос по одной фразе

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;
use Shanginn\YandexWordstat\Requests\TopRequestsRequest;

$client = new WordstatClient(oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']);
$wordstat = new YandexWordstat($client);

$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс'
));

echo "Всего показов: {$result->totalCount}\n";

echo "\nПопулярные запросы:\n";
foreach ($result->topRequests as $req) {
    echo "  {$req->phrase} — {$req->count}\n";
}

echo "\nАссоциации:\n";
foreach ($result->associations as $req) {
    echo "  {$req->phrase} — {$req->count}\n";
}
```

### Ограничение количества результатов

```php
$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    limit: 10
));
```

## Расширенное использование

### Фильтрация по регионам

Используйте ID регионов из Яндекса (например, 213 — Москва, 2 — Санкт-Петербург):

```php
use Shanginn\YandexWordstat\Requests\TopRequestsRequest;

$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    regions: [213, 2] // Москва и Санкт-Петербург
));
```

Для получения актуального списка ID регионов используйте [/getRegionsTree](get-regions-tree).

### Фильтрация по типу устройства

```php
use Shanginn\YandexWordstat\Requests\TopRequestsRequest;
use Shanginn\YandexWordstat\Enums\DeviceType;

// Только мобильные телефоны
$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    devices: [DeviceType::PHONE]
));

// Только десктопы
$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    devices: [DeviceType::DESKTOP]
));

// Несколько типов
$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    devices: [DeviceType::PHONE, DeviceType::TABLET]
));
```

### Пакетный запрос по нескольким фразам

При передаче массива фраз метод возвращает массив объектов `TopRequestsResult`:

```php
$results = $wordstat->topRequests(new TopRequestsRequest(
    phrase: ['яндекс', 'гугл', 'mail']
));

// $results — массив TopRequestsResult[]
foreach ($results as $result) {
    echo "Фраза: {$result->requestPhrase}\n";
    echo "Показов: {$result->totalCount}\n\n";
}
```

### Комплексный запрос

```php
use Shanginn\YandexWordstat\Enums\DeviceType;

$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    limit: 20,
    regions: [213],         // Только Москва
    devices: [DeviceType::PHONE], // Только телефоны
));

echo "Запрос: {$result->requestPhrase}\n";
echo "Всего показов: {$result->totalCount}\n";
```

## Доступные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `phrase` | string\|string[] | Исходная фраза или массив фраз |
| `limit` | int\|null | Максимальное количество результатов |
| `regions` | int[]\|null | ID регионов для фильтрации |
| `devices` | DeviceType[]\|null | Типы устройств для фильтрации |

## Структура ответа

`TopRequestsResult`:
- `requestPhrase` (string) — исходная фраза запроса
- `totalCount` (int|null) — общее число показов
- `topRequests` (PhraseCount[]|null) — список популярных запросов
- `associations` (PhraseCount[]|null) — список ассоциированных запросов
- `error` (string|null) — сообщение об ошибке (если есть)

`PhraseCount`:
- `phrase` (string) — поисковая фраза
- `count` (int) — количество показов
