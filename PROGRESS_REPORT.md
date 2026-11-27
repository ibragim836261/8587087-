# LANControlKZ — состояние сборки

## Исправлено 27 ноября 2026 года

- Добавлены в Xcode target все восемь исходников из `NetControlKZ/Core/`, включая `MACAddress.swift`, и драйвер `MikroTikAPI.swift`.
- `AppModel` согласован с общим интерфейсом `RouterDriver`: исправлены конструктор Keenetic API и вызовы подключения, блокировки и расписаний; добавлено подключение к MikroTik REST API.
- В workflow исправлен путь к приложению после сборки на iOS device SDK: `Release-iphoneos/NetControlKZ.app`.
- В `Info.plist` указан исполняемый файл приложения.

## Ограничения проверки

Архив проверен статически в Windows-среде. Здесь нет Xcode, `xcodebuild` и iOS SDK, поэтому настоящая компиляция и создание IPA не выполнялись. Их выполнит GitHub Actions на macOS при запуске workflow `Build iOS IPA` после загрузки исправленного проекта в репозиторий.

Workflow собирает **неподписанный** IPA. Для установки на iPhone его нужно подписать через SideStore/AltStore либо собственной Apple signing identity. Проверка на реальном роутере и iPhone в этот архив не входит.
