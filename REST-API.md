---
title: REST API · Yandex Wordstat PHP SDK
description: >-
  Обзор REST API Яндекс Wordstat: установка, аутентификация и быстрый старт.
---

REST API Яндекс Wordstat предоставляет интерфейс для получения статистики поисковых запросов. Доступные эндпоинты:

- [/topRequests — Популярные запросы](top-requests)
- [/dynamics — Динамика запросов](dynamics)
- [/regions — Региональная статистика](regions)
- [/userInfo — Информация о пользователе](user-info)
- [/getRegionsTree — Дерево регионов](get-regions-tree)

## Перед началом работы

Для использования API необходим OAuth-токен Яндекса с правами на доступ к Wordstat API.

## Установка

```bash
composer require shanginn/yandex-wordstat
```

## Быстрый старт

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;
use Shanginn\YandexWordstat\Requests\TopRequestsRequest;

// Инициализация клиента
$client = new WordstatClient(
    oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']
);

$wordstat = new YandexWordstat($client);

// Получить статистику по фразе
$result = $wordstat->topRequests(new TopRequestsRequest(
    phrase: 'яндекс'
));

echo "Показов: {$result->totalCount}\n";
```

## Аутентификация

SDK требует OAuth-токен Яндекса:

```bash
export YANDEX_OAUTH_TOKEN=your_oauth_token_here
```

## Мониторинг квот

Получить текущий остаток квоты можно через эндпоинт `/userInfo`:

```php
$info = $wordstat->userInfo();
echo "Осталось запросов сегодня: {$info->userInfo->dailyLimitRemaining}\n";
```

## Обработка ошибок

```php
use Shanginn\YandexWordstat\Exceptions\WordstatRateLimitException;
use Shanginn\YandexWordstat\Exceptions\WordstatApiErrorException;

try {
    $result = $wordstat->topRequests(new TopRequestsRequest(phrase: 'яндекс'));
} catch (WordstatRateLimitException $e) {
    // HTTP 429 — превышен лимит запросов
    echo "Лимит запросов исчерпан. Повторите позже.\n";
} catch (WordstatApiErrorException $e) {
    echo "Ошибка API [{$e->getStatusCode()}]: {$e->getMessage()}\n";
}
```
