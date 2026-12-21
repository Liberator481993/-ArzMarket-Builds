# ArzMarket NeoMloader — сборки

Готовые установочные ZIP для **Arizona Mobile + NeoMloader**.

## Последняя сборка

**ArzMarket 0.1.10**

[Скачать ArzMarket-0.1.10-NeoMloader.zip](https://raw.githubusercontent.com/Liberator481993/-ArzMarket-Builds/main/releases/ArzMarket-0.1.10-NeoMloader.zip)

Размер: 4 904 байта  
SHA-256: `d02c632e6bd4ce11b467e6208e41631375ab6289a8815187985266254b584a79`

## Установка

1. Закрой Arizona Mobile.
2. Распакуй ZIP в папку `/sdcard/Android/media/com.arizona21.game.web/neomloader`.
3. Разреши замену старого `ArzMarket_Updater.lua`.
4. Запусти Arizona Mobile и подключись к серверу.
5. Updater скачает актуальный клиент из основного репозитория и проверит его контрольную сумму.

Клиент обновляется через updater; повторно скачивать ZIP для каждого будущего обновления не потребуется.

## Проверки

- ZIP целостен; внутри находятся updater и инструкция.
- LuaJIT проверил синтаксис updater и клиента.
- Mock runtime smoke test прошёл.
- SHA-256 и размеры файлов совпадают с манифестом.
- **На реальном устройстве версия 0.1.10 ещё не проверена.** Получение настоящего CEF-пакета и API-данных требует теста в Arizona Mobile.

## Совместимость

Только **Arizona Mobile + NeoMloader**. Не предназначено для desktop MoonLoader или MonetLoader.

Старый архив `ArzMarket-0.1.7-v2.zip` сохранён и не перезаписывался.
