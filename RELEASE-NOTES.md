## `v4.0-Alpha`

#### `Additions:`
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

### `Removals:`
- Removed `LavaNode`, `LavaBaseClient` now acts as a `LavaNode`.
- Removed `Lavalink`, there is no purpose of `Lavalink`.
- Removed `LavaState`, no purpose.
- Removed `TrackInfo`.

### `Modifications:`
- Fixed `HTTPHelper#WithCustomHeaders` existing header exception.
- Skip method now replaces tracks and returns the old track.
- `LavaPlayer#Dispose` properly disposes and destroys player.
- `LavaQueue#TryDequeue` first checks if there are any elements.
- Modified `LavaBaseClient#GetTracksAsync` method so it properly builds `SearchResult`.
- Changed namespace for Entities.XXX to Entities.
- Fixed AccessViolation/StackOverFlowExceptions.
- Fixed track sting being null.
- Fixed guildId being ulong.
- Changed CTOR of `LavaRestClient`. All args are now required.

## `v3.0`




## `v2.0`