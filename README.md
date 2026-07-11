# ma-agent

Binary distribution point for the miniargus agent — the process you run on
a host to collect metrics, tail logs, and receive spans/events from a
miniargus SDK.

**This repo has no source code.** miniargus's agent source is closed
(built from a private repo); what lands here is compiled release
binaries, published automatically by CI whenever a new agent version
ships. If you're looking for the agent's source or want to build it
yourself, you don't have access to that repo — talk to whoever manages
your miniargus deployment.

## Install

```sh
curl -fsSL https://get.miniargus.com | bash -s -- \
  --api-key <your-tenant-api-key> \
  --endpoint <your-deployment's-ingest-endpoint>
```

This downloads the right binary for your OS/architecture from this repo's
[Releases](../../releases), verifies its checksum, installs it, and (on
systemd hosts) registers and starts it as a service. See your miniargus
deployment's setup documentation for the exact installer URL and how to
get an `api_key`.

## Supported platforms

Each release publishes a checksummed tarball per platform:

| OS | Architecture |
|---|---|
| Linux | amd64, arm64 |
| macOS | amd64, arm64 |

Binaries are fully static (`CGO_ENABLED=0`) — no dependency on the host's
glibc version, works unmodified on any Linux distro including musl-based
ones (e.g. Alpine).

## Verifying a release

Every tarball ships alongside a `.sha256` file:

```sh
curl -fsSLO https://github.com/Digital-Garden-LLC/ma-agent/releases/download/<version>/miniargus-agent-linux-amd64.tar.gz
curl -fsSLO https://github.com/Digital-Garden-LLC/ma-agent/releases/download/<version>/miniargus-agent-linux-amd64.tar.gz.sha256
sha256sum -c miniargus-agent-linux-amd64.tar.gz.sha256
```

## License

The agent binary is proprietary, distributed under a limited license to
install and run it in connection with an active miniargus subscription —
not open source, unlike the `ma-go`/`ma-php` SDKs. See [LICENSE](LICENSE).

**[LICENSE](LICENSE) is currently a draft awaiting legal review** —
placeholder terms, not yet binding.
