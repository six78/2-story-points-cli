![ci](https://github.com/six78/2-story-points-cli/actions/workflows/ci.yml/badge.svg)

# Lock, Stock and Two Story Points

Decentralized. Poker planning. In terminal.

<!-- 765px = 3/8 of 2040 (width of the original gif) for better rendering -->
<p align="left">
  <img width="750" src="docs/demo.gif">
</p>

[//]: # (Fancy a web version? -> https://six78.github.io/2-story-points )

## Description

- This is a CLI app for poker planning
- We use [Waku](https://waku.org) for decentralized players communication
- Messages are end-to-end encrypted, the key is shared elsewhere as part of the room id

## Install

Take the archive for your system from the [latest release](https://github.com/six78/2-story-points-cli/releases/latest)
(macOS and Linux, arm64 and x86_64), unpack it and run `./2sp`.

## Build it yourself

You need Go 1.21 or newer and `mockgen`, with `$(go env GOPATH)/bin` on your `PATH`:

```shell
go install go.uber.org/mock/mockgen@latest
```

Then:

 ```shell
 git clone https://github.com/six78/2-story-points-cli.git
 cd 2-story-points-cli
 make build
 ./2sp
 ```
 
Or just run the code with a shadow build:

```shell
make run
```

Now share your room id with friends and start estimating your issues!

## Protocol

Description of the protocol can be found [here](docs/PROTOCOL.md).

## License

[Apache 2.0](LICENSE)
