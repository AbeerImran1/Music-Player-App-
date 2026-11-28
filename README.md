# Music-Player-App-

# Pulse (Local Music Player)

> A modern, high-performance Android music player built with Kotlin, Jetpack Compose, and Media3 (ExoPlayer).

[![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=flat&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

## About The Project

**Pulse** is a native Android application designed to play local audio files with a clean, modern interface. It was built to serve as the playback engine for music curated offline (e.g., via Spotify playlist export and audio processing). 

It leverages **AndroidX Media3 (ExoPlayer)** for robust background playback and **Jetpack Compose** for a fully declarative UI.

### Features
- [x] Scan device storage for local `.mp3` files.
- [x] Extract and display metadata (Title, Artist, Album, Album Art) via `MediaStore`.
- [x] Background playback with notification controls (MediaSession).
- [x] Playlist and queue management.
- [x] Modern, responsive UI built with Jetpack Compose.

## Getting Started

### Prerequisites
- **Android Studio** (Latest stable version recommended).
- **Android Device** or **Emulator** running API level 24 (Android 7.0) or higher.
- Local audio files (`.mp3`) stored in the device's `Music` or `Download` folder.

### Installation & Build
1. Clone the repository:
   ```sh
   git clone https://github.com/AbeerImran1/Pulse-Music-Player.git


### DISCLAIMER
One thing to watch out for as a Music Player:
If you download test MP3s (or WAVs) to use while developing the app, do not put them in your Git repository unless they are tiny, royalty-free test files placed specifically in the res/raw or assets folder.

If you have a folder on your PC where you are collecting test music to drag onto your emulator, add that folder to the .gitignore so Git doesn't try to upload gigabytes of music:


Tech Stack & Architecture
Language: Kotlin

UI Toolkit: Jetpack Compose

Media Playback: AndroidX Media3 (ExoPlayer)

Architecture: MVVM (Model-View-ViewModel)

Local Storage: MediaStore API for retrieving audio files.

Future Roadmap
Implement audio focus handling and pause on incoming calls.
Add a 5-band equalizer.
Support for .flac and .wav lossless formats.
Sleep timer functionality.


