# Centrifugo for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Centrifugo](https://github.com/centrifugal/centrifugo)
— a real-time messaging server with
WebSocket/SSE clients, an HTTP publish API
and an admin web UI — for TerraMaster NAS
devices running TOS 7.0+.

Single container with no external database;
history and presence are kept in memory only
and are lost on restart. The admin password,
API key and JWT key are generated on first
start and saved in the app data folder; your
backend issues JWTs and publishes messages.
Any web origin may connect with a valid JWT.
Packaged from the official Docker Hub image,
`centrifugo/centrifugo:v6.10.5`
(amd64 + arm64).

## License

Centrifugo is released under the
**Apache-2.0** license; see
`upstream-LICENSE.txt`.

## First run

WARNING: the web interface is plain HTTP/ws,
so use it only on a trusted LAN and never
expose it to the internet; HTTPS sites need
wss. The first download is about 31 MB.

## Package contents

The submitted package
(`centrifugo-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`centrifugo-fe2131art.lang` and
`centrifugo-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
