# Relay

Relay публикует локальный сайт по HTTPS через [Relay Cloud](https://relayhost.ru). Для Live Hosting оставьте компьютер и приложение включёнными. Для статического сайта на Permanent Hosting компьютер можно выключить после загрузки.

## Скачать Relay 0.6.2

| Система | Установщик |
| --- | --- |
| macOS 13 и новее, Apple Silicon | [DMG](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-macOS-arm64.dmg) |
| Windows x64 | [Setup.exe](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Windows-x64-Setup.exe) |
| Linux AMD64 | [DEB](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Linux-amd64.deb) · [RPM](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Linux-amd64.rpm) · [AppImage](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Linux-amd64.AppImage) |
| Linux ARM64 | [DEB](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Linux-arm64.deb) · [RPM](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Linux-arm64.rpm) · [AppImage](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/Relay-0.6.2-Cloud-Linux-arm64.AppImage) |

[Страница выпуска](https://github.com/Germanfo1uli/relay-releases/releases/tag/v0.6.2) · [Контрольные суммы SHA-256](https://github.com/Germanfo1uli/relay-releases/releases/download/v0.6.2/SHA256SUMS.txt)

В этой версии установку и обновление выполняют вручную. Установщик Windows без подписи издателя. Сборка macOS имеет подпись ad-hoc и не прошла нотариализацию Apple. Сверьте SHA-256 перед установкой. Если система блокирует запуск, обратитесь в поддержку. Архивы Source code содержат документацию.

## Первый сайт

1. В актуальном приложении выберите «Регистрация», укажите имя, почту и пароль. Подтвердите адрес кодом из письма. Если у вас уже есть аккаунт, войдите в него. Доступность регистрации зависит от выпуска и состояния сервиса.
2. Запустите сайт локально. Откройте Live Hosting, выберите найденный сайт или укажите его порт.
3. Выберите свободное имя в зоне `relayhost.online` и подтвердите публикацию. Проверьте ссылку перед отправкой. Не публикуйте приватные данные и панели управления.
4. Чтобы остановить трансляцию, откройте список публикаций и остановите сайт.

Для **Permanent Hosting** выберите папку готовых статических файлов с `index.html` или поддерживаемый проект. Проверьте команду сборки и подтвердите загрузку. Можно обновлять файлы и возвращаться к сохранённым версиям по тому же адресу. Серверное приложение в этот режим не входит.

## Тарифы

| Тариф | В месяц | Live одновременно | Постоянные сайты | Диск | Трафик за месяц | Версии на сайт |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Free | 0 ₽ | 1 | — | — | 2 ГиБ | — |
| Plus | 149 ₽ | 3 | 2 | 500 МиБ | 20 ГиБ | 3 |
| Pro | 349 ₽ | 5 | 5 | 2048 МиБ | 60 ГиБ | 4 |

Optimized Preview доступен на всех тарифах. Plus и Pro подключает разработчик вручную. Для согласования обратитесь через [поддержку](https://github.com/Germanfo1uli/relay-releases/issues/new). В публичном обращении не указывайте email и платёжные данные. Запросите личный канал связи.

[Новости выпусков](CHANGELOG.md) · [Правила использования](USAGE.md) · [Безопасность](SECURITY.md)
