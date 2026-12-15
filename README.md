![Online Chess: The open challenges, the games in progress and the players who are online.](.github/online-chess.png)

# Online Chess

An open source online chess site for a chess club or a group of friends, with a lobby of open challenges, live games with clocks, ratings and replays of finished games. Use the online chess site as it is, or ask an AI agent such as Claude Code for each change your club needs.

**[Run the online chess site on your machine](https://elements.dev/apps/online-chess)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Lobby.** A player posts a challenge at 3+2, 5+0 or 10+0. The first player to accept gets the other color, and both players go to the board.
- **Live games.** Each move appears on the opponent's board at once, along with both clocks. The server accepts only legal moves.
- **Draws and resignation.** A player offers a draw, and the opponent accepts or declines. A player can also resign.
- **Spectators.** Anyone signed in can watch a game in progress from the lobby and see its moves as they are played.
- **Ratings.** A result changes both players' ratings. Each player's profile shows the rating, the record and every game played.
- **Replays.** A finished game opens on its final position. The move list and the arrow buttons step through the game from the first move.

## Elements

You continue building the online chess site with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This online chess site is built with these parts of Elements:

- **Channels.** Each move, draw offer and resignation reaches both players and every spectator, and the lobby's challenges and online players update on every open lobby.
- **RPC functions.** The board calls server functions to move, offer a draw and resign, and the server checks each move is legal.
- **Sign-in and sessions.** Players create an account with a username and sign in with the username or the email.
- **Jobs and cron.** A job runs every minute and ends the games where a clock ran out.
- **Migrations.** SQL files define the tables and the sample players and games, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
