<div align="center">

<a href="https://grove.gs"><img src="https://raw.githubusercontent.com/grovegs/.github/main/images/grove-games.svg" width="160" alt="Grove Games" /></a>

**We are a game studio, and we share the tools we build our games with.**

[Website](https://grove.gs) · [Contribute](https://github.com/grovegs/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/grovegs/.github/blob/main/SECURITY.md)

</div>

Our games are built from small C# packages that each do one thing. They target .NET, Unity and Godot, but not every package supports all three yet, so the tables below show what works where. They are open source, so you can use them in your games as well.

## Applications

| Name                                            | What it does                                                                                                                  | .NET | Unity | Godot |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | :--: | :---: | :---: |
| [**Canopy**](https://github.com/grovegs/Canopy) | Make games with AI coding agents: say what you want, play the running game beside the chat, and decide. On desktop and phone. |      |   ✓   |   ✓   |

## Packages

| Name                                                                      | What it does                                                                                                          | .NET | Unity | Godot |
| ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | :--: | :---: | :---: |
| [**Audio**](https://github.com/grovegs/Audio)                             | Play music and sound effects with one call, with playlists, fades and separate volumes.                               |      |   ✓   |       |
| [**BehaviourTree**](https://github.com/grovegs/BehaviourTree)             | Game AI as readable behaviour trees, with a live debugger and no allocations per tick.                                |  ✓   |   ✓   |   ✓   |
| [**Database**](https://github.com/grovegs/Database)                       | Save games that survive a crash: a fast local database with migrations and tamper protection.                         |  ✓   |   ✓   |   ✓   |
| [**DependencyInjection**](https://github.com/grovegs/DependencyInjection) | Dependency injection that catches wiring mistakes before gameplay starts, with clear lifecycle phases.                |  ✓   |   ✓   |   ✓   |
| [**DeveloperTools**](https://github.com/grovegs/DeveloperTools)           | Turn fields and methods into an in-game menu for cheats and tuning with one attribute.                                |      |   ✓   |       |
| [**Globalization**](https://github.com/grovegs/Globalization)             | Show 12345 as 12.3K and 90 seconds as 1m 30s: numbers, percentages, durations and Roman numerals without allocations. |  ✓   |   ✓   |       |
| [**Haptics**](https://github.com/grovegs/Haptics)                         | One call for haptic feedback on iOS and Android, with control over intensity, sharpness and duration.                 |      |   ✓   |       |
| [**Input**](https://github.com/grovegs/Input)                             | Pointer and keyboard input by priority, so a press on a button does not reach the game behind it.                     |  ✓   |   ✓   |       |
| [**Logger**](https://github.com/grovegs/Logger)                           | Fast logging that creates no garbage, with log files, rotation and Native AOT support.                                |  ✓   |   ✓   |   ✓   |
| [**Mathematics**](https://github.com/grovegs/Mathematics)                 | Random numbers you can repeat from a seed, numbers big enough for idle games, and shuffle bags.                       |  ✓   |   ✓   |       |
| [**Networking**](https://github.com/grovegs/Networking)                   | Talk to your game server with typed requests, automatic retries and access tokens.                                    |      |   ✓   |       |
| [**Notifications**](https://github.com/grovegs/Notifications)             | Local notifications for mobile games: schedule them, ask for permission, and know which one opened the app.           |      |   ✓   |       |
| [**ObjectPool**](https://github.com/grovegs/ObjectPool)                   | Reuse objects instead of creating new ones: fast pools for collections and your own types, plus GameObjects in Unity. |  ✓   |   ✓   |   ✓   |
| [**Platform**](https://github.com/grovegs/Platform)                       | A clock that ignores changes to the device time, plus app state, display settings and build environment.              |      |   ✓   |       |
| [**Scheduling**](https://github.com/grovegs/Scheduling)                   | Timers and delayed callbacks that create no garbage, in game time or real time.                                       |  ✓   |   ✓   |       |
| [**SecureStorage**](https://github.com/grovegs/SecureStorage)             | Keep secrets on the player's phone, protected by the iOS Keychain and the Android Keystore.                           |      |   ✓   |       |
| [**Serialization**](https://github.com/grovegs/Serialization)             | One model, three formats: fast JSON, MessagePack and CSV, with direct conversion between them.                        |  ✓   |   ✓   |   ✓   |
| [**StateMachine**](https://github.com/grovegs/StateMachine)               | A small state machine for game logic and AI, with guarded transitions and states that every agent shares.             |  ✓   |   ✓   |       |
| [**Steering**](https://github.com/grovegs/Steering)                       | Movement for game AI that heads for its goals, steers around danger and does not flicker.                             |  ✓   |   ✓   |       |
| [**Tween**](https://github.com/grovegs/Tween)                             | Animate any value with tweens and sequences that create no garbage, with easing, loops, punch and shake.              |  ✓   |   ✓   |       |

## Automation

| Name                                                  | What it does                                                                                          | .NET | Unity | Godot |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | :--: | :---: | :---: |
| [**actions**](https://github.com/grovegs/actions)     | Build, test, sign and publish Unity, Godot and .NET projects with ready-made GitHub Actions.          |  ✓   |   ✓   |   ✓   |
| [**workflows**](https://github.com/grovegs/workflows) | Check and release Unity, Godot and .NET projects with a few lines: reusable GitHub Actions workflows. |  ✓   |   ✓   |   ✓   |
