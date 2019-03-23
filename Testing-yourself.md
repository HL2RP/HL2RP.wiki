# Via Docker

## Removing existing containers

(Separated from rest of sections to avoid copy-paste disaster)

```
docker stop hl2rp-runtime
docker rm -f hl2rp-runtime
```

## Pulling and running the official image
```
docker pull adrianilloo/hl2rp-runtime:dev
docker run -it --privileged -p 22:22 -p 27015-27030:27015-27030 -p 27015-27030:27015-27030/udp --name hl2rp-runtime adrianilloo/hl2rp-runtime:dev
```

## Available commands
`create-hl2rp-dedicated-projects` -> Create projects targetting the `mod_hl2rp` server folder (develop)

`create-hl2rp-dedicated-pub-projects` -> Create projects targetting the `hl2rp` server folder (publish)

`compile-hl2rp-dedicated-debug` -> Compile `CFG=release` projects initially generated via one of `create-*` commands above

`compile-hl2rp-dedicated-release` -> Compile `CFG=debug` projects initially generated via one of `create-*` commands above

`deploy-hl2rp-server-debug` -> Deploy `CFG=debug` binaries targetting the `mod_hl2rp` server folder (develop)


`deploy-hl2rp-server-release` -> Deploy `CFG=release` targetting the `mod_hl2rp` server folder (develop)

`deploy-hl2rp-pub-server-debug` -> Deploy `CFG=debug` targetting the `hl2rp` server folder (publish)

`deploy-hl2rp-pub-server-release` -> Deploy `CFG=release` targetting the `hl2rp` server folder (publish)

`deploy-hl2dm-rp-server-debug` -> Deploy `CFG=debug` targetting the `hl2mp` server folder (publish)

`deploy-hl2dm-rp-server-release` -> Deploy `CFG=release` targetting the `hl2mp` server folder (publish)
