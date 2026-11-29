# ChatBot (Android)

An Android chat interface prototype written in Java. It shows a conversation in a `RecyclerView`, with user and bot messages styled as separate bubbles.

> **Status: UI prototype.** The bot doesn't call an AI or NLP service yet. Tapping the action button adds a sample user message and a canned bot reply after a one-second delay, so the chat layout and animations can be shown.

## Features

- Chat screen built on `RecyclerView` with a custom adapter (`ChatAdapter`)
- Separate layouts for user and bot messages
- Simulated bot "typing" delay before each reply
- Edge-to-edge layout with system-bar insets
- Light and dark themes

## Tech stack

- Java, Android SDK (min API 21, target API 34)
- AndroidX AppCompat, Material Components, ConstraintLayout
- Gradle with a version catalog (`gradle/libs.versions.toml`)

## Run locally

1. Open the project in Android Studio.
2. Let Gradle sync.
3. Run the `app` configuration on an emulator or device.

From the command line:

```bash
./gradlew assembleDebug
```

## Project structure

```
app/src/main/java/com/project/chatbot/
├── MainActivity.java   chat screen and simulated replies
├── ChatAdapter.java    RecyclerView adapter for messages
└── Message.java        message model (text + sender)
app/src/main/res/layout/
├── activity_main.xml
└── item_message.xml
```

## Ideas for next steps

- Connect replies to an API (for example a hosted LLM) instead of the canned response
- Add a text input so the user can type their own messages
- Keep the conversation history across rotations and restarts
