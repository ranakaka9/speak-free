# 🎙️ SpeakFree — Voice-Based Multilingual Translation App

**SpeakFree** is a high-performance, voice-first multilingual translation mobile application engineered with **Flutter & Dart**. It empowers cross-language communication with real-time speech recognition, instant cloud & offline translation, dynamic text-to-speech playback, live two-way conversation mode, multi-language simultaneous broadcast, and offline phrasebooks.

---

## 🌟 Key Features

1. **🎙️ Voice-First Single Mode**:
   - Giant tactile animated microphone button with pulsating ripple glow.
   - Real-time audio waveform visualizer responding dynamically to input sound levels.
   - Dynamic status pills (`Listening...`, `Translating...`, `Speaking...`).
2. **👥 Two-Way Live Conversation Mode**:
   - Face-to-face split layout for two people speaking different languages.
   - One-touch flip for Speaker A for convenient across-the-table conversations.
   - Automatic turn-taking speech translation & playback.
3. **📡 Multi-Language Broadcast Output**:
   - Speak once in your native language ➔ Translates concurrently into multiple target languages (e.g. English ➔ Spanish + Arabic + Japanese + French).
   - Independent playback and copy controls for each language.
4. **📖 Offline Categorized Phrasebook**:
   - Pre-loaded essential phrases for Travel, Dining, Emergencies, Greetings, and Shopping.
   - Ability to add, edit, and bookmark custom phrases for zero-latency offline access.
5. **📜 Searchable Conversation History**:
   - Complete log of all past translations with language flags and timestamps.
   - Search filter, favorites toggle, and swipe-to-delete.
6. **🌐 Full RTL & Dialect Support**:
   - Dynamic Right-To-Left UI alignment for Arabic (`ar`), Urdu (`ur`), Persian (`fa`), Hebrew (`he`), etc.
7. **⚙️ Audio & Privacy Controls**:
   - Adjustable speech rate (0.5x to 2.0x) and pitch.
   - Auto-play toggle and "Test Audio Voice" preview.
   - Privacy-first: No permanent voice recording storage on remote servers.

---

## 🏗️ Architecture Overview

```
speak_free/
├── lib/
│   ├── main.dart                          # App Entrypoint & MultiProvider setup
│   ├── core/
│   │   ├── constants/
│   │   │   ├── app_colors.dart            # Theme colors & voice state gradients
│   │   │   ├── app_strings.dart           # UI strings & tooltips
│   │   │   └── supported_languages.dart   # 24+ languages, flags, RTL & TTS locales
│   │   ├── theme/
│   │   │   └── app_theme.dart             # Material 3 Light & Dark themes
│   │   ├── utils/
│   │   │   └── text_direction_helper.dart # Dynamic RTL/LTR layout calculator
│   │   └── widgets/
│   │       ├── animated_mic_button.dart   # Pulsing glowing voice button
│   │       ├── audio_wave_visualizer.dart # Live decibel wave animation
│   │       ├── language_badge.dart        # Language chip selector
│   │       └── status_pill.dart           # State indicator (Listening/Translating)
│   ├── data/
│   │   └── models/
│   │       ├── language_model.dart        # Language entity with RTL metadata
│   │       ├── translation_entry.dart     # History log model
│   │       └── phrasebook_item.dart       # Categorized offline phrase model
│   ├── services/
│   │   ├── stt_service.dart               # Speech-to-Text & decibel stream
│   │   ├── translation_service.dart       # Multi-backend & multi-language engine
│   │   ├── tts_service.dart               # Text-to-Speech playback & rate control
│   │   └── storage_service.dart           # SharedPreferences cache & phrase seeder
│   ├── providers/
│   │   ├── translator_provider.dart       # Core voice translation state machine
│   │   ├── conversation_provider.dart     # Two-way conversation state
│   │   ├── history_provider.dart          # Searchable history provider
│   │   ├── phrasebook_provider.dart       # Offline phrasebook provider
│   │   └── settings_provider.dart         # Speech rate, pitch, theme settings
│   └── presentation/
│       ├── screens/
│       │   ├── main_navigation_screen.dart# Bottom navigation bar shell
│       │   ├── home_voice_screen.dart     # Voice & Text translation home
│       │   ├── live_conversation_screen.dart# Two-way dialogue screen
│       │   ├── multi_lang_screen.dart     # Multi-target broadcast translation
│       │   ├── phrasebook_screen.dart     # Offline phrasebook screen
│       │   ├── history_screen.dart        # Translation history screen
│       │   └── settings_screen.dart       # Audio rate, pitch, theme settings
│       └── widgets/
│           ├── language_picker_sheet.dart # Modal sheet with search & flags
│           ├── translation_result_card.dart# RTL-aware card with replay & copy
│           └── conversation_bubble.dart   # Chat turn bubble
└── pubspec.yaml
```

---

## ⚡ STT ➔ Translate ➔ TTS Pipeline Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Mic as AnimatedMicButton
    participant STT as SttService (speech_to_text)
    participant Provider as TranslatorProvider
    participant Trans as TranslationService
    participant TTS as TtsService (flutter_tts)
    participant UI as TranslationResultCard

    User->>Mic: Tap to Speak
    Mic->>Provider: startListening()
    Provider->>STT: startListening(locale)
    STT-->>Provider: Streaming Transcript + Decibel Level
    Provider-->>UI: Update Waveform & Status ("Listening...")
    User->>Mic: Finish Speaking
    Provider->>STT: stopListening()
    Provider->>Trans: translate(text, sourceLang, targetLang)
    Trans-->>Provider: TranslationResult (RTL-aware)
    Provider->>UI: Render Result Card
    Provider->>TTS: speak(translatedText, targetLocale)
    TTS-->>User: Play Audio Aloud
```

---

## 📱 Platform Permissions Setup

### Android (`android/app/src/main/AndroidManifest.xml`)
Add the following permissions inside `<manifest>`:
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />

<queries>
    <intent>
        <action android:name="android.speech.RecognitionService" />
    </intent>
</queries>
```

### iOS (`ios/Runner/Info.plist`)
Add the usage description keys inside `<dict>`:
```xml
<key>NSMicrophoneUsageDescription</key>
<string>SpeakFree needs microphone access to listen to your voice and translate your speech in real time.</string>
<key>NSSpeechRecognitionUsageDescription</key>
<string>SpeakFree uses speech recognition to convert your voice into text for instant translation.</string>
```

---

## 🚀 Getting Started

1. **Install dependencies**:
   ```bash
   cd speak_free
   flutter pub get
   ```
2. **Run on connected device or simulator**:
   ```bash
   flutter run
   ```
