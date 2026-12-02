# Doppelganger

Doppelganger is a memory card-matching game for Android. Players flip cards to find matching pairs of sweet treats before they run out of attempts.

## Features
- **Sign up and log in** with Firebase Authentication
- **3 levels** with growing difficulty:
  - Level 1: 3 pairs, 3 mistakes allowed
  - Level 2: 6 pairs, 4 mistakes allowed
  - Level 3: 12 pairs, 9 mistakes allowed
- **Level unlocking:** each level opens only after the one before it is completed
- **Coin rewards** based on speed, so faster players earn more coins
- **Card style shop:** players spend coins to unlock new card designs
- **Saved progress:** levels and coins are stored in Firebase Realtime Database

## Tech Stack
- Java
- Android Studio
- Firebase Authentication
- Firebase Realtime Database

## Design
The game uses a shared base class for the core game logic, such as flipping, matching, counting mistakes and saving progress. Each level extends it with its own layout and reward rules.
