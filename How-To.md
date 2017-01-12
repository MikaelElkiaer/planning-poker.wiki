# How To Use Planning Poker
![Home Screen](http://imgur.com/iv47j5I.png)
![Game Screen](http://imgur.com/jefYYh1.png)

## Creating a game
A new game is created by clicking the Create Game on the Home screen.
Note: Only one game can be created per user.

## Joining a game
A game can be joined in two ways:

1. Entering a game id (8 hexadecimal characters) from the Home screen.
2. Following a game URL (which game creator could forward by copying his URL)
  * E.g. http://plpk.herokuapp.com/game/abcdef12

### Spectating a game
A game can be joined as a spectator, disabling the game functionality while allowing to watch the game.
This can be done in two ways:

1. Entering a game id and checking the spectate box (shady guy) in the Home screen.
2. Following a game URL, with an added spectate=true query parameter
  * E.g. http://plpk.herokuapp.com/game/abcdef12?spectate=true

## Playing the game
The host is the game master (marked by a star). This means that only the host can start and end rounds, by using the Play/Stop button in the top right corner of the game panel.

### New round
Initially, it is not possible to vote.
When a new round is started, all cards are reset to "has not voted", and players can now vote.
When a player selects a card, by clicking his card (marked by his selected name and highlighted with blue), the card will change to that value, yet remain hidden as "has voted" for all other players.

### End of round
A round ends when the game master clicks the Stop button.
All cards are revealed, and once again it is not possible to change votes.

### Rinse and repeat...