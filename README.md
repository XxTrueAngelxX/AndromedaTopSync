# AndromedaTopSync

AndromedaTopSync показывает один и тот же снимок рейтинга на табличках, головах и текстовых дисплеях. Текущие исходники и [полное руководство плагина](https://github.com/MrJackcall/AndromedaWorldPlugins/blob/main/plugins/AndromedaTopSync/README.md) находятся в AndromedaWorldPlugins.

## Использование

Игрок видит имя и результат у стенда рейтинга. Администратор может проверить состояние обновления командой `/topsync status`.

## Команды и права

`/topsync status` показывает состояние последнего снимка, `/topsync refresh` запрашивает новый. Обе команды требуют права `andromeda.topsync.admin`, по умолчанию доступного операторам.

## Зависимости и интеграции

Плагин получает рейтинги от ajLeaderboards и обновляет текстовые дисплеи DecentHolograms. Поддерживаемые версии и условия подключения SkinsRestorer указаны в [руководстве](https://github.com/MrJackcall/AndromedaWorldPlugins/blob/main/plugins/AndromedaTopSync/README.md).

## Настройки и данные

Интервалы обновления и кэширования задаются в `plugins/AndromedaTopSync/config.yml`. Статистика хранится в ajLeaderboards. [Шаблон конфигурации](https://github.com/MrJackcall/AndromedaWorldPlugins/blob/main/plugins/AndromedaTopSync/src/main/resources/config.yml)

## Установка и обновление

Установите зависимости и поместите один JAR AndromedaTopSync в каталог `plugins/` сервера Paper. После штатного запуска проверьте `/topsync status`. [Сборки плагина](https://github.com/MrJackcall/AndromedaWorldPlugins/tree/main/plugins/AndromedaTopSync/releases)

## Сборка и проверка

Запускайте `.\build.ps1 -JavaHome $env:JAVA_HOME` из каталога `plugins/AndromedaTopSync` в рабочей копии AndromedaWorldPlugins с JDK 25. Скрипт выполняет тесты и копирует JAR в `releases/` этого плагина. [Скрипт сборки](https://github.com/MrJackcall/AndromedaWorldPlugins/blob/main/plugins/AndromedaTopSync/build.ps1)

## Точки входа в исходники

Начните с `TopSyncPlugin`, затем перейдите к классу, который отвечает за нужную часть обновления. [Карта классов в действующем README](https://github.com/MrJackcall/AndromedaWorldPlugins/blob/main/plugins/AndromedaTopSync/README.md#точки-входа-в-исходники)

В этом репозитории сохранилась [историческая ветка версии 1.0.0](https://github.com/XxTrueAngelxX/AndromedaTopSync/tree/agent/top-sync-1.0.0).
