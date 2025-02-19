Mud servers like YaGs are real-time interactive mulit-user games. The server must **QUICKLY** handle all player interactions, like connecting, moving about, interacting with mobs and other players, and responding to information requests like Help, Status, or Who.

The Game Loop accomplish the above by **LOOPING**, but in order to not needlessly consume CPU time, the game **SLEEPS** during each loop. Below is a typical game loop 
```
Perform one time start up processing
The Game Loop
  Spawn/Move mobs
  Check for players trying to connect
  If there are no players, then sleep and check for new players until we have a least 1 player connected
  Process input for all players
  Send output to all players
  Sleep
End of The Game Loop
Perform one time shut down processing
```
Processing input from players and sending output to players requires a list of players with their current state (and other info). In YaGs, this is a [Doubly Linked List](https://en.wikipedia.org/wiki/Doubly_linked_list) stucture (PlayerList).
