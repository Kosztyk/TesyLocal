# TesyLocal 3.5 (BG/EN)

Unofficial Android application for local HTTP control of TESY Wi-Fi convectors. No cloud account is required by the app itself. Not affiliated with TESY.

## Features
- Local IPv4 discovery and manual IP entry (including routed VPN access).
- Power, target temperature, manual/comfort/eco/night modes and supported device settings.
- Bulgarian and English interface, automatic initial language selection and manual switching.
- Command confirmation through device status; no automatic command resend.

## Compatibility and limitations
The underlying HTTP controls were tested on CN06AS firmware 4.79; version 3.5 itself still needs an Android build and device test. Actual room temperature, live heating state and weekly scheduling are not supported. The appliance may lose local connectivity when its cloud MQTT connection is blocked; fully offline operation is not established. HTTP is unencrypted and status reads require no authentication. Use only a trusted LAN or VPN; never expose the appliance HTTP port to the internet. Keep the original appliance safety controls intact.

## Build
Open this directory in Android Studio with JDK 17, Android SDK 35 and Gradle 8.9 (Android Gradle Plugin 8.7.3). Sync and build a debug APK. If needed, generate a wrapper with `gradle wrapper --gradle-version 8.9`. Output: `app/build/outputs/apk/debug/app-debug.apk`.

## Български
Неофициално Android приложение за локално управление на TESY конвектори чрез HTTP. Поддържа откриване на уреди, ръчно въвеждане на IP, четири режима, настройки и превключване BG/EN. Самото приложение не изисква облачен акаунт. Основните команди са проверени на CN06AS с фърмуер 4.79; версия 3.5 предстои да бъде компилирана и тествана. Няма измерена стайна температура, моментно състояние на нагревателя или седмична програма. При блокиране на MQTT конвекторът може да загуби локална достъпност. Използвайте доверена локална мрежа или VPN, без публично отваряне на HTTP порта. За компилиране вижте указанията по-горе.
