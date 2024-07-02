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