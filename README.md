Rock, Paper, Scissors — Brain Training Game 🪨📄✂️

A fast-paced, brain-training iOS game built with SwiftUI that challenges players to either win or lose against the app's move under pressure.

📱 About The Project

RSP Shoot (rsp-shoot) is an interactive SwiftUI game based on the classic Rock, Paper, Scissors mechanics—with a cognitive twist. On each round, the app displays a randomly chosen move (Rock, Paper, or Scissors) alongside a dynamic prompt instructing the player to either Win or Lose that round.

This project demonstrates core SwiftUI state management (@State), conditional game logic, score tracking across a 10-question session, custom button styling, and interactive alerts.

🛠️ Built With

SwiftUI — Declarative UI framework for game boards, dynamic prompts, scoreboards, and end-of-game alerts.

Swift — Powers randomized move generation, win/lose evaluation logic, and round progression.

Xcode / iOS SDK — Development, debugging, and iOS Simulator testing environment.

Git & GitHub — Version control and repository hosting.

✨ Features

Dynamic Win/Lose Twist: Every round randomly flips the objective—players must quickly evaluate whether to beat or intentionally lose to the displayed move.

10-Round Challenge Mode: Tracks player progress over a 10-round session with instant score updates (+1 for a correct choice, -1 for an incorrect choice).

Clean, Responsive Interface: Bold emoji/icon-driven controls (🪨, 📄, ✂️) designed for quick tapping and clear visual feedback.

Game Over Summary & Reset: Displays a final score alert at the end of round 10 with a one-tap restart option to play again.


📂 Project Structure

rsp-shoot/
├── rsp_shootApp.swift      # Application entry point
├── ContentView.swift       # Main game view, move/goal randomization, and scoring logic
└── Assets.xcassets         # App icons, colors, and visual assets
