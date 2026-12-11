<div align="center">

# ✨ Kahoot Cheat

**Android app in Kotlin with an animated interface and a floating answer overlay.**

![Android](https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Android-7F52FF?logo=kotlin&logoColor=white)
![Version](https://img.shields.io/badge/version-1.2-64748B)

</div>

## 🌟 About the App

Kahoot Cheat lets you search for a public quiz, prepare a local list of questions and answers, and display it in a compact overlay above other apps. You can drag, minimize, expand, and filter the overlay by a snippet of the question.

The interface features moving, translucent gradients, an animated icon frame, and a brief startup animation. English is the default language; in settings, you can choose Polish, German, Spanish, French, or Italian.

## 🎨 Features

- Search quizzes in the public Kahoot catalog off the main UI thread.
- Results list with title, question count, and thumbnail.
- Sort results by title similarity; search ignores case, diacritics, and punctuation.
- Fetch questions and marked answers for a selected quiz.
- Floating overlay with the answer, previous/next buttons, minimize, expand, return to app, and close.
- After minimizing and expanding again, the overlay smoothly positions itself at the bottom center of the screen and can be dragged from there.
- Question filter that updates as you type; the keyboard opens only when you tap the filter field.
- Over a dozen gradient themes and a multicolor text palette. Saved colors also refresh an active overlay.
- Pick a custom icon image used in the app and overlay. Reset restores the default icon.
- **Reset settings** button that immediately restores default values.
- Language support: English, Polski, Deutsch, Español, Français, and Italiano.

## 📲 APK Installation

A prebuilt `Kahoot-Cheat-final.apk` file is included in the project folder.

1. Copy the APK to a phone running Android 7.0 (API 24) or higher.
2. Open the file and allow the installer to install apps from this source if Android prompts you.
3. When launching a quiz for the first time, allow displaying over other apps.

The APK is a debug build meant for direct installation and testing. It is not a signed store release.

## 🛠️ Building in Android Studio

1. Open the entire project folder in Android Studio via **File → Open**.
2. Wait for Gradle sync to finish.
3. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`.

Project requirements: Kotlin, Android Gradle Plugin 9.1.0, Gradle 9.3.1, Android SDK 36, and Minimum SDK 24. The app uses standard Android views and requires no extra UI libraries.

## 🔐 Permissions and Data

- **Internet** — searching the catalog and downloading thumbnails and quiz data.
- **Display over other apps** — keeping the overlay visible while using Kahoot.
- **Notifications and foreground service** — keeping the overlay running on newer Android versions.
- Custom icon images are stored locally in the app's private data.

## 🧭 How to Use

1. Enter a quiz title or part of its name and tap **Search**.
2. Select the result matching the host's quiz.
3. Once questions load, the app opens Kahoot or `kahoot.it`, while the overlay stays on top.
4. Use the arrows or type words from the visible question in the filter to find the matching answer.

The overlay uses the saved question order and does not read the host's screen. If questions are shuffled, match the question using the filter. Data availability and completeness depend on the public catalog and the specific quiz's content.

## 🗂️ Project Structure

```text
app/src/main/java/pl/kahootcheat/app/
├── MainActivity.kt       # search screen, settings, and animations
├── OverlayService.kt     # floating answer overlay
├── QuizRepository.kt    # public catalog communication
├── AppPalettes.kt       # gradient palettes and text colors
└── AppText.kt           # overlay texts in supported languages
