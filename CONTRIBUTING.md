# Contributing

Thank you for your interest in contributing to the Hyphen OpenFeature providers! This repository holds every provider, one per directory:

| Directory | Language | Tooling | Package guide |
|---|---|---|---|
| `dotnet/` | .NET 8 | `dotnet` CLI | [dotnet/README.md](dotnet/README.md) |
| `go/` | Go | `go` toolchain | [go/CONTRIBUTING.md](go/CONTRIBUTING.md) |
| `java/` | Java | — (not implemented yet) | [java/README.md](java/README.md) |
| `javascript/server/` | TypeScript (Node.js) | npm | [javascript/server/CONTRIBUTING.md](javascript/server/CONTRIBUTING.md) |
| `javascript/web/` | TypeScript (browser) | npm | [javascript/web/CONTRIBUTING.md](javascript/web/CONTRIBUTING.md) |
| `python/` | Python | Poetry | [python/CONTRIBUTING.md](python/CONTRIBUTING.md) |

## Code of Conduct

Contributors are expected to maintain a respectful and inclusive environment for everyone involved in the project.

## Development

1. Fork and clone the repository.
2. `cd` into the directory of the provider you are changing. Every command in the package guides runs from that directory.
3. Make your change, then run that provider's tests and linters before you open a pull request.

Each provider is self-contained: there is no root-level build, and a change to one provider never needs changes to another.

## Commit messages

