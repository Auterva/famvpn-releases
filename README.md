<img src=".github/icon.png" width="96" height="96" alt="FamVPN">

# FamVPN для Android · FamVPN for Android

Сборки клиента FamVPN для Android. FamVPN основан на
[ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) с ядром
[mihomo](https://github.com/MetaCubeX/mihomo) и, как и они, распространяется по лицензии GPL-3.0.
Android builds of the FamVPN client, based on ClashMetaForAndroid and mihomo, GPL-3.0.

**Скачать последнюю версию / Download the latest version:**
[famvpn-latest.apk](https://github.com/Auterva/famvpn-releases/releases/latest/download/famvpn-latest.apk)
· все выпуски / all releases: [Releases](https://github.com/Auterva/famvpn-releases/releases)

Ссылка `famvpn-latest.apk` постоянная: она всегда ведёт на APK последнего выпуска. Файл с номером версии
(`famvpn-X.Y.Z.apk`) лежит в том же выпуске, это тот же APK.
The `famvpn-latest.apk` link is permanent and always points to the newest release; `famvpn-X.Y.Z.apk` is the same file.

Только для Android на 64-битных процессорах ARM (arm64-v8a), Android 5.0 и новее.
Android 5.0+, arm64-v8a only.

## Как установить · How to install

1. Откройте ссылку на телефоне и скачайте APK.
2. Откройте скачанный файл. Если Android спросит, разрешите установку из этого источника (браузера или «Файлов»).
3. После установки откройте ссылку на профиль, которую вам прислали: FamVPN спросит «Добавить профиль?».

Если FamVPN уже стоит, но подписан другим ключом (старые тестовые сборки), Android откажется ставить поверх:
сначала удалите старое приложение, потом поставьте новое и снова откройте ссылку на профиль.
If an older test build signed with another key is installed, uninstall it first.

## Сертификат подписи · Signing certificate

```
SHA-256: 0D:7B:A9:23:F0:AB:CC:AE:33:57:51:08:7B:0E:9B:1A:AD:08:D0:90:3E:6F:99:A7:42:62:28:1A:EA:1B:5A:B2
```

Каждый APK подписан этим сертификатом. При обновлении Android сам сверяет подпись с установленной версией.
Every APK is signed with this certificate; Android checks it on every update.

## Как проверить файл · Verify a download

В каждом выпуске — `SHA256SUMS.txt` и подпись Sigstore (`*.sigstore.json`) для каждого файла.
Each release contains `SHA256SUMS.txt` and a Sigstore bundle for every file.

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
apksigner verify --print-certs famvpn-X.Y.Z.apk      # SHA-256 must match the certificate above
cosign verify-blob --bundle famvpn-X.Y.Z.apk.sigstore.json \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '(?i)^https://github\.com/auterva/\.github/\.github/workflows/android-release\.yml@' \
  famvpn-X.Y.Z.apk
```

На телефоне сертификат можно проверить приложением [AppVerifier](https://github.com/soupslurpr/AppVerifier).

## Исходный код · Source code

К каждому выпуску приложен архив исходного кода этой версии (`famvpn-android-X.Y.Z-source.tar.gz`,
вместе с ядром mihomo) — по условиям GPL-3.0.
Every release carries the complete corresponding source (`famvpn-android-X.Y.Z-source.tar.gz`) under GPL-3.0.

## Автообновление · Automatic updates

[Obtainium](https://github.com/ImranR98/Obtainium): источник `https://github.com/Auterva/famvpn-releases`,
фильтр APK `famvpn-\d` (в выпуске два одинаковых APK — с версией и «latest»).

## Безопасность · Security

Об уязвимостях — приватно, по [SECURITY.md](https://github.com/Auterva/.github/blob/main/SECURITY.md).
Report vulnerabilities privately — see SECURITY.md.
