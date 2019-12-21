# Gameflow
1. Player one visits site and starts a new game
2. Player one shares unique game link to player two
3. Player two enters game and is connected to player one
- once both players fills 17/100 squares, then the game can start
- score count (0/17)
- reset game
- player one choose square, if its the opponents ship square, then subtract from the ship state (17--)
else the square turns grey, then its the next user's turn
- while the user is waiting for the other player to attack, then currentPlayer = true || false, currentPlayer = 0 || 1
- OPTIONAL: if user never hits a ship, game is over (83/100) 

4. Both players must set all pieces and click GAME START before gameplay
5. Once a player loses all ships, then the game is over
6. Winner of the game is displayed on both screens


  ATTACK_SHIP,
  END_GAME,
  PLAYER_ONE_ATTACK,
  PLAYER_TWO_ATTACK,
  SELECT_SHIP,
  SET_IS_PLAYING,
  SET_SHIP,
  START_NEW_GAME,
  TOGGLE_TURN
