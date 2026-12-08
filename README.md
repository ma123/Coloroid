# Coloroid

A one-touch colour-matching arcade game for Android, made in Unity. A ball bounces inside a ring made of coloured segments. Rotate the ring so the ball always hits the segment that matches its colour.

<p align="center">
  <img src="Kampan/Snimka_obrazovky_2016-09-05-18-54-15-101.jpeg" width="24%" alt="Main menu with top score" />
  <img src="Kampan/Snimka_obrazovky_2016-09-05-18-54-22-690.jpeg" width="24%" alt="Tutorial: tap left and right" />
  <img src="Kampan/Snimka_obrazovky_2016-09-05-18-55-26-746.jpeg" width="24%" alt="Four-colour ring" />
</p>

## Gameplay

- **Tap the left half** of the screen to turn the ring 90° one way, **the right half** to turn it the other way. The top quarter of the screen is reserved for buttons.
- When the ball hits the segment of its own colour you score a point, the ball takes a new random colour, and it bounces off in a new direction.
- Hit the wrong colour and the game is over.
- The ring gains colours as your score grows: 2 colours at the start, then 3 at 5 points, 4 at 15, 5 at 30, 6 at 60, 8 at 100, and 10 at 150.
- Top score saved on the device, sound toggle, pause, screen shake and pop animations.
- Interstitial ads (Google Mobile Ads). Google Play Games leaderboards are prepared in `LeaderboardManager.cs` behind the `CW_Leaderboard` define, with placeholder IDs.

## Project

| | |
| --- | --- |
| Engine | Unity 5.4.0f3 |
| Platform | Android (package `sk.ag.coloroid`) |
| Language | C# |
| Plugins | Google Mobile Ads |

| Script | What it does |
| --- | --- |
| `Controller.cs` | Game flow: menu, score, high score, game over, sound, ring setup |
| `BallController.cs` | Tap input: rotates the ring left or right |
| `BallMove.cs` | Ball movement, random colour, bounce direction |
| `CircleBlock.cs` | One coloured segment of the ring and the colour check |
| `ShakeCamera.cs` | Camera shake on game over |
| `AdManager.cs` | Interstitial ads |
| `LeaderboardManager.cs` | Optional Google Play Games leaderboards |
| `UI/` | Small tweening helpers for menu animations |

The game scene is `Assets/Scenes/GameScene.unity`.

## Opening the project

1. Install **Unity 5.4** (5.4.0f3) with Android Build Support from the [Unity download archive](https://unity.com/releases/editor/archive). Newer versions can open it after an automatic upgrade, but the Google Mobile Ads plugin may need updating.
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scenes/GameScene.unity` and press Play. Click the left or right half of the Game view to rotate.

To build your own version, set your own ad unit ID in `Assets/Scripts/AdManager.cs` and sign with your own keystore.
