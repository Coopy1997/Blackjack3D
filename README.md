# Blackjack 3D

Blackjack 3D is a fake-chip, single-player blackjack game built as a full-screen Three.js table with vanilla JavaScript. The old academy/training interface has been replaced by a playable 3D casino-style game.

No real-money gambling is included. There are no deposits, casino links, real currency, or wagering with anything other than fake chips.


The frontend runs through Vite and the Express API still runs locally for future persistence work.


## Current Game

- Full-screen Three.js blackjack table.
- Vanilla JavaScript game loop and UI.
- 6-deck shoe.
- Dealer hole card.
- Dealer stands on 17.
- Blackjack pays 3:2.
- Hit, stand, double, and split.
- Fake-chip bankroll persisted in localStorage.
- Draggable/tappable chip pile for betting.
- 3D cards with generated card faces and backs.
- 3D chip stack on the betting circle.
- Shoe and discard tray models.
- Physics-style card and chip motion using spring targets, velocity, bounce, damping, and rotation.
- Dealer reveal and result flow.
- Running Hi-Lo count display for visible cards.
- Keyboard shortcuts: H, S, D, P, Space, N.

## Stack

- Three.js
- Vanilla JavaScript
- Vite
- Node.js / Express backend remains available for future saved games or accounts
