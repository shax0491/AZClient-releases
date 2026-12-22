# AZ Client

Клиент AmneziaWG 3.1 / WireGuard / OpenVPN для Android, Android TV и Windows. Профили из .conf и .ovpn, автовыбор самого быстрого, автопереключение при сбое, раздельное туннелирование по приложениям и по доменным спискам. Внутри нет ни серверов, ни доменов, ни ключей: всё добавляете вы.

Скачать: раздел [Releases](../../releases). Релизы `vX.Y.Z` — Android (APK под arm64-v8a, armeabi-v7a, x86_64), `win-vX.Y.Z` — установщик для Windows. Обновление идёт из самого приложения (Настройки → О приложении).

## Что умеет

- Профили: файлы `.conf` и `.ovpn`, из буфера, по ссылке; на Android TV ещё и с телефона или ПК по локальной сети (адрес и PIN на экране ТВ).
- Автовыбор профиля по отклику, булавка «всегда первым», автопереключение, тихий замер без значка VPN и «точная проверка».
- Приложения: все / все кроме выбранных / только выбранные.
- Домены: готовые списки (заблокированные в РФ, Telegram, Discord, Meta, X, Cloudflare, российские сети мимо VPN) и свои, режим «всё, кроме мимо VPN».
- Автотуннель по Wi-Fi: в доверенной сети VPN выключается сам.
- Kill switch (Windows и Android).

## Скриншоты (Android, планшет/Fold и Android TV)

![Профили](screenshots/fold_profiles.png)
![Приложения](screenshots/fold_apps.png)
![Домены](screenshots/fold_domains.png)
![Настройки](screenshots/fold_settings.png)

### Android TV

![Подключено](screenshots/tv_connected.png)
![Добавление профиля с телефона или ПК](screenshots/tv_add_from_phone.png)
![Приложения на ТВ](screenshots/tv_apps.png)

Скриншотов Windows-версии пока нет.
