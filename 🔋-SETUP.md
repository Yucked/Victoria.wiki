## `🌋 LAVALINK SETUP`

- Before you get to programming you need to download Lavalink server. You can either download it from the [RELEASE](https://github.com/Frederikam/Lavalink/releases) tab.

- Now move on to downloading `application.yml` which can be downloaded from [here](https://github.com/Frederikam/Lavalink/blob/master/LavalinkServer/application.yml.example) or if you're lazy it's below v.
```yaml
server: # REST and WS server
  port: 2333
  address: 0.0.0.0
lavalink:
  server:
    password: "youshallnotpass"
    sources:
      youtube: true
      bandcamp: true
      soundcloud: true
      twitch: true
      vimeo: true
      mixer: true
      http: true
      local: false
    bufferDurationMs: 400
    youtubePlaylistLoadLimit: 6 # Number of pages at 100 each
    youtubeSearchEnabled: true
    soundcloudSearchEnabled: true
    gc-warnings: true
    #ratelimit:
      #ipBlocks: ["1.0.0.0/8", "..."] # list of ip blocks
      #excludedIps: ["...", "..."] # ips which should be explicit excluded from usage by lavalink
      #strategy: "RotateOnBan" # RotateOnBan | LoadBalance | NanoSwitch | RotatingNanoSwitch
      #searchTriggersFail: true # Whether a search 429 should trigger marking the ip as failing

metrics:
  prometheus:
    enabled: false
    endpoint: /metrics

sentry:
  dsn: ""
#  tags:
#    some_key: some_value
#    another_key: another_value

logging:
  file:
    max-history: 30
    max-size: 1GB
  path: ./logs/

  level:
    root: INFO
    lavalink: INFO
```

Copy and paste the above into a new file and name it as `application.yml` and put it in the same directory as Lavalink.

> ⚠️ It is recommended to put Lavalink and application.yml in the same directory. You'd be better off creating a new folder called Lavalink server and place everything in it.

Now that you've the basics it's time to startup the server. Open a command prompt in the same directory as Lavalink (SHIFT + Right Click -> Open Powershell here / Open Command Prompt here) and type in `java -jar lavalink.jar`. This should start up Lavalink.