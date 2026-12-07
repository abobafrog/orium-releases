# ORIUM Host

![ORIUM — Beyond distance](https://raw.githubusercontent.com/abobafrog/orium/main/docs/assets/hero.svg)

[Исходники](https://github.com/abobafrog/orium) · [English overview](https://github.com/abobafrog/orium/blob/main/README.en.md) · [Архитектура](https://github.com/abobafrog/orium/blob/main/ARCHITECTURE.md)

Beyond distance. Репозиторий публичных установщиков ORIUM. Исходники открыты под Apache-2.0: [abobafrog/orium](https://github.com/abobafrog/orium). Профили, SSH-ключи и routing credentials
в установщики не входят.

**Developer alpha:** [релиз 0.1.0-alpha.20261207.3](https://github.com/abobafrog/orium-releases/releases/tag/v0.1.0-alpha.20261207.3).
Это ранняя проверенная локально сборка, а не завершённый продукт.

## macOS — полный пакет около 11,9 МБ

[Скачать offline ZIP](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/ORIUM-Offline-macOS-0.1.0-alpha.20261207.3.zip). После распаковки из папки пакета:

```sh
bash ./install-macos.sh
```

Скачивание с GitHub, проверка фиксированного SHA256 и установка из терминала:

```sh
test ! -e 'ORIUM-install-0.1.0-alpha.20261207.3' && \
curl --fail --location --proto '=https' --proto-redir '=https' --tlsv1.2 --max-time 120 --max-filesize 67108864 \
  --output 'ORIUM-Offline-macOS-0.1.0-alpha.20261207.3.zip' \
  'https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/ORIUM-Offline-macOS-0.1.0-alpha.20261207.3.zip' && \
printf '%s  %s\n' '18377fadef3700447b1899ef571807e38c40c206f43722dc7e97dd58cf7eae85' 'ORIUM-Offline-macOS-0.1.0-alpha.20261207.3.zip' | shasum -a 256 -c - && \
unzip -q 'ORIUM-Offline-macOS-0.1.0-alpha.20261207.3.zip' -d 'ORIUM-install-0.1.0-alpha.20261207.3' && \
bash 'ORIUM-install-0.1.0-alpha.20261207.3/install-macos.sh'
```

Установка выполняется полностью локально в
`~/Applications/ORIUM/0.1.0-alpha.20261207.3/ORIUM Host.app`. Установщик проверяет соседний
DMG и подпись скопированного приложения. Само приложение не запускается.

## Windows x86_64

[Скачать ZIP](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/ORIUM-Host-Windows-x86_64-0.1.0-alpha.20261207.3.zip), проверить SHA256,
распаковать и выполнить в PowerShell:

```powershell
.\orium-host.exe install
```

Каталог: `%LOCALAPPDATA%\ORIUM\versions\0.1.0-alpha.20261207.3`.
Новая сборка cross-built; её установка на физической Windows ещё не принята.
ExecutionPolicy не меняется. SSH и службы автоматически не настраиваются.

## Linux x86_64

[Скачать tar.gz](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/ORIUM-Host-Linux-x86_64-0.1.0-alpha.20261207.3.tar.gz), проверить SHA256,
распаковать и выполнить:

```sh
bash ./install.sh
```

Каталог: `~/.local/share/ORIUM/versions/0.1.0-alpha.20261207.3` либо под XDG_DATA_HOME.
Native binary собран из публичного source snapshot в GitHub Actions на Ubuntu 22.04; read-only information smoke
пройден. Требуется совместимая glibc. Приёмка на пользовательской Ubuntu отдельно.

## Сохранность и проверки

Установка per-user, без sudo, сети и SSH к VPS. Существующие версии сохраняются;
повтор того же проверенного пакета допустим, другая сборка не перезаписывает её.
Профили, Keychain/DPAPI, SSH, firewall, службы, PATH, login items, сон и VPN сохраняются.
Happ должен оставаться включённым. Удалённый доступ настраивается отдельно.

Все функции и компоненты alpha сохранены. Более компактная упаковка объединяет
только побайтно одинаковые license texts; все 509 привязок к 284 пакетам проверены.
[Контрольные суммы](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/DOWNLOAD-SHA256SUMS.txt),
[release manifest](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/release.json),
[Cargo.lock](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/Cargo.lock),
[RustSec report](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/rustsec.json),
[полные release notes](https://github.com/abobafrog/orium-releases/releases/download/v0.1.0-alpha.20261207.3/RELEASE-NOTES.txt).
Manifest фиксирует состояние на момент упаковки, до загрузки в GitHub.

Rust fmt/clippy/full workspace/RustSec прошли. 0 known vulnerabilities;
chrono unmaintained warning не скрыт. 20-минутный collector baseline и 4-минутный
regression после исправления истории прошли. Это не многосуточная/energy приёмка.

macOS имеет ad-hoc signature без подтверждённой notarization; Gatekeeper
может потребовать решение владельца. Windows EXE без Authenticode. Не отключайте
системную защиту ради alpha. Для полноценной обычной дистрибуции нужны release signing
и дальнейшая приёмка. APNs требует платной Apple Developer Program и отдельной
физической проверки доставки. Фоновый постоянный SSH на iPhone не обещается.

Общий all-platforms offline ZIP доступен дополнительно в релизе. Автоматические
GitHub source archives этого репозитория содержат инструкции. Исходники приложения
находятся в [orium](https://github.com/abobafrog/orium). Установщики не обращаются к пользовательскому relay/VPS.
