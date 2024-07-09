This article refers to the `.json` configuration file. This file controls most options and also the teams present in games.

### Options

- **DelayBetweenRounds**
  - Controls how long the game pauses after a round.
  - Value in milliseconds.
  - If 0, don't wait before proceeding.
  - If negative, pause until user presses <kbd>ENTER</kbd>.

- **DisplayPercentage**
  - Controls whether the team population is showed as a percentage.
  - If true, `DisplayZero` is ignored

- **DisplayZero**
  - Controls whether zeroes are shown for dead teams (0 population).
  - Ignored if `DisplayPercentage` is true.

- **DeathIfFewer**
  - If a team has a population lower than this number, the entire team dies.

- **ScriptPath**
  - Path to a `.lua` script that runs the game rounds. See [[Game Script]].

### Teams
This section is an array literal. Each entry represents a team and has the following options:

- **Name**
  - Usage is up to the view implementation. `MarbleGameView` shows this value if the team wins.

- **Color**
  - Usage is up to the view implementation. `MarbleGameView` uses this color whenever the team is mentioned.
  - Must be one of the [ConsoleColor](https://learn.microsoft.com/en-us/dotnet/api/system.consolecolor?view=net-8.0) enum values.

- **Population**
  - The starting population of the team.
