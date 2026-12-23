# 🌐 Multi-Language Support App

**Module 1 · Hands-On 2 — App Development (Android Studio)**

One app, many languages. This Android app demonstrates **internationalization (i18n)**:
every word on screen lives in string resources, and Android automatically loads the
translation that matches the device language. An in-app switcher also lets the user
change the language instantly, and the choice is remembered for the next launch.

Built with **Kotlin + XML layouts** in Android Studio.

---

## 🎬 Demo

▶️ **[Watch the demo video](docs/demo.mp4)** — the same screen in English, Telugu, Hindi and Spanish.

| English | తెలుగు (Telugu) | हिन्दी (Hindi) | Español (Spanish) |
|---|---|---|---|
| ![English](docs/screenshot-english.png) | ![Telugu](docs/screenshot-telugu.png) | ![Hindi](docs/screenshot-hindi.png) | ![Spanish](docs/screenshot-spanish.png) |

---

## ✨ What this app demonstrates

- **String resources, not hard-coded text** — the layout (`activity_main.xml`) references
  `@string/...` everywhere, so no user-facing text is written directly in XML or Kotlin.
- **Resource qualifiers** — translations live in language-specific folders
  (`values-te`, `values-hi`, `values-es`) and Android picks the right one automatically
  based on the device locale, falling back to the default `values` folder (English).
- **In-app language switcher** — four language buttons switch the whole UI instantly
  without changing the phone's system language.
- **Persistence with SharedPreferences** — the selected language is saved and re-applied
  on the next launch.
- **Polished UI in pure XML + Kotlin** — animated gradient header with floating orbs,
  rounded cards, gradient buttons with press effects, staggered entrance animations,
  edge-to-edge layout with proper window-inset handling, and a localized Toast.

## 🗣️ Supported languages

| Resource folder | Language | Locale code |
|---|---|---|
| `res/values/` | English (default / fallback) | `en` |
| `res/values-te/` | తెలుగు (Telugu) | `te` |
| `res/values-hi/` | हिन्दी (Hindi) | `hi` |
| `res/values-es/` | Español (Spanish) | `es` |

Each folder contains a `strings.xml` with the **same string keys** translated —
`app_name`, `title_text`, `greeting_text`, `welcome_text`, `button_text`, `toast_text`, etc.
Adding a fifth language is as simple as creating one more `values-<code>` folder.

## 🔄 How language switching works

1. **First launch** — no saved preference exists, so Android uses the **device locale**
   and loads strings from the matching `values-<code>` folder (or the default English).
2. **User taps a language button** (English / తెలుగు / हिन्दी / Español) —
   `MainActivity.setLanguage()` saves the locale code (`en` / `te` / `hi` / `es`) into
   `SharedPreferences` (file `settings`, key `language`) and calls `recreate()`.
3. **Before the UI loads** — `attachBaseContext()` reads the saved code and wraps the
   context with a `Configuration` set to that `Locale`, so every `@string` resource is
   reloaded in the chosen language. The selected button is highlighted with a gradient.
4. **Next launch** — the saved choice is applied again automatically; the app remembers
   your language even after it is closed.

The "Say Hello" button shows a Toast in the current language, proving that even
runtime strings (`getString(R.string.toast_text)`) follow the selected locale.

## 📁 Project structure

```
module1handson2/
├── app/
│   ├── build.gradle.kts                  # App module config (SDK levels, dependencies)
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/module1/handson2/multilanguagesupportapp/
│       │   │   └── MainActivity.kt       # Locale handling, switcher, UI styling/animations
│       │   └── res/
│       │       ├── layout/
│       │       │   └── activity_main.xml # Single-screen UI (all text via @string)
│       │       ├── values/strings.xml    # 🇬🇧 English (default)
│       │       ├── values-te/strings.xml # 🇮🇳 Telugu
│       │       ├── values-hi/strings.xml # 🇮🇳 Hindi
│       │       ├── values-es/strings.xml # 🇪🇸 Spanish
│       │       ├── values/               # colors.xml, themes.xml
│       │       ├── values-night/         # Dark theme
│       │       └── drawable/ · mipmap-*/ # Launcher icons
│       ├── test/                         # Unit tests
│       └── androidTest/                  # Instrumented tests
├── docs/                                 # Demo video + screenshots (this README's media)
├── gradle/                               # Version catalog + Gradle wrapper
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew / gradlew.bat
```

- **Package:** `module1.handson2.multilanguagesupportapp`
- **Single activity:** `MainActivity` — no fragments, no navigation library needed.

## 🛠️ Tech stack

| Item | Value |
|---|---|
| Language | Kotlin |
| UI | XML layouts (ScrollView + LinearLayout cards), Material 3 theme |
| Min SDK | 24 (Android 7.0) |
| Target / Compile SDK | 37 |
| Libraries | AndroidX AppCompat, Core KTX, Activity KTX, ConstraintLayout, Material |
| Persistence | SharedPreferences |
| Build | Gradle (Kotlin DSL) with version catalog |

## ▶️ How to run

1. Clone or download this repository.
2. Open the project folder in **Android Studio** and let Gradle sync finish.
3. Connect an Android phone (USB debugging on) or start an emulator (API 24 or higher).
4. Press **Run ▶** — the app installs and opens in your device language
   (English if your device language is not one of the four supported).

> 💡 To see Android's automatic locale selection, set your phone/emulator language to
> Telugu, Hindi or Spanish *before* first launch (or clear the app's storage), then open
> the app — it starts directly in that language.

## 🎓 Demo steps (for presentation)

1. **Launch the app** — point out the gradient header, greeting card and the
   "Current language" label.
2. **Tap తెలుగు** — the entire screen (title, greeting, buttons, quote) switches to
   Telugu instantly; the Telugu button is now highlighted.
3. **Tap हिन्दी, then Español** — same instant switch each time; note that not a single
   word stays in the previous language.
4. **Tap the "Say Hello" button** in any language — the Toast also appears translated.
5. **Close and reopen the app** — it reopens in the last selected language
   (SharedPreferences persistence).
6. **Show the code** — open `res/values-te/strings.xml` next to `res/values/strings.xml`
   to show identical keys with translated values, and `MainActivity.kt` for
   `attachBaseContext()` + `setLanguage()`.

---

*Module 1 Hands-On 2 · Multi-Language Support App · Kotlin + XML · Android Studio*
