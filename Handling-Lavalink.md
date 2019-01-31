`Lavalink.cs` is the main guy that handles all the connections AKA LavaNodes. Start by adding Lavalink to your DI (Dependency Injection) and if you aren't using DI then make a static field or property in your program.

```cs
// DI
var services  = new ServiceCollection()
    .AddSingleton<Lavalink>()
    .BuildServiceProvider();
```

```cs
// A global instance.
public static Lavalink Lavalink => new Lavalink();
```


> ❗ There should only be a single instance of Lavalink throughout your whole program. I'll be using DI throughout this example but it isn't different from having a static property.

### `📝 Logging`
For some reason I decided to make LogSeverity part of Configuration which is passed in `Lavalink#AddNodeAsync` so LogSeverity is not global but varies from node to node. Good, eh?

Anyways, you should hook to `Lavalink#Log` and keep an eye on log messages.

```cs
public sealed class Foo {

    private readonly Lavalink _lavalink;
    
    // CTOR injection
    public Foo(Lavalink lavalink) {
        _lavalink = lavalink;
        lavalink.Log += OnLog;
    }
    
    // Configure logging
    private Task OnLog(LogMessage log) {
        Console.WriteLine($"{log}");
        return Task.CompletedTask;
    }
}
```

Often times you will see the same exceptions happening twice in Victoria, that's because Victoria forwards exceptions throw by Discord.NET. You can change that in your custom configuration file by specifying different value for LogSeverity.

```cs
var optionalConfig = new Configuration { 
        LogSeverity = LogSeverity.Info; // By default it's set to Info.
    };
```

### `🛠️ Managing Nodes`
Nodes are where the fun begins. LavaNodeshould be added in Ready event. Why? Because that's when DIscord client is done populating everything.
Lavalink exposes 4 methods for managing LavaNode's.

- AddNodeAsync
- RemoveNodeAsync
- MoveNodeAsync
- GetNode

**`AddNodeAsync`** should be the method in your Ready event. But it varies just a little for DiscordSocketClient and DiscordShardedClient.

```cs
// Implementation for DiscordSocketClient's ready event.

private async Task OnReady {
    var node = await _lavalink.AddNodeAsync(myDiscordSocketClient, 
        OptionalConfiguration);
}
```

```cs
// Implementation for DiscordShardedClient's ready event.

private async Task OnShardReady(DiscordSocketClient client) {
    var node = await _lavalink.AddNodeAsync(client, OptionalConfiguration);
}
```

**`RemoveNodeAsync`** removes an existing LavaNode and returns a bool based on if the LavaNode was removed or not. Keep in mind that it will stop all LavaPlayer's.


**`MoveNodeAsync`** is experimental. Purpose is to change Lavalink servers. It aims  to preserve LavaNode's state while you change Lavalink servers or have to change anything in Configuration. Chances are it won't work since Victoria doesn't handle Lavalink resume. Blame it on  [dotnet/corefx#34398](https://github.com/dotnet/corefx/issues/34398).

**`GetNode`** returns a existing LavaNode or a default LavaNode AKA null node if it doesn't exist.