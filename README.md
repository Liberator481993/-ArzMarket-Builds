# ArzMarket NeoMloader — сборки

Готовые установочные ZIP для **Arizona Mobile + NeoMloader**.

## Последняя сборка

**ArzMarket 0.1.11**

[Скачать ArzMarket-0.1.11-NeoMloader.zip](https://raw.githubusercontent.com/Liberator481993/-ArzMarket-Builds/main/releases/ArzMarket-0.1.11-NeoMloader.zip)

Размер: 4 865 байт  
SHA-256: `67606d6b0b41951aec7c6dea2270eddc0dc2841018dd332843bfcb4634510551`

## Установка

1. Закрой Arizona Mobile.
2. Распакуй ZIP в папку `/sdcard/Android/media/com.arizona21.game.web/neomloader`.
3. Разреши замену старого `ArzMarket_Updater.lua`.
4. Запусти Arizona Mobile и подключись к серверу.
5. Updater скачает актуальный клиент из основного репозитория и проверит его контрольную сумму.

ZIP содержит updater и инструкцию; сам клиент загружается updater'ом автоматически. Для будущих обновлений повторно скачивать ZIP не потребуется.

## Проверки

- ZIP целостен; updater и инструкция извлекаются без ошибок.
- LuaJIT проверил синтаксис updater и клиента.
- Mock runtime smoke test прошёл.
- SHA-256 и размеры файлов совпадают с манифестом.
- Проверка сборки: [GitHub Actions 50788332161](https://github.com/Liberator481993/-ArzMarket-Builds/actions/runs/50788332161).
- **На реальном устройстве версия 0.1.11 ещё не проверена.** Получение настоящего CEF-пакета и API-данных требует теста в Arizona Mobile.

## Совместимость

Только **Arizona Mobile + NeoMloader**. Не предназначено для desktop MoonLoader или MonetLoader.

Старые архивы 0.1.7, 0.1.10 сохранены отдельно и не удалялись.
