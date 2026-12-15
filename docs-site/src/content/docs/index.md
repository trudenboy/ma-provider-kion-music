---
title: Провайдер KION Music
description: Документация провайдера KION Music для Music Assistant
---

<img src="https://raw.githubusercontent.com/trudenboy/ma-provider-kion-music/dev/provider/icon.svg" alt="KION Music" style="width: 72px; float: right; margin: 0 0 1rem 1.5rem;" />


> KION Music (КИОН/MTC) provider for Music Assistant — российский музыкальный стриминг


[![CI](https://github.com/trudenboy/ma-provider-kion-music/actions/workflows/test.yml/badge.svg)](https://github.com/trudenboy/ma-provider-kion-music/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/trudenboy/ma-provider-kion-music?display_name=tag)](https://github.com/trudenboy/ma-provider-kion-music/releases/latest)
[![License](https://img.shields.io/github/license/trudenboy/ma-provider-kion-music)](https://github.com/trudenboy/ma-provider-kion-music/blob/dev/LICENSE)
[![Music Assistant](https://img.shields.io/badge/Music%20Assistant-provider-9070B8?logo=python&logoColor=white)](https://www.music-assistant.io/)
[![Stars](https://img.shields.io/github/stars/trudenboy/ma-provider-kion-music?style=flat&logo=github)](https://github.com/trudenboy/ma-provider-kion-music/stargazers)


<div class="topic-pills"> <code>music-assistant</code> <code>home-assistant</code> <code>python</code> <code>music-provider</code> <code>kion</code> <code>music</code> <code>mtc</code> <code>mts</code> <code>streaming</code> <code>lossless-flac</code>
</div>



Music Assistant поддерживает [KION Music](https://kion.ru) — музыкальный стриминговый сервис.
Провайдер создан и поддерживается [TrudenBoy](https://github.com/TrudenBoy).



**Связанные провайдеры:** [Yandex Music](https://github.com/trudenboy/ma-provider-yandex-music)



## Установка


Провайдер распространяется через [Music Assistant Community Catalog](https://github.com/music-assistant/community-catalog) и доступен в Music Assistant 2.11+ (включая beta и nightly).

1. Войдите в Music Assistant под учётной записью администратора и откройте **Настройки → Marketplace**.
2. Включите community catalog: нажмите **Enable** на карточке внизу вкладки **Discover** или **Enable the community catalog** в меню ⋮ и подтвердите предупреждение.
3. Найдите **KION Music** с меткой **Community** на вкладке **Music sources** и нажмите **Add** (также доступно через **Настройки → Источники музыки → Добавить**).
4. Подтвердите установку и следуйте инструкциям по настройке.

> Если провайдер уже был настроен во встроенной версии Music Assistant, после обновления он автоматически установится из community catalog с сохранением настроек — даже если сам каталог выключен.




## Возможности


| Функция | Поддержка |
|:--------|:---------:|
| Исполнители, Альбомы, Треки, Плейлисты | ✅ |
| Поиск по каталогу | ✅ |
| Синхронизация библиотеки | ✅ |
| Рекомендации | ✅ |
| Тексты песен | ✅ |
| Просмотр каталога (Browse) | ✅ |
| Максимальное качество | Lossless FLAC (с подпиской) |
| Способ входа | Токен (X-Auth-Token) |



## Настройка


Инструкция по подключению — на странице [Настройка](configuration/).

## Известные проблемы


Полный список — на странице [Известные проблемы](known-issues/).
