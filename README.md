# ArzMarket NeoMloader — сборки

Готовые установочные ZIP для **Arizona Mobile + NeoMloader**.

## Последняя сборка

**ArzMarket 0.1.26** (NeoMloader client; updater 1.3.3)

[Скачать ArzMarket-0.1.26-NeoMloader.zip](https://raw.githubusercontent.com/Liberator481993/-ArzMarket-Builds/main/releases/ArzMarket-0.1.26-NeoMloader.zip) (появится после проверки GitHub Actions)

Размер и SHA-256 будут опубликованы после автоматической сборки.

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
- **На реальном устройстве версия 0.1.26 ещё не проверена.** В версии добавлена обработка Arizona CEF `onArizonaLoadJs` / `onArizonaLoadHtml` для поиска одноразового игрового API-токена; требуется один тест в Arizona Mobile.

## Совместимость

Только **Arizona Mobile + NeoMloader**. Не предназначено для desktop MoonLoader или MonetLoader.

Старые архивы 0.1.7, 0.1.10 сохранены отдельно и не удалялись.
