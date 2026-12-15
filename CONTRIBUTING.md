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

Commits and pull request titles **must** follow [Conventional Commits](https://www.conventionalcommits.org/), for example `fix:`, `feat:`, `docs:`, or `chore:`. Add `!` or a `BREAKING CHANGE:` footer for a change that is not compatible.

Use the provider as the scope, for example `fix(go): handle empty targeting key` or `feat(javascript-web): add cache TTL option`.

Commit messages do not set the version. A maintainer sets the version when they publish a release. The commit types help the maintainer select the next version and write the release notes.

## Continuous integration

Each provider has its own workflow in `.github/workflows/` (`<provider>-pr.yaml`). A workflow runs only when a pull request changes files in its provider's directory (or the workflow file itself), so a pull request usually shows checks for one provider.

## Releases

All packages have the same version. No tool calculates or changes the version. A maintainer sets it in the package files and then publishes a GitHub release.

### Set the version

Set the same version `X.Y.Z` in these files. Then merge the change into `main`.

| Package | File | Command or edit |
|---|---|---|
| .NET | `dotnet/src/Hyphen.OpenFeature.Provider/OpenFeature.Provider.csproj` | Edit the `<Version>` element. |
| JavaScript (server) | `javascript/server/package.json` and `package-lock.json` | `npm version X.Y.Z --no-git-tag-version` in `javascript/server` |
| JavaScript (web) | `javascript/web/package.json` and `package-lock.json` | `npm version X.Y.Z --no-git-tag-version` in `javascript/web` |
| Python | `python/pyproject.toml` | `poetry version X.Y.Z` in `python`, or edit `version` |

Go has no version file. The release workflow makes its tag.

### Publish a release

1. Make sure that the checks on `main` are successful.
2. Open [Releases](https://github.com/Hyphen/open-feature/releases) and select **Draft a new release**.
3. Make a new tag `vX.Y.Z` on `main`, for example `v1.2.0`. The tag must have this format and the version from the package files.
4. Write the release notes. **Generate release notes** makes a list of the merged pull requests.
5. Select **Publish release**.

The `Release` workflow (`release.yaml`) then starts. It does these steps in sequence:

1. It compares the version in each package file with the tag. If a file has a different version, the workflow stops. No package is published.
2. It runs the checks of each package. If a check fails, the workflow stops. No package is published.
3. It publishes each package:

| Package | Registry | Result |
|---|---|---|
| .NET | NuGet | The version is public. |
| Go | Go module proxy | The workflow makes the tag `go/vX.Y.Z`. That tag is the Go release. |
| JavaScript (server) | npm | The version is staged. A maintainer must approve it. |
| JavaScript (web) | npm | The version is staged. A maintainer must approve it. |
| Python | PyPI | The version is public. |

- A draft release and a pre-release do not start the workflow. Use a draft to prepare the release notes.
- Each release publishes all packages, also a package that has no change.
- If the workflow stops because of a version, correct the package files on `main`. Then delete the release and its tag, and publish the release again.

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

If a publish job fails, correct the cause. Then do one of these steps:

- Select **Re-run failed jobs** on the failed `Release` run.
- Start the `Release` workflow manually on `main`. Enter the release tag, for example `v1.2.0`, and select the package that failed.

A registry does not accept the same version two times. If the registry has the version of a package, do not publish that package again. If a correction needs a code change, publish a new release.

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

GitHub makes the environments `npm`, `pypi`, and `nuget` on the first run of their jobs. In **Settings** → **Environments**, limit each environment to the tags `v*` and the branch `main`. For `pypi` and `nuget`, you can add required reviewers. Then a reviewer approves the publish job before the version becomes public.

The workflows use these GitHub secrets:

| Secret | Used by | Purpose |
|---|---|---|
| `NUGET_USER` | `release.yaml` | The nuget.org user name (not the email address) of the account that owns the trusted publishing policy. |
| `CODECOV_TOKEN` | `go-pr.yaml` | Upload of the Go coverage report to Codecov. |

GitHub supplies `GITHUB_TOKEN` automatically. The workflows do not use `NPM_TOKEN`, `PYPI_TOKEN`, or `NUGET_API_KEY`. Delete these secrets.

## Creating issues

- Search for existing issues first.
- Say which provider (language) and version the issue is about.
- Provide clear reproduction steps and the relevant environment details.

## Need help?

Feel free to ask questions by creating an issue or starting a discussion.

For detailed information about creating pull requests, see the [GitHub documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).
