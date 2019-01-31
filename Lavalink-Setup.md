In order to use Lavalink you need the latest version of Java SDK. Grab the latest version [Java SE (11)](https://www.oracle.com/technetwork/java/javase/downloads/index.html). Once installed run `java --version` in a command prompt and you should get something similar below:

![](https://i.imgur.com/OyX0rcT.png)

Next, you need to download the latest version of Lavalink. You can download the binary from [here](https://ci.fredboat.com/viewLog.html?buildId=lastSuccessful&buildTypeId=Lavalink_Build&tab=artifacts&guest=1). Create a new file named `application.yml` (in Lavalink's directory) with the following configuration:

```yaml
server: # REST and WS server
  port: 2333
  address: 0.0.0.0
spring:
  main:
    banner-mode: log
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
      local: false # Set to true to play local files
    bufferDurationMs: 400
    youtubePlaylistLoadLimit: 6 # Number of pages at 100 each
    gc-warnings: true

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

> ❗ If `server` and `port` are changed in `application.yml` please make sure to also specify that change when adding a node.