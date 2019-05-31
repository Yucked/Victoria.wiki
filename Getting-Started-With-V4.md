Please read the [Release Notes](https://github.com/Yucked/Victoria/wiki/RELEASE-NOTES#v4x) before getting started.

### `Setup:`

- Add Victoria package from nuget to your project.
- In your `ServiceCollection` and depending on the Discord client you are using i.e `DiscordSocketClient` or `DiscordShardedClient`, add `LavaSocketClient` or `LavaShardedClient`. `LavaRestClient` should also be added to `ServiceCollection` since it is used for making rest requests and fetching tracks.
- In your client's `Ready` event, call `LavaBaseClient#StartAsync`. Please don't actually call `LavaBaseClient`, you should be using the appropriate Lava client that you added in `ServiceCollection`.
- `LavaBaseCLient` exposes several events that you can use especially `TrackFinished` event that is required for automatically playing the next song.
-