### UI
* our ui draws the game, as it should 

### Agent
* this is the core, the agent has it own thread and chooses with "group" of pokemons to target, in case there is multiple agents, unless its vastly better for the Agent to "steal" the target he would target another group
* in case the agent has no group he would simply navigate to node 0 of the graph

### Pokemons
* this is the target of the Agent we need to collect as many of them as possible

### PokaGroup
* this class combines all Pokemons that are on the same edge into one, and connects other groups to one another if one start at the end of the other,
* our agent then can navigate towards the "end" of the group eating every pokemon in one long trip, but with least "wasted" moves.

### how to use
* well i doubt you can, as this part is getting all the information from the server, and then choosing what to do next based on server updates,
unless you have access to that server or willing to heavily modify the code, unfortunately you can't, but feel free too,
all you need to do is Run the Ex2.java file, 
* part 1 might be used much easier