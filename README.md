# Dmg Remote — Android → Unity UDP контроллер урона

Простое Android-приложение, которое по UDP (порт **9050**) отправляет команды вида `dmg:2.50` и меняет множитель урона в Unity.

## Что улучшено в Android-части

- Тёмная тема + нормальный Material-стиль
- Быстрые кнопки ×0.5 / ×1 / ×2 / ×5 / ×10
- Кнопка «Отправить сейчас»
- Корректные разрешения `INTERNET` + `ACCESS_NETWORK_STATE`
- `usesCleartextTraffic="true"` (UDP без TLS)
- Таймаут сокета, UTF-8, более устойчивая отправка
- Подсказки и статус

## Как собрать APK

### Вариант 1 — Android Studio (самый простой)

1. Установи [Android Studio](https://developer.android.com/studio)
2. Открой папку `DmgRemote` как проект (**Open**)
3. Дождись синхронизации Gradle
4. Меню **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. Готовый APK будет в:
   ```
   app/build/outputs/apk/debug/app-debug.apk
   ```

### Вариант 2 — командная строка

```bash
cd DmgRemote
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

Для релизной сборки (подписанной) нужно настроить keystore.

## Как использовать

1. На устройстве с **Unity-игрой** (Editor или Development Build) запусти сцену с компонентом `DamageDebugReceiver`.
2. Узнай IP этого устройства (в той же Wi-Fi сети).
3. Установи APK на второй телефон / эмулятор.
4. Введи IP в поле и двигай ползунок — множитель применяется мгновенно.

### Важно про сеть

- Оба устройства должны быть в **одной Wi-Fi** сети.
- На роутере не должно быть AP Isolation / Client Isolation.
- Firewall на ПК (если Unity на компьютере) должен пропускать UDP 9050.

## Unity-скрипт

Файл `DamageDebugReceiver.cs` уже готов. Просто:

1. Создай пустой GameObject
2. Повесь на него скрипт
3. В любом месте игры используй:

```csharp
float finalDamage = baseDamage * DamageDebugReceiver.DamageMultiplier;
```

В **Release**-сборках множитель всегда = 1 (код под `#if UNITY_EDITOR || DEVELOPMENT_BUILD`).

## Протокол

```
dmg:<float>
```
Пример: `dmg:2.50`

Диапазон, который принимает Unity: `0 … 1000`.
