# Veiled Court

A gothic board game for 4 to 8 players that runs in the browser. Players explore a cursed palace together until a nightmare begins and, in most games, one or two of them turn against the group.

**Play it:** [veildcourt.ggff.net](https://veildcourt.ggff.net) (in Vietnamese, Discord account needed)

![The basement during a nightmare: rooms seen from above, monsters on the board, the players on the left and the current player's items below](docs/board-basement.jpg)

This page describes the project. The source code is not public, but I am happy to show it in an interview.

## My part

I wrote the requirements, directed AI coding agents and tested each build. The agents wrote the code. I also run the live game on an Ubuntu server.

## The game

- The palace has three floors. Walking through a door into an empty space places a new room, and most rooms give the player an item, an event or an omen.
- Each omen can start the nightmare. The omen and the room decide which scenario is played, who becomes a traitor and what each side has to do to win.
- 10 of the 57 scenarios have no traitor. The whole group plays against monsters that the game controls.

| Content | Count |
| --- | --- |
| Characters | 8 |
| Room tiles | 57 |
| Cards | 405 (318 events, 76 items, 11 omens) |
| Scenarios | 57 |

## Screenshots

| Choosing a character | The throne room on the ground floor |
| --- | --- |
| ![Character selection with portraits, stats, a special ability and a starting item](docs/characters.png) | ![The aviary, the throne room, the royal bath and a secret staircase to the basement](docs/board-ground-floor.jpg) |

These come from real games. The names and avatars of other players are covered.

## Built with

| Part | Technology |
| --- | --- |
| Web client | TypeScript, React, Vite, Three.js for the 3D board |
| Game server | Node.js, Fastify, Socket.IO, PostgreSQL with Drizzle |
| Rules engine | TypeScript, Zod, Vitest |
| Discord | OAuth2 sign-in and a discord.js bot that opens game rooms and helps run [Blood on the Clocktower](https://github.com/thientuong225/botc-bot) sessions |
| Hosting | Ubuntu, nginx, PM2 |

## How it works

```mermaid
flowchart LR
  browser["Player's browser"] -->|command| server["Game server"]
  server -->|"command + current state"| engine["Rules engine"]
  engine -->|"new state + events"| server
  server -->|"only what this player may see"| browser
```

**The server decides everything.** The browser only sends what the player wants to do, such as moving to a room. The server checks the command, applies the rules and saves the result in one database transaction. That transaction locks the match, so two commands that arrive together are handled one after the other.

**Same input, same game.** The rules engine never reads the clock, the network or `Math.random()`. Dice and shuffles come from a seeded generator whose position is saved with the match, so the same seed and the same commands always give the same game.

**Players only receive what they may know.** The random seed, the order of the decks, undrawn cards and the other side's instructions stay on the server. Each player's view is built field by field instead of copying the state and removing secrets, so a field added later is not sent by accident.

**Commands are safe to repeat.** Every command has an id and the revision it was based on. The engine rejects a repeated id or an old revision, so a double click or a reconnect cannot play a move twice.

**Sign-in.** Players sign in with Discord OAuth2 and PKCE. The database stores only a hash of each session token.

## Tests and balance

The rules engine has 345 automated tests. Bots also play full games against each other to find scenarios that favour one side. A tuning script then adjusts round limits, monster numbers and monster health, and the bots play again.

Result of 1,500 bot games, 300 for each table size:

| Players | Traitors or monsters win | Survivors win |
| --- | --- | --- |
| 4 | 54% | 46% |
| 5 | 49% | 51% |
| 6 | 49% | 51% |
| 7 | 58% | 42% |
| 8 | 47% | 53% |

The bots play in a simple way, so these numbers show whether the rules lean to one side. They do not predict how people will do.

## Known limits

- The game is only in Vietnamese.
- The main file of the rules engine has about 3,000 lines. It would be easier to work on if it were split by action.

## Credits

The rules are inspired by the board game *Betrayal at House on the Hill*. The palace, rooms, cards and scenarios were written for this game, and it is not connected to that game's publisher. The 3D board uses free (CC0) models by KayKit and Quaternius.
