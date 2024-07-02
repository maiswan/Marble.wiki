This article refers to the Lua script (named `.lua` by default). This filename can be changed through the `ScriptPath` key in the JSON configuration file.

This Lua script (aka _game script_) is responsible for controlling how the game progresses and terminates.

# Exemplar Scripts

### Single-line
This is a single-lined script with one instruction: multiply each team's population with a factor between 0.5 and 1.

```lua
MarbleGame:Multiply(0.5, 1)
```


### Indefinite Loop
This script uses Lua's `while` function to construct an _infinite_ loop. Despite being indeterminate in Lua, Marble automatically terminates the script when all teams die (i.e. they all have zero population).

```lua
while true do
    MarbleGame:Multiply(0.5, 1)
end
```

# API Listing

Marble uses [NLua](https://www.github.com/NLua/NLua) to provide a sandboxed environment to run the game script. It is wise to always verify the script content before running. The sandbox **may not be perfect**.

Marble exposes the `Marble` object to the game script, allowing it to interact with the game. The exposed methods and properties are as follows.

### Properties

- **DeathIfFewer**
    - Refer to [[general options|General-Options#options]]

- **TotalPopulation**
    - Total population of all teams
    - Readonly

- **TeamsAlive**
    - Number of teams having a >0 population
    - Readonly

- **Teams**
    - Refer to [[general options|General-Options#teams]]
    - Readonly

### Methods
Upon executing any of the following methods, either `MarbleGame.GameStepped` or `MarbleGame.GameEnded` will fire.

- **Multiply(double min, double max)**
    - Multiply each team's population by [`min`, `max`]

- **Add(int min, int max)**
    - Add each team's population by [`min`, `max`]

- **Set(int teamIndex, int population)**
    - Set team numbered `teamIndex`'s population to `population`

