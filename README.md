<div align="center">

# 🎵 Lab Week 8: Artist Explorer

**An Android app that shows an artist's profile and albums, then the track list of each album, using TheAudioDB API.**

![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)

</div>

> Week 8 lab at **Universitas Ciputra Surabaya** · Oct – Nov 2025

## Features

- Artist profile and album list (the app loads Justin Bieber by default)
- Album detail screen with its tracks
- Loading and error states

## Tech Stack

Kotlin · Jetpack Compose (Material 3) · MVVM · Navigation Compose · Retrofit and Gson · Coil · [TheAudioDB API](https://www.theaudiodb.com/free_music_api) · min SDK 28

## Running

Open the project in Android Studio and run it on an emulator or device. It uses TheAudioDB's free public test key, so no setup is needed. To show another artist, change the name in `ui/viewmodel/ArtistViewModel.kt`.

## Project Structure

```text
app/src/main/java/com/wesley/lab_week8/
├── data/
│   ├── container/   # Retrofit setup
│   ├── service/     # API interface (artist, albums, album detail, tracks)
│   ├── repository/  # Maps API responses to UI models
│   └── dto/         # API response classes
└── ui/
    ├── model/       # Artist, Album, Track
    ├── route/       # Navigation between home and album detail
    ├── view/        # Home, album detail, loading, and error views
    └── viewmodel/   # ArtistViewModel
```
