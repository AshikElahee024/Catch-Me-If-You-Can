#  Catch Me If You Can

**A Kotlin-based Android Multiplayer Role-Guessing Game**

Catch Me If You Can is an offline, local multiplayer Android game inspired by the traditional King–Queen–Thief-style role-guessing game. Designed for four players sharing a single device, the game combines secret role assignments, animated card reveals, deduction, and a cumulative scoring system across ten rounds.

The objective is simple: the Knight must identify the Thief among the other three players. Can you catch the Thief?

##  Game Overview

Each round, four players are randomly assigned four unique roles:

-  **King**
-  **Prince**
-  **Knight**
-  **Thief**

Players reveal their assigned roles one at a time while keeping them secret from the others. Once everyone has revealed their role, the Knight gets to guess who the Thief is.

The game continues for **10 rounds**, with roles shuffled in every round. At the end, the player with the highest cumulative score wins.

##  Features

- **Four-Player Gameplay:** Play with four participants on a single Android device.
- **Random Role Assignment:** Every round assigns one unique instance of each role.
- **Secret Role Reveal:** Players reveal their roles sequentially.
- **Animated Cards:** Interactive card-flip animations for an engaging experience.
- **Thief Guessing:** The Knight selects one of the three eligible players.
- **Automatic Scoring:** Points are calculated according to the game's rules.
- **Cumulative Score Tracking:** Scores are maintained throughout all ten rounds.
- **Offline Gameplay:** No internet connection, account, or remote server required.
- **Replay:** Start a new game after completing a session.

##  Game Rules

1. Enter the names of four players.
2. The game randomly assigns King, Prince, Knight, and Thief.
3. Each player reveals their role privately, one at a time.
4. After all four players reveal their roles, the Knight must guess the Thief.
5. The selected player's role is revealed, and the result is displayed.
6. Points are awarded according to the scoring rules.
7. The next round begins with a fresh random role assignment.
8. After ten rounds, the final standings are displayed.

##  Scoring System

| Role      | Knight guesses correctly | Knight guesses incorrectly |

| King      | 100                      | 100 
| Prince    | 80                       | 80 
| Knight    | 90                       | 0 
| Thief     | 0                        | 90 
| **Total** | **270**                  | **270** 

The scoring system ensures that every round distributes exactly **270 points** among the four players.

##  Gameplay Screens

The application consists of the following main screens:

1. **Home Screen** – Entry point to the game.
2. **Player Setup Screen** – Enter the names of four players.
3. **Secret Role Screen** – View the hidden role card.
4. **Role Reveal Screen** – Reveal the assigned role.
5. **Guessing Screen** – The Knight identifies the suspected Thief.
6. **Score Screen** – View round scores and cumulative totals.
7. **Final Results** – View the final standings after ten rounds.

## 🛠️ Technology Stack

| Technology                | Purpose |

| Kotlin                    | Primary programming language |
| Android Studio            | Development environment |
| Jetpack Compose           | Declarative UI development |
| Material 3                | UI components and styling |
| Navigation Compose        | Screen navigation |
| Kotlin Coroutines         | Asynchronous operations and animation behavior |
| Gradle Kotlin DSL         | Build configuration |
| Git & GitHub              | Version control and collaboration |

##  Architecture

The application follows a modular, state-driven architecture consisting of:

- **Presentation Layer:** Jetpack Compose screens and UI interactions.
- **Navigation & Session State:** Manages screen transitions and game progress.
- **Game Logic:** Handles role assignment and score calculations through `GameManager`.
- **Domain Models:** Represents players, roles, game state, and game sessions.
- **Resources:** Contains card artwork and other visual assets.

The game uses in-memory Kotlin data models to manage players, roles, rounds, and scores. No external database is required for the current gameplay implementation.

##  Getting Started

### Prerequisites

- Android Studio
- Android SDK
- Kotlin support
- An Android emulator or physical Android device

### Installation

1. Clone the repository:
   https://github.com/AshikElahee024/Catch-Me-If-You-Can.git
  
2. Open the project in Android Studio.

3. Allow Gradle to sync and download the required dependencies.

4. Connect an Android device or start an emulator.

5. Click **Run ▶** in Android Studio to build and launch the application.

## Project Structure

The application is organized around the following logical components:


Catch-Me-If-You-Can/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── .../
│           │       ├── screens/
│           │       ├── models/
│           │       ├── navigation/
│           │       └── game/
│           │
│           ├── res/
│           │   └── drawable/
│           │
│           └── AndroidManifest.xml
│
├── build.gradle.kts
├── settings.gradle.kts
└── README.md


##  Current Limitations

Some features are not fully implemented in the current version:

- Tie handling in the final results.
- Duplicate player-name validation.
- Some Settings screen controls.
- Persistent game sessions across application restarts.
- Online multiplayer and cross-device synchronization.

The current implementation is designed for offline, shared-device gameplay with four players.

##  Future Improvements

Potential improvements include:

- Support for more than four players and additional roles.
- Customizable scoring rules and round counts.
- Persistent game data using Room or DataStore.
- Improved privacy between consecutive role reveals.
- Sound effects and haptic feedback.
- Better accessibility and UI customization.
- Online or LAN multiplayer support.
- Additional unit and integration tests.

##  Contributors

Developed as part of **CSE 2100 – Software Development Project I** at the **Rajshahi University of Engineering & Technology (RUET)**.

| Contributor        | Roll    | Responsibilities |

| Md. Ashik E Elahee | 2403009 | Gameplay, role assignment, game state, guessing, scoring, and integration 
| Md. Samiul Islam   | 2403148 | Home screen, UI assets, visual design, Rules and Settings screens 

**Supervisor:** MD. Fahim Faisal  
Lecturer, Department of Computer Science & Engineering, RUET.

##  License

No open-source license has been specified yet.

---

**Catch Me If You Can — Every role has a secret. Every round has a winner. Can you catch the Thief?**
