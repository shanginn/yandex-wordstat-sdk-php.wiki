---
title: /userInfo — Информация о пользователе · Yandex Wordstat PHP SDK
description: Эндпоинт /userInfo возвращает информацию о текущем пользователе, включая лимиты и остаток квоты.
---

Эндпоинт `/userInfo` возвращает информацию о текущем аутентифицированном пользователе: логин, дневной лимит запросов и остаток квоты.

## Использование

Метод не принимает параметров:

```php
<?php

use Shanginn\YandexWordstat\WordstatClient;
use Shanginn\YandexWordstat\YandexWordstat;

$client = new WordstatClient(oauthToken: $_ENV['YANDEX_OAUTH_TOKEN']);
$wordstat = new YandexWordstat($client);

$info = $wordstat->userInfo();

echo "Логин: {$info->userInfo->login}\n";
echo "Лимит в секунду: {$info->userInfo->limitPerSecond}\n";
echo "Дневной лимит: {$info->userInfo->dailyLimit}\n";
echo "Осталось сегодня: {$info->userInfo->dailyLimitRemaining}\n";
```

## Проверка перед запросами

Рекомендуется проверять остаток квоты перед выполнением массовых запросов:

```php
$info = $wordstat->userInfo();

if ($info->userInfo->dailyLimitRemaining < 10) {
    echo "Внимание: осталось мало запросов ({$info->userInfo->dailyLimitRemaining})\n";
    exit;
}

// Продолжать работу
```

## Структура ответа

`UserInfoResult`:
- `userInfo` (UserInfo) — объект с информацией о пользователе

`UserInfo`:
- `login` (string) — логин пользователя в Яндексе
- `limitPerSecond` (int) — максимальное количество запросов в секунду
- `dailyLimit` (int) — дневной лимит запросов
- `dailyLimitRemaining` (int) — остаток дневной квоты
