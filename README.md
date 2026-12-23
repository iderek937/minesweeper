<div align="center">

# 💣 Minesweeper

A cross-platform take on the classic logic puzzle game, built with
TypeScript, React, React Native and Tauri.

**Web · iOS · Android · macOS · Windows · Linux**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

🚧 Under Development

</div>

## About

Minesweeper is a single-player logic puzzle game where the objective
is to reveal all safe cells on a board without detonating any hidden
mines. Numbers on revealed cells indicate how many adjacent cells
contain mines.

This project explores cross-platform application development through
a shared TypeScript game engine, a React web application, a React
Native mobile application and a Tauri desktop application.

## Planned Features

- Classic Minesweeper gameplay
- Beginner, intermediate and expert difficulty levels
- Custom board dimensions and mine counts
- First-click safety
- Flagging and chording
- Game timer and remaining mine counter
- Personal best times and game statistics
- Light and dark themes
- Keyboard, mouse and touch controls
- Offline gameplay

## Tech Stack

| Area               | Technology                           |
| ------------------ | ------------------------------------ |
| Language           | TypeScript                           |
| Web                | React, Vite                          |
| Mobile             | React Native, Expo                   |
| Desktop            | Tauri, Rust                          |
| Styling            | CSS Modules, React Native StyleSheet |
| Testing            | Vitest, React Testing Library        |
| Package management | pnpm Workspaces                      |
| CI/CD              | GitHub Actions                       |

## Architecture

The project will use a monorepo architecture with a shared game
engine and platform-specific applications.

The game engine will be independent of any UI framework, allowing
all platforms to share the same game rules, algorithms and state
transitions.

## Planned Project Structure

```text
minesweeper/
├── apps/
│   ├── web/           # React web application
│   ├── mobile/        # React Native mobile application
│   └── desktop/       # Tauri desktop application
├── packages/
│   ├── core/          # Shared game engine
│   └── hooks/         # Shared React hooks
└── docs/              # Project documentation
```

## Roadmap

- [ ] Project initialization and monorepo setup
- [ ] Shared game engine
- [ ] Web application
- [ ] Testing and web deployment
- [ ] Android and iOS applications
- [ ] Desktop applications
- [ ] Cross-platform distribution

## License

This project is licensed under the [MIT License](./LICENSE).
