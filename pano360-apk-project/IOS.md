# Сборка iPhone (IPA для AltStore)

1. Firebase → Project settings → Your apps → Add app → **iOS**. Bundle ID: `com.pano360.app`. Остальное пропускай.
2. Скачай `GoogleService-Info.plist` (после включения Google в Authentication) и загрузи его в репозиторий в `pano360-apk-project/ios/App/App/`.
3. GitHub → Actions → **Build iOS IPA** → Run workflow. Через 10-15 минут в Artifacts будет `pano360-ios` (внутри `pano360.ipa`).
4. Установи `pano360.ipa` через AltStore.
