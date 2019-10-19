> **Once you've Lavalink set-up and running it's time to connect your bot to it. Make sure you've the basic structure of your bot such as command handler hooked up and can login etc since I won't be covering it in this guide.**

## `Victoria v3 Example`

Example: https://github.com/DraxCodes/Party-Bot
- Commands: [AudioModule.cs](https://github.com/DraxCodes/Party-Bot/blob/master/PartyBot/Modules/AudioModule.cs)
- Service: [AudioService.cs](https://github.com/DraxCodes/Party-Bot/blob/master/PartyBot/Services/AudioService.cs)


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