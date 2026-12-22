<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Putarin: slot machine mini game

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Putarin is a slot machine game. Players spend coins to spin the reels, matching symbols pay out, and sound effects play through just_audio.

**Product form:** a small Flutter game with play coins only. There is no real money.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

A slot machine is a compact exercise in animation, random results and game state. This project splits the game logic into a service and the reels and coin counter into widgets.

## Features

**Game**
- Spinning reels with random symbols.
- Coin balance that changes with each spin.
- Sound effects with just_audio.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.19.6 <3.0.0`) |
| Media | just_audio |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A small game for practice. Coins are not money and nothing is saved between sessions.

## Getting started

### Requirements

- Flutter 3.7 (Dart SDK `>=2.19.6 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/putarin.git
cd putarin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
