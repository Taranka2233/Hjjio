# Найт-Сити Нет — сборка APK

Приложение — это веб-приложение (`www/index.html`, автономное) + нативная оболочка Capacitor,
которая даёт доступ к функциям телефона: контакты, камера, GPS, микрофон, уведомления, файлы.

---

## Если вы уже собирали раньше (обновление)

В проект добавились плагины устройства. Просто в папке `apk-build/`:

```bash
npm install
npx cap sync
npx cap open android
```

Затем в Android Studio: **Build → Build Bundle(s)/APK(s) → Build APK(s)**.

> `npm install` докачает новые плагины, `npx cap sync` встроит их и их разрешения в проект Android.
> Если Android Studio предложит «Gradle sync» — согласитесь и дождитесь окончания.

---

## Первая сборка с нуля

**Установить один раз:** [Node.js 18+](https://nodejs.org), [Android Studio](https://developer.android.com/studio) (+ Android SDK, JDK 17).

**В папке `apk-build/`:**

```bash
npm install
npx cap init "Найт-Сити Нет" net.nightcity.chat --web-dir=www
npx cap add android
npx cap sync
npx cap open android
```

В Android Studio: **Build → Build Bundle(s)/APK(s) → Build APK(s)** → ссылка **locate** → `app-debug.apk`.

Или одной командой (без открытия студии):
```bash
cd android
gradlew assembleDebug
```
Файл: `android\app\build\outputs\apk\debug\app-debug.apk`

---

## Разрешения устройства

Плагины сами объявляют нужные разрешения — при `npx cap sync` они попадают в `AndroidManifest.xml`.
Приложение запрашивает их **в момент использования** (при синхронизации контактов, съёмке фото, отправке гео и т.д.),
а также вручную в **Настройки → Разрешения приложения**.

Подключены плагины:
- `@capacitor-community/contacts` — контакты (READ_CONTACTS)
- `@capacitor/camera` — камера (CAMERA)
- `@capacitor/geolocation` — GPS (ACCESS_FINE/COARSE_LOCATION)
- `@capacitor/push-notifications` — уведомления (POST_NOTIFICATIONS)
- `@capacitor/filesystem` — память/файлы
- `@capacitor/share` — приглашения друзей
- `@capacitor/status-bar` — тёмный статус-бар

> Микрофон для голосовых запрашивается системой автоматически при записи.

---

## Что уже работает в приложении
- **Регистрация/вход по электронной почте** (код + пароль). Аккаунт хранится **локально на устройстве** (без сервера).
- **Контакты**: кнопка вверху списка → «Синхронизировать» → доступ к телефонной книге → раздельно «уже в приложении» и «пригласить».
- **Камера / GPS / файлы / голосовые** — через реальные API устройства (в APK).
- **Уведомления, разрешения** — управляются в Настройках.
- Демо-чаты оставлены на время разработки.

## Дальше (когда понадобится реальный обмен сообщениями между людьми)
Нужен сервер/бэкенд. Проще всего — Firebase (Auth + Firestore). Код можно подключить поверх текущего —
структура приложения к этому готова (единая точка входа/аккаунт).
