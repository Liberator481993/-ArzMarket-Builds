# ArzMarket NeoMloader — сборки

Готовые установочные ZIP для **Arizona Mobile + NeoMloader**.

## Последняя сборка

**ArzMarket 0.1.26** (NeoMloader client; updater 1.3.3)

[Скачать ArzMarket-0.1.26-NeoMloader.zip](https://raw.githubusercontent.com/Liberator481993/-ArzMarket-Builds/main/releases/ArzMarket-0.1.26-NeoMloader.zip)

Размер: 5 324 байта  
SHA-256: `dd2d36620f79871b1970ef386053bd47d63184419846126d99a8846a1c1cd485`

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
- Mock runtime smoke test прошёл: `CLIENT_SMOKE_OK`.
- SHA-256 и размеры файлов совпадают с манифестом.
- Проверка сборки: [GitHub Actions 50837157532](https://github.com/Liberator481993/-ArzMarket-Builds/actions/runs/50837157532).
- **На реальном устройстве версия 0.1.26 ещё не проверена.** В версии добавлена обработка Arizona CEF `onArizonaLoadJs` / `onArizonaLoadHtml` для поиска одноразового игрового API-токена; требуется один тест в Arizona Mobile.

## Совместимость

Только **Arizona Mobile + NeoMloader**. Не предназначено для desktop MoonLoader или MonetLoader.

Старые архивы 0.1.7, 0.1.10 и 0.1.11 сохранены отдельно и не удалялись.


## Claude technical handoff

A complete source-and-diagnostics bundle for an independent audit of Arizona Mobile CEF token capture on NeoMloader is being assembled by GitHub Actions. The ZIP will be published here as `Claude-ArzMarket-Handoff.zip`.
