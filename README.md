# Oh-My-CPA for TerraMaster TOS 7

Oh-My-CPA is a modern self-hosted web console for CLIProxyAPI v8+ providing provider and OAuth management, live routing, request analytics, model pricing and MCP observability.

TOS 7 App Center package (Docker, x86_64 and aarch64) of [Oh-My-CPA](https://github.com/WizisCool/oh-my-cpa), published by Venel.

- Help and privacy policy (config.ini help link): https://v3nel.github.io/tos-oh-my-cpa/
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Web interface after install: http://<NAS-IP>:18092

## Features

- Web dashboard for managing CLIProxyAPI v8+ providers, OAuth sessions and live routing rules
- Local SQLite request analytics, token usage tracking and model cost estimates
- MCP observability and health status monitoring (/api/healthz)
- Hardened non-root container (UID 10001:10001) with auto-generated 0600 secrets and no Docker socket updater

## How to use

1. Open http://:18092/ to access the Oh-My-CPA web console.
2. Sign in using the CPA management key stored in /Volume1/DockerAppData/oh-my-cpa/data/.secrets/cpa_management_key (or set your own CPA management key and OMCPA_CPA_BASE_URL to connect an existing CLIProxyAPI server).
3. All usage history, routing metadata and generated keys are stored locally in /Volume1/DockerAppData/oh-my-cpa/data.
4. The Docker-socket self-updater is disabled by design for NAS security; update via the TerraMaster App Center.

## Package details

| Item | Value |
|---|---|
| App ID | oh-my-cpa |
| Package version | 0.5.6 |
| Image | wiziscool/oh-my-cpa:0.5.6 (Docker Hub) |
| Multi-arch index digest | sha256:b02c5c1aa5dfbd439322d1e7b79bb6da5bfeabef7847c028edd8bdba260c1045 |
| x86_64 digest | sha256:883f17e3f7e506e848905ec4720006a9927d9522993f71fc5498c713df49421e |
| aarch64 digest | sha256:bd14ccecaef8e9dc1930b5deb487de3522449149300ff6e5916c2bd1ddb775bc |
| User | 10001:10001 (non-root) |

Ports (NAS → container):

| NAS | Container | Use |
|---|---|---|
| 18092 | 8080 | web interface (http) |

Data folders:

| NAS | Container | Content |
|---|---|---|
| `DockerAppData/oh-my-cpa/data` | `/data` | SQLite usage database, configuration and generated secrets (.secrets/) |

Archives (dist/):

~~~
5937329569c46f5fb0eb93e4956cfc75dba0437a09127f8c6355be4da2670310  oh-my-cpa_x86_64.tar.gz
e10e1d4ac89fc0f63eff8076c83a9b3d36521fdf3feda4bbf6531ff848113d0d  oh-my-cpa_aarch64.tar.gz
~~~

## Build and test

~~~sh
make build   # regenerate package/ and dist/ from tos7-spec.json + image-lock.json
make test    # static checks, official TOSAppSelfTestingTool, live Docker smoke test
~~~

No timezone is set: the containers use the NAS timezone. No root, no privileged mode, no host network, no reserved TOS port.

## License

Packaging files: MIT, see [LICENSE](LICENSE). Oh-My-CPA itself: MIT, see [NOTICE](NOTICE).
