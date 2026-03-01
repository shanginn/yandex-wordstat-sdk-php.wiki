---
title: /getRegionsTree — Дерево регионов · Yandex Wordstat PHP SDK
description: Эндпоинт /getRegionsTree возвращает иерархическое дерево регионов Яндекса с их ID для использования в фильтрах.
---

Эндпоинт `/getRegionsTree` возвращает полное иерархическое дерево регионов Яндекса. Используется для получения ID регионов, которые затем можно передавать в параметрах `regions` запросов `/topRequests` и `/dynamics`.

## Использование

Метод не принимает параметров:

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;

$client = new WordstatClient(oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']);
$wordstat = new YandexWordstat($client);

$tree = $wordstat->getRegionsTree();

// Структура: массив стран → регионов → городов
foreach ($tree as $country) {
    echo "Страна: {$country['name']} (ID: {$country['id']})\n";

    foreach ($country['children'] as $region) {
        echo "  Регион: {$region['name']} (ID: {$region['id']})\n";

        foreach ($region['children'] as $city) {
            echo "    Город: {$city['name']} (ID: {$city['id']})\n";
        }
    }
}
```

## Поиск ID региона по названию

```php
$tree = $wordstat->getRegionsTree();

// Рекурсивный поиск по имени
function findRegionId(array $nodes, string $name): ?int {
    foreach ($nodes as $node) {
        if (mb_strtolower($node['name']) === mb_strtolower($name)) {
            return $node['id'];
        }
        if (!empty($node['children'])) {
            $found = findRegionId($node['children'], $name);
            if ($found !== null) {
                return $found;
            }
        }
    }
    return null;
}

$moscowId = findRegionId($tree, 'Москва');
echo "ID Москвы: $moscowId\n"; // 213
```

## Построение плоского словаря

```php
$tree = $wordstat->getRegionsTree();

// Создать словарь id => name для быстрого поиска
$regionMap = [];

function flattenTree(array $nodes, array &$map): void {
    foreach ($nodes as $node) {
        $map[$node['id']] = $node['name'];
        if (!empty($node['children'])) {
            flattenTree($node['children'], $map);
        }
    }
}

flattenTree($tree, $regionMap);

// Теперь можно использовать в запросах
echo "Регион 213: {$regionMap[213]}\n"; // Москва
echo "Регион 2: {$regionMap[2]}\n";     // Санкт-Петербург
```

## Использование ID регионов в запросах

```php
use Shanginn\YandexWordstat\Requests\TopRequestsRequest;

// ID можно узнать из дерева регионов:
// 213 - Москва
// 2   - Санкт-Петербург
// 54  - Екатеринбург
// 43  - Казань
// 66  - Новосибирск

$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс',
    regions: [213, 2, 54] // Москва, СПб, Екатеринбург
));
```

## Структура ответа

Метод возвращает `array` — иерархическое дерево, где каждый узел имеет вид:

```json
{
  "id": 225,
  "name": "Россия",
  "children": [
    {
      "id": 1,
      "name": "Москва и Московская область",
      "children": [
        {
          "id": 213,
          "name": "Москва",
          "children": []
        }
      ]
    }
  ]
}
```

Поля узла:
- `id` (int) — ID региона в Яндексе
- `name` (string) — название региона
- `children` (array) — вложенные регионы
