### `v7.0`
Victoria 7.x rewrites focuses on Lavalink v4 support. Lavalink v4 introduces several changes which break Victoria's functionality on v6.x, to avoid codebase overhaul on user's end, breaking changes are minimal on Victoria' end.

#### `➕ Additions:`
- `ExceptionSeverity` for Lavalink exceptions
- Introduced `ISRC`, `SourceName`, `PluginInfo`, `Artwork` properties in `LavaTrack`
- Added `LavaNodeExtensions`, `LavaPlayerExtensions` for non-API methods.
- Added `GetLavalinkVersionAsync`, `GetLavalinkStatsAsync`, `UpdatePlayerAsync`, `UpdateSessionAsync`, `DestroyPlayerAsync` methods to `LavaNode`.

#### `❌ Removals:`
- `ArtworkResolver`, `LyricsResolver` have been moved to Victoria.Addons, this will be a separate package.
- Removed `Bands`, `TextChannel`, `VoiceChannel`, `IsConnected` properties from `LavaPlayer`.

#### `💀 Modifications:`
- `Vueue` is renamed to `LavaQueue`, this change my be reverted.
- `LavaPlayer` no longer contains method for controlling the player.
- `RoutePlanner` has been merged with `LavaNode`.


### `v6.0`
With 6.0 release, the project structure and internals have changed. The project targets .NET 5 and .NET 6 and includes an additional package, Microsoft.Extensions.Logging.Abstractions, to provide better logging support. Few of the changes were already introduced in v5.2 and above though moving onwards from v6.0, the project structure will remain the same more or less.

Several of v6 changes were ported to v5.2 to ease transitioning to v6.0, if something isn't mentioned in v6.0 changelog please refer to v5.2 as changes are likely documented there.


#### `✘ Removals:`
- `LavaNode` no longer contains `Log` event


#### `🪄 Modifications:`
- Node related items have been moved to `Node` directory which also includes `LavaNode`'s event args
- Player related items have been moved to `Player` directory which also includes `Decoder`, `Filters` and player related args
- Search and Route responses have been moved to `Responses/Search` and `Responses/Route`
- `LavaConfig` has been renamed to `NodeConfiguration`
- `NodeConfiguration` no longer contains WebSocket configuration
- `WebSocketConfiguration` contains websocket related settings
- `WebSocketClient` now contains appropriate event args
- `LyricsResolver` contains an additional method to search via artist and title for Genius and OVH
- `LavaNode`'s event args now contain a generic T with `LavaPlayer` constraint, if you're using your own LavaPlayer which inherits from `LavaPlayer, please provide that as parameter
- `LavaPlayer` methods only check if `PlayerState` is set to `PlayerState.None`


---

### `v5.2`
v5.2 can be considered an internal rewrite. The purpose is to prepare users for v6.0 whilst also keeping it close to < v5.1.

#### `✚ Additions:`
- Added internal properties in `LavaConfig` for ws/http endpoints
- Added `SearchType` instead of individual methods for each search provider
- Added `ReadAsJson<T>` to deserialize JSON stream to type T
- Added `LavaTrackPropertyConverter` to convert tracks property in `SearchResult`
- Added rest endpoints for track decoding in `TrackDecoder`
- Added `LongToTimeSpanConverter` for converter long values to TimeSpan
- Added `Enqueue(IEnumerable<T>)` for enqueuing collection of T's
- Added `PlayArgs` for Lavalink, Lavalink added additional `PlayAsync` arguments
- Added `VoiceState` and `IDictionary<ulong, VoiceState>` to keep track of `SocketVoiceStates` in `LavaNode`
- Added Lavalink's beta `Filters` and filter related methods


#### `✘ Removals:`
- Removed `HttpClient` from `LyricsResolver`, `ArtworkResolver`, `RoutePlanner` and `LavaNode`
- Removed `SearchResponseConverter` and `WebSocketResponseConverter`
- Removed `BaseWSResponse`
- Removed dupes of event args from websocket
- Removed `IVoiceState` and `SocketVoiceServer` properties from `LavaPlayer`

#### `🪄 Modifications:`
- Updated `LyricsResolver` to better parse Genius's HTML/JSON and reuse `HttpClient`
- Updated `ArtworkResolver` to use System.Text.Json instead of `Newtonsoft.Json`
- Updated `SearchAsync` from `LavaNode` to use `SearchType`
- Modified `RoutePlanner` to use `HttpClient` from `VictoriaExtensions`
- Renamed `PlaylistInfo` to `SearchPlaylist`
- Renamed `RestException` to `SearchException`
- Renamed `LoadStatus` to `SearchStatus`
- Modified `SkipAsync` in `LavaPlayer` to return the skipped track and the current track
- Moved route and search responses into their respective directories
- Moved project to target `netcoreapp3.1`
- Moved player payloads into their respective directory

---

### `v5.x`
Version 5.x is a mix of v4 and v3. v4 was mostly flawed mainly because it separated Lavalink's WebSocket and Rest into 2 different classes known as `LavaSocketClient`/`LavaShardClient` and `LavaRestClient`. Overall this update focuses on performance and easier code readability.

#### `✚ Additions:`
- Added `LavaNode` which represents a single Lavalink connection. From v4 -> v5: `LavaNode` is `LavaBaseClient` + `LavaRestClient`.
- Added exceptions. Instead of keeping everything silent like v4. v5 throws exception is something isn't set to make it easier to debug and etc.
- Added `PlayerState` in `LavaPlayer` which represents player current state e.g, `Playing`, `Paused`, `Stopped`, etc.
- Added event args for events. You will get a proper event object when an event is triggered instead of `Func<int, string, Task>`.
- Added `LavaNode#HasPlayer`.
- Added JsonConverter for `SearchResponse` and WebSocket events.

