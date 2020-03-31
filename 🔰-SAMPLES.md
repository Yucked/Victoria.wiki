> **Once you've Lavalink set-up and running it's time to connect your bot to it. Make sure you've the basic structure of your bot such as command handler hooked up and can login etc since I won't be covering it in this guide.**

## `Victoria v4 Sample`

- Download and install Victoria v4 from Nuget.
- Once installed we will have to register either `LavaSocketClient` or `LavaShardClient` based on what kind of `BaseSocketClient` you're using. If you're using `DiscordSocketClient` then you'll need to register `LavaSocketClient` in your DI. You will also need to add `LavaRestClient` to your DI for interacting with Lavalink's rest endpoint.

```cs
...
.AddSingleton<LavaRestClient>()
.AddSingleton<LavaSocketClient>()
.BuildServiceProvider();
```

- Once registered you'll need to call `LavaSocketClient#StartAsync` in your `DiscordSocketClient#Ready` event.
```cs

private readonly LavaSocketClient _lavaClient;
private readonly DiscordSocketClient _socketClient;

public MyEventService(LavaSocketClient lavaSocketClient, DiscordSocketClient socketClient){
_lavaClient = lavaSocketClient;
_socketClient = socketClient;

socketClient.Ready += OnReady;
}

...

private async Task OnReady(){
await _lavaClient.StartAsync(_socketClient);

// StartAsync also takes an optional Configuration if none is passed then 
// it will use the default settings specified in application.yml.
}
```

On your Lavalink server you will see that a connection has been opened. So, HOW DO I PLAY MUSIC PLS???
From here on, you can get `LavaRestClient` and `LavaSocketClient` from your DI in your Music service and connect to a voice channel using `LavaSocketClient#ConnectAsync(IVoiceChannel)`. This method returns a `LavaPlayer` that you can use to Play, Stop, Pause, etc. 

Feel free to read the method's documentation. For getting tracks you can use `LavaRestClient#SearchYouTubeAsync` or `SearchSoundCloudAsync` or `SearchTracksAsync` with Urls etc.

#### `Victoria v4 Examples`

Simple Bot Example: https://github.com/DraxCodes/StreamMusicBot
* Commands: [Music.cs](https://github.com/DraxCodes/StreamMusicBot/blob/master/StreamMusicBot/Modules/Music.cs)
* Music Service: [MusicService.cs](https://github.com/DraxCodes/StreamMusicBot/blob/master/StreamMusicBot/Services/MusicService.cs)


## `Victoria v5 Getting Started`
Compared to v4, you will have to add `LavaConfig` and `LavaNode` to your `ServiceCollection`.

```cs
...
.AddSingleton<LavaConfig>()
.AddSingleton<LavaNode>()
.BuildServiceProvider();
```

Then wherever you manage your events for Discord.NET or command handling, get `LavaNode` from DI via CTOR injection and connect to Lavalink in your Discord.NET `Ready` event.

```cs
private readonly LavaNode _lavaNode;

public MyEventService(LavaNode lavaNode, DiscordSocketClient socketClient) {
 _lavaNode = lavaNode;
 socketClient.Ready += OnReadyAsync;
}

...
public async Task OnReadyAsync() => _lavaNode.ConnectAsync();

/// Handling track end event for auto play.
private async Task OnTrackEndedAsync(TrackEndEventArgs args) {
 if (!args.Reason.ShouldPlayNext())
  return;

 if (!args.Player.Queue.TryDequeue(out var track))
  {
    await args.Player.TextChannel.SendMessageAsync("No more tracks to play.");
    return;
  }

 await args.Player.PlayAsync(track);
 await args.Player.TextChannel.SendMessageAsync($ "Now playing: {track.Title}");
}
```

That's all you need to connect to Lavalink server. How do you play music? Similar to v4, you have `LavaPlayer` that contains all that methods for handling music. In your `MusicService` or `MusicModule` you can get `LavaNode` from DI and start connecting to voice channel and building commands.

This is what a sample music module will look like:

```cs
using System.Linq;
using System.Threading.Tasks;
using Discord.Commands;
using Victoria;
using Victoria.Enums;

namespace MyBot.Modules
{
    public sealed class LavalinkModule : ModuleBase<SocketCommandContext>
    {
        private readonly LavaNode _lavaNode;

        public LavalinkModule(LavaNode lavaNode)
        {
            _lavaNode = lavaNode;
        }

        [Command("Join")]
        public async Task JoinAsync()
        {
            await _lavaNode.JoinAsync(Context.User.VoiceChannel, Context.Channel);
            await ReplyAsync($"Joined {Context.User.VoiceChannel} channel!");
        }

        [Command("Leave")]
        public async Task LeaveAsync()
        {
            await _lavaNode.LeaveAsync(Context.User.VoiceChannel);
            await ReplyAsync($"Left {Context.User.VoiceChannel} channel!");
        }

        [Command("Move")]
        public async Task MoveAsync()
        {
            await _lavaNode.MoveAsync(Context.User.VoiceChannel);
            var player = _lavaNode.GetPlayer(Context.Guild)
            await ReplyAsync($"Moved from {player.VoiceChannel} to {Context.User.VoiceChannel}!");
        }

        [Command("Play")]
        public async Task PlayAsync([Remainder] string query)
        {
            var search = await _lavaNode.SearchYouTubeAsync(query);
            var track = search.Tracks.FirstOrDefault();

            var player = _lavaNode.HasPlayer(Context.Guild)
                ? _lavaNode.GetPlayer(Context.Guild)
                : await _lavaNode.JoinAsync(Context.User.VoiceChannel, Context.Channel);

            if (player.PlayerState == PlayerState.Playing)
            {
                player.Queue.Enqueue(track);
                await ReplyAsync($"Enqeued {track.Title}.");
            }
            else
            {
                await player.PlayAsync(track);
                await ReplyAsync($"Playing {track.Title}.");
            }
        }
    }
}
```

#### `Victoria v5 Example`

Example: https://github.com/DraxCodes/Party-Bot
- Commands: [AudioModule.cs](https://github.com/DraxCodes/Party-Bot/blob/master/PartyBot/Modules/AudioModule.cs)
- Service: [AudioService.cs](https://github.com/DraxCodes/Party-Bot/blob/master/PartyBot/Services/LavaLinkAudio.cs)