I tried my best to make sure my dependencies and states were clean and not cyclical. 
The patterns I will use by the end of the project are:
1. Command Pattern
2. Strategy Pattern
3. Observer Pattern
4. Object Pooling

As of right now I only have the Command pattern fully implemented and working in game. The ShotManager system I have does reuse old shots by enabling and disabling the gameobjects after they are done being used. I would love to hear some advice on how I could make the Shot system more efficient. 

The Enemy states are not working as intended although they can see and will start shooting at the player. Once they are shooting they do not leave that state. I would like to have more than 1 enemy type too. I also don't have multiple spells the Player is able to cast. I used NavhMesh to be a quick fix so the enemies and player won't go through walls, but I haven't adjusted the properties yet so it is a little wonky. 

Most of my scripts are sectioned off in different folders. I haven't commented enough however. 