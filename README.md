# Дашборд — iOS-приложение (Capacitor)

Нативная оболочка для `dash.cherfam.ru` на Capacitor: приложение открывает дашборд
в WKWebView без браузерной обвязки, с нативным splash, статус-баром, haptics и
офлайн-экраном. Сборка — GitHub Actions на macOS, подпись — sideloop на домашнем
сервере (бесплатный Apple ID, авто-переподпись раз в 7 дней).

Разработчик: ChDV. © ChDV

## Структура

- `www/` — офлайн-заглушка (используется, если `server.url` недоступен);
- `capacitor.config.json` — appId, appName, `server.url = https://dash.cherfam.ru`;
- `ios/` — нативный проект Capacitor (Swift Package Manager);
- `.github/workflows/ios.yml` — сборка неподписанного `.ipa` на `macos-latest`.

## Локально

```bash
npm ci
npx cap sync ios
```

Сборка возможна только на macOS; на Linux проект синхронизируется, но `xcodebuild` недоступен.

## CI

Каждый push в `main` собирает `dash-ios-unsigned.ipa` и кладёт в артефакты Actions.
Подпись и установка — через sideloop: загрузить `.ipa`, Apple ID, 2FA, устройство по USB.

## Ограничения

- бесплатный Apple ID: подпись 7 дней, 3 приложения, 10 App ID в неделю;
- push-уведомления и App Store требуют платного Apple Developer ($99/год);
- `server.url` — осознанный первый этап: все модули дашборда работают сразу; позже
  главный экран можно вынести в бандл и перейти на API.
