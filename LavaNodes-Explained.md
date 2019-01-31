In Managing Nodes section we saw that when adding a node, it returns us a node:

```cs
private async Task OnReady {
    var node = await _lavalink.AddNodeAsync(myDiscordSocketClient, 
        OptionalConfiguration);
}
```

Depending on how your bot is structured, you can pass that node to your audio service or handler or just discard it and handle it in your module.

#### `AudioService Example:`

```cs

private async Task OnReady {
    var node = await _lavalink.AddNodeAsync(myDiscordSocketClient, 
        OptionalConfiguration);

    // Get AudioService from DI.
    _audioService.Initialize(node);
}

```

#### `Module Example:`

```cs

public sealed class AudioModule : ModuleBase {
    
    private LavaNode node;
    private LavaPlayer player;
    private readonly Lavalink _lavalink;

    public AudioModule(Lavalink lavalink)
       => _lavalink = lavalink;

    protected override void BeforeExecute(CommandInfo command)
    {
        node = _lavalink.DefaultNode;
        player = _node.GetPlayer(Context.Guild.Id);
        base.BeforeExecute(command);
     }

}
```

> ❗ Both functionalities are either or kind of way. You shouldn't structure your AudioModule that way if you're using an AudioService. The whole point of AudioService is to move all the command related stuff to service.

> 👀 I'll be using AudioService path.

Once you've your node passed in AudioService you're free to build more methods such as `JoinOrPlayAsync` that checks whether the bot is already connected and should play music or needs to connect before playing music. One thing that I'll focus on is auto play.

Auto play is handled in `OnFinished` event which is part of `LavaNode`.