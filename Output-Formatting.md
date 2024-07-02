Marble allows developers to redesign the output. When constructing a `MarbleGame` object, simply listen to the `MarbleGame.GameStepped` event and `MarbleGame.GameEnded` event.

The repository provides a built-in implementation named `MarbleGameView`. It is only accessible through `Program.cs`.


# Exemplar Code
```csharp
MarbleGame marble = new(teams);
marble.GameStepped += OnGameStepped;
marble.GameEnded += OnGameEnded;
matrble.Run();

private void OnGameStepped(object? sender, MarbleGameChangedEventArgs e)
{
    Console.WriteLine($"Remaining marbles: {e.TotalPopulation}");
}

private void OnGameEnded(object? sender, MarbleGameChangedEventArgs e)
{
    Console.WriteLine($"Game ended at iteration #{e.Iteration}");
}

```


# MarbleGameChangedEvent

You receive a `MarbleGameChangedEvent` after a round has happened (namely the game script has attempted to change the population through the exposed [[API methods|Game-Script#api-listing]]). Each carries the following information:

- **IsGameOver**
  - Whether all teams have died (i.e. all have 0 population)

- **Iteration**
  - Number of rounds since the beginning

- **Teams**
  - An `IReadOnlyCollection<Team>` where you can calculate the total population in the current/previous round, retrieve team names and colors for output

- **TotalPopulation**
  - A shortcut representing how many marbles are remaining in total.