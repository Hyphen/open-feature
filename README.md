# Hyphen OpenFeature Providers

[OpenFeature](https://openfeature.dev) providers for Hyphen Toggle, all in one repository.
Each provider sits in its own directory with its own build and tests. All providers have the same version. The published package names are the same as before the providers moved here.

## Providers

| Language | Directory | Package | Install |
|---|---|---|---|
| .NET | [`dotnet/`](dotnet) | `Hyphen.OpenFeature.Provider` (NuGet) | `dotnet add package Hyphen.OpenFeature.Provider` |
| Go | [`go/`](go) | [`github.com/hyphen/open-feature/go`](https://pkg.go.dev/github.com/hyphen/open-feature/go) | `go get github.com/hyphen/open-feature/go` |
| JavaScript (server) | [`javascript/server/`](javascript/server) | [![npm](https://img.shields.io/npm/v/@hyphen/openfeature-server-provider)](https://www.npmjs.com/package/@hyphen/openfeature-server-provider) | `npm install @hyphen/openfeature-server-provider` |
| JavaScript (web) | [`javascript/web/`](javascript/web) | [![npm](https://img.shields.io/npm/v/@hyphen/openfeature-web-provider)](https://www.npmjs.com/package/@hyphen/openfeature-web-provider) | `npm install @hyphen/openfeature-web-provider` |
| Python | [`python/`](python) | [![PyPI](https://img.shields.io/pypi/v/hyphen-openfeature-provider)](https://pypi.org/project/hyphen-openfeature-provider/) | `pip install hyphen-openfeature-provider` |
| Java | [`java/`](java) | Planned | — |

See each directory's README for setup, configuration and usage.

## Where the providers came from

The providers used to live in separate repositories. They were moved here with their full commit history:

| Previous repository | New location |
|---|---|
| [Hyphen/openfeature-provider-dotnet](https://github.com/Hyphen/openfeature-provider-dotnet) | [`dotnet/`](dotnet) |
| [Hyphen/openfeature-provider-go](https://github.com/Hyphen/openfeature-provider-go) | [`go/`](go) |
| [Hyphen/openfeature-provider-java](https://github.com/Hyphen/openfeature-provider-java) | [`java/`](java) |
| [Hyphen/openfeature-provider-javascript-server](https://github.com/Hyphen/openfeature-provider-javascript-server) | [`javascript/server/`](javascript/server) |
| [Hyphen/openfeature-provider-javascript-web](https://github.com/Hyphen/openfeature-provider-javascript-web) | [`javascript/web/`](javascript/web) |
| [Hyphen/openfeature-provider-python](https://github.com/Hyphen/openfeature-provider-python) | [`python/`](python) |

> **Go users:** the module path changed from `github.com/hyphen/openfeature-provider-go` to `github.com/hyphen/open-feature/go`. Update your imports (for example `github.com/hyphen/open-feature/go/pkg/toggle`) when you upgrade.

## Releases

All packages have the same version. A maintainer sets the version by hand. Each package has its own release workflow:

1. A maintainer sets the version `X.Y.Z` in the package files and merges that change into `main`.
2. The maintainer publishes a [GitHub release](https://github.com/Hyphen/open-feature/releases) with the tag `vX.Y.Z`, for example `v1.2.0`. The two npm workflows then start.
3. The maintainer starts the .NET, Go, and Python release workflows manually with the tag `vX.Y.Z`.

| Package | Workflow | Start | Published to |
|---|---|---|---|
| .NET | `dotnet-release.yaml` | manual | NuGet |
| Go | `go-release.yaml` | manual | tag `go/vX.Y.Z` (Go module proxy) |
| JavaScript (server) | `javascript-server-release.yaml` | GitHub release, or manual | npm (staged) |
| JavaScript (web) | `javascript-web-release.yaml` | GitHub release, or manual | npm (staged) |
| Python | `python-release.yaml` | manual | PyPI |

Each workflow makes sure that its package file has the version of the tag. Then it runs the checks of the package and publishes it. npm holds a staged version until a maintainer approves it. The publish jobs use trusted publishing (OpenID Connect), not registry tokens. See [CONTRIBUTING.md](CONTRIBUTING.md#releases) for the full procedure, the registry setup, and the GitHub secrets.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
