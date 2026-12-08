# fredFM Bot

An experimental music bot using `discord.js/voice` and `soundcloud.ts`, streaming **fredFM** radio in Fred Again’s Discord community.

## Setup

Environment variables are specified in [.env.example](.env.example).

```sh
pnpm run build
```

```sh
pnpm run start
```

### Docker

A Docker image can be built from `Dockerfile`.

```sh
docker build -t fredfm .
```

```sh
docker run --env-file .env fredfm
```
