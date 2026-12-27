# Tic Tac Toe

A polished, responsive browser game combining classic local multiplayer with a Minimax-powered computer opponent.

**Play:** https://harshit2k9.github.io/tictactoe/

## Features
- Play against the computer or locally with a friend.
- Three AI levels: Easy (random), Medium (tactical), and Impossible (full Minimax search).
- Optimal Minimax play with depth-aware scoring.
- Undo, new round, and persistent scoreboard.
- Responsive interface, accessible controls, reduced-motion support, and optional Web Audio tones.
- No build step or runtime dependencies.

## Run locally
```bash
git clone https://github.com/harshit2k9/tictactoe.git
cd tictactoe
python -m http.server 8000
```
Open http://localhost:8000.

## Structure
| File | Purpose |
| --- | --- |
| index.html | Application structure and interface |
| style.css | Responsive design system and animations |
| script.js | Game logic, scoring, and Minimax AI |
| .github/workflows/pages.yml | GitHub Pages deployment |

## AI
The computer plays O and the human starts as X. Impossible difficulty evaluates all legal continuations with Minimax. Terminal states include a depth preference so the AI takes wins quickly and delays losses. Medium prioritizes immediate wins, blocks, and center/corner control.

## Deployment
The GitHub Actions workflow deploys the repository root on pushes to main. Set GitHub Pages' source to **GitHub Actions** in repository settings if it is not already enabled.

## License
No license is currently declared. Add a license before accepting external reuse or contributions.