#### `✘ Removals:`
- Removed `LavaBaseClient`, `LavaSocketClient`, `LavaShardClient` and `LavaRestClient`.
- Removed Newtonsoft.Json.
- Removed `SocketHelper`.
- Removed `HttpHelper`.
- Removed `LyricsHelper`.
- Removed extensions related to fetching lyrics and thumbnails.

#### `🪄 Modifications:`

---

### `v4.x`
#### `✚ Additions:`
- Added `LavaBaseClient` that acts as a base class for `LavaSocketClient` and `LavaShardClient`. `LavaBaseClient` implements all the methods and features that are needed for socket and shard client.
- Added `LavaSocketClient` which supports `DiscordSocketClient`.
- Added `LavaShardClient` which supports `DiscordShardedClient`.
- Added `VictoriaExtensions`, exposes extension methods for `LavaTrack`.
- Added `netstandard2.0` as a TargetFramework along with `netcoreapp3.0`
- Added `IQueueObject` for `LavaQueue`. You can now use `Queue` in `LavaPlayer` for more than tracks.
- Added `event`keyword with `Func<T>`.
- Added `LavaRestClient` that handles all Lavalink REST features.
- VictoriaExtensions now contains a method for figuring out if next track should be played
- Added `LavaBaseClient#GetPlayer` method.
- Created an extensions method of `Func<LogMessage, Task>` and replaced all logging statements with the extension method.
- Added locks for `LavaQueue` methods.
- Re-added `LavaBaseClient#DisconnectAsync`.
~~- Added existing argument for ConnectAsync which tries to restart websocket connection if closed and updates player.~~
~~- Added `ShouldPreservePlayers` incase Lavalink dies.~~
- Added `PlayerState` struct to make JSON deserialization faster.
- Added documentation for Configuration properties.
- Added `LavaBaseClient#MoveChannelsAsync(IVoiceChannel)` to move voice channels.
- Added `UpdateTextChannel(ulong, ITextChannel)` that changes player's text channel.
- Added more configuration options such as: `AutoDisconnect`, `PreservePlayers`, `InactivityTimeout`.
- Added `Provider` property for `LavaTrack` object.

#### `✘ Removals:`
- Removed `LavaNode`, `LavaBaseClient` now acts as a `LavaNode`.
- Removed `Lavalink`, there is no purpose of `Lavalink`.
- Removed `LavaState`, no purpose.
- Removed `TrackInfo`.
- Removed redundant cast for `BufferSize`.
- Removed bloat from `StartAsync`.
- Removed `ShouldPreservePlayers` property from Configuration.
- Removed residue of `ShouldPresevePlayers` and all logic related to it.

#### `🪄 Modifications:`
- Fixed `HTTPHelper#WithCustomHeaders` existing header exception.
- Skip method now replaces tracks and returns the old track.
- `LavaPlayer#Dispose` properly disposes and destroys player.
- `LavaQueue#TryDequeue` first checks if there are any elements.
- Modified `LavaBaseClient#GetTracksAsync` method so it properly builds `SearchResult`.
- Changed namespace for Entities.XXX to Entities.
- Fixed AccessViolation/StackOverFlowExceptions.
- Fixed track sting being null.
- Fixed `guildId` being `ulong`.
- Changed CTOR of `LavaRestClient`. All args are now required.
- Fixed configuration related bug
- Set `CurrentVolume` to 100 in `LavaPlayer` CTOR.
- Moved `SocketVoiceState` from `LavaBaseClient` to `LavaPlayer`.
- FinishedEvent now sets `IsPlaying` to false.
- Fixed reconnect attempts bug in `SocketHelper`.
- Moved classes to Responses folder.
- Specified default values for Configuration properties.
- Changed `LavaRestClient#TracksRequestAsync` to `LavaRestClient#SearchTracksAsync`.
- Changed setter modifier of VoiceChannel and TextChannel to internal.
- `LavaShardClient` and `LavaSocketClient` now check `PreservePlayers` before clearing up players in disconnect event.
- Made configuration field protected.
- `OnUserVoiceStateUpdated` now handles auto disconnecting if there are no users in voice channel.
- Made it sweeter (using `??=` to fix configuration issue, see #35).