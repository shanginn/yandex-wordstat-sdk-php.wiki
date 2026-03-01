---
title: /dynamics — Динамика запросов · Yandex Wordstat PHP SDK
description: Эндпоинт /dynamics возвращает историческую динамику показов для заданной фразы за выбранный период.
---

Эндпоинт `/dynamics` возвращает исторические данные о частотности поисковой фразы за выбранный период с разбивкой по дням, неделям или месяцам.

## Обязательные параметры

- `phrase` (string) — поисковая фраза
- `period` (DynamicsPeriod) — период агрегации: `DAILY`, `WEEKLY`, `MONTHLY`
- `fromDate` (string) — начало периода в формате `YYYY-MM-DD`

## Основное использование

### Месячная динамика

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;
use Shanginn\YandexWordstat\Requests\DynamicsRequest;
use Shanginn\YandexWordstat\Enums\DynamicsPeriod;

$client = new WordstatClient(oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']);
$wordstat = new YandexWordstat($client);

$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::MONTHLY,
    fromDate: '2025-01-01',
    toDate: '2025-03-31'
));

foreach ($dynamics->dynamics as $item) {
    echo "Дата: {$item->date} | Показы: {$item->count} | Доля: {$item->share}%\n";
}
```

### Недельная динамика

```php
$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::WEEKLY,
    fromDate: '2025-01-01',
    toDate: '2025-01-31'
));
```

### Дневная динамика

```php
$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::DAILY,
    fromDate: '2025-01-01',
    toDate: '2025-01-07'
));
```

## Расширенное использование

### Без указания конечной даты

Если `toDate` не указана, API вернёт данные с `fromDate` до текущего момента:

```php
$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::MONTHLY,
    fromDate: '2025-01-01'
));
```

### Фильтрация по устройствам

```php
use Shanginn\YandexWordstat\Enums\DeviceType;

// Только мобильные устройства
$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::MONTHLY,
    fromDate: '2025-01-01',
    toDate: '2025-03-31',
    devices: [DeviceType::MOBILE]
));
```

### Фильтрация по регионам

```php
$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::WEEKLY,
    fromDate: '2025-01-01',
    toDate: '2025-03-31',
    regions: [213] // Только Москва
));
```

### Динамика последнего месяца

```php
$firstDay = (new DateTime('first day of last month'))->format('Y-m-d');
$lastDay = (new DateTime('last day of last month'))->format('Y-m-d');

$dynamics = $wordstat->dynamics(new DynamicsRequest(
    phrase: 'яндекс',
    period: DynamicsPeriod::DAILY,
    fromDate: $firstDay,
    toDate: $lastDay
));

echo "Данных за прошлый месяц: " . count($dynamics->dynamics) . "\n";
```

## Доступные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `phrase` | string | Поисковая фраза |
| `period` | DynamicsPeriod | Период агрегации (DAILY, WEEKLY, MONTHLY) |
| `fromDate` | string | Начало периода (YYYY-MM-DD) |
| `toDate` | string\|null | Конец периода (YYYY-MM-DD) |
| `regions` | int[]\|null | ID регионов для фильтрации |
| `devices` | DeviceType[]\|null | Типы устройств для фильтрации |

## Структура ответа

`DynamicsResult`:
- `dynamics` (DynamicsItem[]) — массив точек данных

`DynamicsItem`:
- `date` (string) — дата в формате `YYYY-MM-DD`
- `count` (int) — количество показов
- `share` (float) — доля от общего числа запросов (в процентах)