Commits and pull request titles **must** follow [Conventional Commits](https://www.conventionalcommits.org/). They drive versioning:

| Type | Effect on the package's version |
|---|---|
| `fix:` | patch (`1.2.3` → `1.2.4`) |
| `feat:` | minor (`1.2.3` → `1.3.0`) |
| `feat!:`, `fix!:` or a `BREAKING CHANGE:` footer | major (`1.2.3` → `2.0.0`) |
| `chore:`, `docs:`, `ci:`, `test:`, `refactor:`, `build:` | no release |

Use the provider as the scope, for example `fix(go): handle empty targeting key` or `feat(javascript-web): add cache TTL option`.

release-please decides which package a commit belongs to from the **files it changes**, not from the scope. Keep each pull request to one provider when you can: a `fix:` that touches two providers releases both.

## Continuous integration

Each provider has its own workflow in `.github/workflows/` (`<provider>-pr.yaml`). A workflow runs only when a pull request changes files in its provider's directory (or the workflow file itself), so a pull request usually shows checks for one provider.

## Releases

Releases are automated with [release-please](https://github.com/googleapis/release-please) (`release-please-config.json` and `.release-please-manifest.json` at the root):

1. After commits land on `main`, release-please opens a release pull request per provider, titled like `chore(main): release javascript-server 1.0.8`, which updates the version and `CHANGELOG.md`.
2. When a maintainer merges that pull request, release-please makes the tag and the GitHub release. Then the publish jobs of that package start in `release.yaml`.
3. The publish jobs send the package to its registry:

| Package | Tag | Registry | Result of the publish jobs |
|---|---|---|---|
| .NET | `dotnet-vX.Y.Z` | NuGet | The version is public. |
| Go | `go/vX.Y.Z` | Go module proxy | The tag is the release. |
| JavaScript (server) | `javascript-server-vX.Y.Z` | npm | The version is staged. A maintainer must approve it. |
| JavaScript (web) | `javascript-web-vX.Y.Z` | npm | The version is staged. A maintainer must approve it. |
| Python | `python-vX.Y.Z` | PyPI | The version is public. |

release-please opens a release pull request only for a package that has a commit with a release effect, such as `fix:` or `feat:`. To release a package that has no such commit, merge a `fix:` commit that changes a file of that package. To set the version, add a `Release-As: X.Y.Z` footer to that commit.

### Approve a staged npm version

npm holds a staged version until a maintainer approves it. The version is not public before the approval. NuGet, PyPI, and the Go module proxy have no staged release.

1. Sign in to npmjs.com with an account that can publish the package. The account must have two-factor authentication (2FA).
2. Open the **Staged Packages** tab.
3. Examine the staged version.
4. Select **Approve**.

As an alternative, use npm 11.15.0 or later:

```bash
npm stage list @hyphen/openfeature-server-provider
```

```bash
npm stage approve <stage-id>
```

To remove a staged version, use `npm stage reject <stage-id>`.

### Publish a package again

If a publish job fails after release-please made the tag, correct the cause. Then do one of these steps:

- Select **Re-run failed jobs** on the failed `Release` run.
- Start the `Release` workflow manually on `main`. Select the package and enter its release tag, for example `python-v1.1.2`.

A registry does not accept the same version two times. If the registry has the version, release a new version.

### Registry setup (one-time, for maintainers)

The publish jobs use trusted publishing (OpenID Connect). GitHub keeps no registry token. Each registry must trust this repository, the workflow file `release.yaml`, and the environment of the publish job:

| Registry | Location of the setting | Values |
|---|---|---|
| npm, for each of the two packages | Package **Settings** → **Trusted publishing** → **GitHub Actions** | Organization or user `Hyphen`, repository `open-feature`, workflow filename `release.yaml`, environment name `npm`. Do not allow `npm publish`. Then the trusted publisher can only stage a version. |
| PyPI | Project **Publishing** settings → GitHub publisher | Owner `Hyphen`, repository name `open-feature`, workflow name `release.yaml`, environment name `pypi` |
| NuGet | Account **Trusted Publishing** page → new policy | Repository owner `Hyphen`, repository `open-feature`, workflow file `release.yaml`, environment `nuget` |

- npm removes a new trusted publisher if it has no successful publish in 2 days. Add it immediately before the first release.
- A new NuGet policy is active for 7 days. It becomes permanent after the first successful publish. You can start the 7 days again on the Trusted Publishing page.
- On each npm package, set **Publishing access** to **Require two-factor authentication and disallow tokens**.

GitHub makes the environments `npm`, `pypi`, and `nuget` on the first run of their jobs. In **Settings** → **Environments**, limit each environment to the `main` branch. For `pypi` and `nuget`, add required reviewers. Then a reviewer approves the publish job before the version becomes public.

The workflows use these GitHub secrets:

| Secret | Used by | Purpose |
|---|---|---|
| `NUGET_USER` | `release.yaml` | The nuget.org user name (not the email address) of the account that owns the trusted publishing policy. |
| `CODECOV_TOKEN` | `go-pr.yaml` | Upload of the Go coverage report to Codecov. |

GitHub supplies `GITHUB_TOKEN` automatically. The workflows do not use `NPM_TOKEN`, `PYPI_TOKEN`, or `NUGET_API_KEY`. Delete these secrets.

### Baseline tags (one-time, for maintainers)

release-please finds each package's previous release by its tag. The providers' earlier releases were tagged in their old repositories, so after the consolidation pull request is merged (with a **merge commit**), push one baseline tag per package on that merge commit:

```bash
git tag go/v1.0.4 <merge-commit-sha>
git tag javascript-server-v1.0.7 <merge-commit-sha>
git tag javascript-web-v1.0.6 <merge-commit-sha>
git tag python-v1.1.1 <merge-commit-sha>
git push origin go/v1.0.4 javascript-server-v1.0.7 javascript-web-v1.0.6 python-v1.1.1
```

The tag names must match exactly. Until these tags exist, `bootstrap-sha` in `release-please-config.json` keeps release-please from counting the imported history again. Once they exist, `bootstrap-sha` is no longer used and can be removed. The `go/v1.0.4` tag also makes `go get github.com/hyphen/open-feature/go@v1.0.4` work.

## Creating issues

- Search for existing issues first.
- Say which provider (language) and version the issue is about.
- Provide clear reproduction steps and the relevant environment details.

## Need help?

Feel free to ask questions by creating an issue or starting a discussion.

For detailed information about creating pull requests, see the [GitHub documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
