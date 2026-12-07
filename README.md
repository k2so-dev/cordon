# Cordon

Клиент VPN для macOS и Windows с **KillSwitch**: защищённые сервисы (по IP, домену или ключевому слову в домене) никогда не открываются с настоящего IP, даже когда VPN выключен.

Протоколы: **AmneziaWG** (включая 2.0 и 3.1) и **VLESS** (XHTTP, REALITY, TLS, tcp).

## Скачать

Последняя версия — на странице [Releases](https://github.com/k2so-dev/cordon/releases/latest):

- `Cordon-<версия>-macos.zip` — macOS 14 и новее, Apple Silicon и Intel. Распакуйте и перенесите Cordon.app в «Программы»: службу приложение ставит только оттуда.
- `Cordon-<версия>-x64.exe`, `Cordon-<версия>-arm64.exe` — установщик для Windows 10 1809 и новее.

О новых версиях приложение сообщает само.

## Исходный код

Служба Cordon (`cordond`) встраивает ядро [mihomo](https://github.com/MetaCubeX/mihomo) и распространяется по GPL-3.0.
Её исходники для каждой версии лежат в релизе: `cordond-src-<версия>.tar.gz`, вместе со всеми зависимостями и инструкцией по сборке (`BUILD.md`).
