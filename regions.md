---
title: /regions — Региональная статистика · Yandex Wordstat PHP SDK
description: Эндпоинт /regions возвращает статистику показов и индекс интереса к фразе в разбивке по регионам.
---

Эндпоинт `/regions` возвращает распределение поисковых запросов по регионам: количество показов, долю от общего числа и индекс интереса (affinity index) для каждого региона.

## Обязательные параметры

- `phrase` (string) — поисковая фраза

## Основное использование

### Статистика по городам

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;
use Shanginn\YandexWordstat\Requests\RegionsRequest;
use Shanginn\YandexWordstat\Enums\RegionType;

$client = new WordstatClient(oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']);
$wordstat = new YandexWordstat($client);

$result = $wordstat->regions(new RegionsRequest(
    phrase: 'яндекс',
    regionType: RegionType::CITIES
));

foreach ($result->regions as $region) {
    echo "Регион ID: {$region->regionId}\n";
    echo "  Показы: {$region->count}\n";
    echo "  Доля: {$region->share}%\n";
    echo "  Индекс интереса: {$region->affinityIndex}\n\n";
}
```

### Статистика по регионам (субъектам)

```php
$result = $wordstat->regions(new RegionsRequest(
    phrase: 'яндекс',
    regionType: RegionType::REGIONS
));
```

### Без фильтрации по типу

```php
// Возвращает все уровни географии
$result = $wordstat->regions(new RegionsRequest(phrase: 'яндекс'));
```

## Расширенное использование

### Фильтрация по устройствам

```php
use Shanginn\YandexWordstat\Enums\DeviceType;

// Региональный интерес только с мобильных устройств
$result = $wordstat->regions(new RegionsRequest(
    phrase: 'яндекс',
    regionType: RegionType::CITIES,
    devices: [DeviceType::PHONE]
));
```

### Топ регионов по индексу интереса

```php
$result = $wordstat->regions(new RegionsRequest(
    phrase: 'яндекс',
    regionType: RegionType::CITIES
));

// Сортировка по индексу интереса
$regions = $result->regions;
usort($regions, fn($a, $b) => $b->affinityIndex <=> $a->affinityIndex);

echo "Топ-5 регионов по интересу:\n";
foreach (array_slice($regions, 0, 5) as $region) {
    echo "  Регион ID {$region->regionId}: индекс {$region->affinityIndex}\n";
}
```

### Получение названий регионов

Для маппинга ID регионов к названиям используйте [/getRegionsTree](get-regions-tree):

```php
// Получить дерево регионов для маппинга ID → название
$tree = $wordstat->getRegionsTree();

// Построить плоский словарь id => name
$regionNames = [];
$flatten = function(array $nodes) use (&$flatten, &$regionNames) {
    foreach ($nodes as $node) {
        $regionNames[$node['id']] = $node['name'];
        if (!empty($node['children'])) {
            $flatten($node['children']);
        }
    }
};
$flatten($tree);

// Теперь можно выводить названия
$result = $wordstat->regions(new RegionsRequest(phrase: 'яндекс', regionType: RegionType::CITIES));
foreach ($result->regions as $region) {
    $name = $regionNames[$region->regionId] ?? "Регион #{$region->regionId}";
    echo "{$name}: {$region->count} показов\n";
}
```

## Доступные параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `phrase` | string | Поисковая фраза |
| `regionType` | RegionType\|null | Тип регионов (CITIES, REGIONS, ANY, EVERYWHERE) |
| `devices` | DeviceType[]\|null | Типы устройств для фильтрации |

## Структура ответа

`RegionsResult`:
- `regions` (RegionItem[]) — массив регионов со статистикой

`RegionItem`:
- `regionId` (int) — ID региона в Яндексе
- `count` (int) — количество показов
- `share` (float) — доля от общего числа запросов (в процентах)
- `affinityIndex` (float) — индекс интереса (>1 = выше среднего, <1 = ниже среднего)
