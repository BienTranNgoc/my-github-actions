# my-github-actions

A centralized collection of reusable GitHub Actions workflows and CI/CD pipelines for personal projects.

---

## Table of Contents

- [How reusable workflows work](#how-reusable-workflows-work)
- [Available workflows](#available-workflows)
  - [Python / Django CI](#1-python--django-ci)
  - [React / TypeScript CI](#2-react--typescript-ci)
  - [Docker Build & Push](#3-docker-build--push)
  - [C# / .NET CI](#4-c--net-ci)
- [Inputs, secrets, and outputs reference](#inputs-secrets-and-outputs-reference)
- [Versioning & pinning](#versioning--pinning)
- [Contributing](#contributing)

---

## How reusable workflows work

GitHub Actions supports [reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows).
A reusable workflow lives in one repository and can be called from any other repository using the `uses:` keyword inside a job definition.

**Basic call pattern**

```yaml
# In the caller repository — .github/workflows/ci.yml
jobs:
  my-job:
    uses: BienTranNgoc/my-github-actions/.github/workflows/<workflow-file>.yml@main
    with:
      some-input: "value"
    secrets:
      some-secret: ${{ secrets.MY_SECRET }}
```

Key rules:
- The `uses:` value must point to the **full path** of the reusable workflow file, including the `@ref` suffix.
- Use `@main` for the latest version, or pin to a specific commit SHA / tag (see [Versioning](#versioning--pinning)).
- Inputs declared with `required: true` **must** be provided by the caller.
- Secrets must be explicitly forwarded from the caller with `secrets:`.

---

## Available workflows

### 1. Python / Django CI

**File:** `.github/workflows/python-django-ci.yml`

Runs a full CI pipeline for a Python/Django backend:

1. Sets up Python with pip caching.
2. Installs project dependencies from `requirements.txt`.
3. Lints with **flake8** (syntax errors, style warnings).
4. Checks import ordering with **isort**.
5. Runs the Django test suite via `manage.py test`.

**Minimal usage**

```yaml
jobs:
  django-ci:
    uses: BienTranNgoc/my-github-actions/.github/workflows/python-django-ci.yml@main
    secrets:
      django-secret-key: ${{ secrets.DJANGO_SECRET_KEY }}
      database-url: ${{ secrets.DATABASE_URL }}
```

**Full usage**

```yaml
jobs:
  django-ci:
    uses: BienTranNgoc/my-github-actions/.github/workflows/python-django-ci.yml@main
    with:
      python-version: "3.12"
      working-directory: "backend"
      requirements-file: "requirements/ci.txt"
    secrets:
      django-secret-key: ${{ secrets.DJANGO_SECRET_KEY }}
      database-url: ${{ secrets.DATABASE_URL }}
```

| Input | Type | Default | Description |
|---|---|---|---|
| `python-version` | string | `"3.12"` | Python version to use |
| `working-directory` | string | `"."` | Directory containing `manage.py` |
| `requirements-file` | string | `"requirements.txt"` | pip requirements file |

| Secret | Required | Description |
|---|---|---|
| `django-secret-key` | No | Django `SECRET_KEY` value |
| `database-url` | No | `DATABASE_URL` connection string |

---

### 2. React / TypeScript CI

**File:** `.github/workflows/react-ts-ci.yml`

Runs a full CI pipeline for a Node.js / React / TypeScript frontend:

1. Sets up Node.js with dependency caching.
2. Installs dependencies (`npm ci`, `yarn install --frozen-lockfile`, or `pnpm install --frozen-lockfile`).
3. Runs the TypeScript compiler (`tsc --noEmit`) to catch type errors.
4. Runs the project linter (ESLint / Prettier / custom script).
5. Builds the project.
6. Runs tests (optional; skipped when `test-script` is empty).

**Minimal usage**

```yaml
jobs:
  react-ci:
    uses: BienTranNgoc/my-github-actions/.github/workflows/react-ts-ci.yml@main
```

**Full usage**

```yaml
jobs:
  react-ci:
    uses: BienTranNgoc/my-github-actions/.github/workflows/react-ts-ci.yml@main
    with:
      node-version: "20"
      working-directory: "frontend"
      package-manager: "pnpm"
      lint-script: "lint"
      build-script: "build"
      test-script: "test"
      test-args: "--run"   # Vitest flag; use "--watchAll=false --ci" for Jest
```

| Input | Type | Default | Description |
|---|---|---|---|
| `node-version` | string | `"20"` | Node.js version |
| `working-directory` | string | `"."` | Directory containing `package.json` |
| `package-manager` | string | `"npm"` | `npm` \| `yarn` \| `pnpm` |
| `lint-script` | string | `"lint"` | npm script name for linting |
| `build-script` | string | `"build"` | npm script name for building |
| `test-script` | string | `"test"` | npm script name for tests (set to `""` to skip tests entirely) |
| `test-args` | string | `"--watchAll=false --ci"` | Extra arguments passed to the test command (default suits Jest; use `--run` for Vitest, `--exit` for Mocha, etc.) |

---

### 3. Docker Build & Push

**File:** `.github/workflows/docker-build-push.yml`

Builds a Docker image and pushes it to any OCI-compatible container registry (Docker Hub, GHCR, GCR, ECR, etc.):

1. Sets up QEMU for cross-platform builds.
2. Sets up Docker Buildx.
3. Logs in to the specified registry.
4. Extracts metadata (tags & labels) from the Git context automatically.
5. Builds (and optionally pushes) the image with layer caching via GitHub Actions cache.

**Outputs** the image digest and all applied tags.

**Minimal usage (Docker Hub)**

```yaml
jobs:
  docker:
    uses: BienTranNgoc/my-github-actions/.github/workflows/docker-build-push.yml@main
    with:
      image-name: "my-org/my-app"
    secrets:
      registry-username: ${{ secrets.DOCKERHUB_USERNAME }}
      registry-password: ${{ secrets.DOCKERHUB_TOKEN }}
```

**Push to GitHub Container Registry (GHCR)**

```yaml
jobs:
  docker:
    uses: BienTranNgoc/my-github-actions/.github/workflows/docker-build-push.yml@main
    with:
      image-name: "my-org/my-app"
      registry: "ghcr.io"
      platforms: "linux/amd64,linux/arm64"
    secrets:
      registry-username: ${{ github.actor }}
      registry-password: ${{ secrets.GITHUB_TOKEN }}
```

**Build only (no push), e.g. on pull requests**

```yaml
jobs:
  docker:
    uses: BienTranNgoc/my-github-actions/.github/workflows/docker-build-push.yml@main
    with:
      image-name: "my-org/my-app"
      push: false
    secrets:
      registry-username: ${{ secrets.DOCKERHUB_USERNAME }}
      registry-password: ${{ secrets.DOCKERHUB_TOKEN }}
```

| Input | Type | Default | Description |
|---|---|---|---|
| `image-name` | string | **required** | Docker image name (without tag) |
| `registry` | string | `""` | Registry hostname (empty = Docker Hub) |
| `dockerfile` | string | `"Dockerfile"` | Path to Dockerfile |
| `context` | string | `"."` | Docker build context |
| `platforms` | string | `"linux/amd64"` | Target platforms (comma-separated) |
| `build-args` | string | `""` | Extra build args (newline-separated `KEY=VALUE`) |
| `push` | boolean | `true` | Push image after build |
| `extra-tags` | string | `""` | Additional tags (newline-separated) |

| Secret | Required | Description |
|---|---|---|
| `registry-username` | Yes | Registry login username |
| `registry-password` | Yes | Registry password or access token |

| Output | Description |
|---|---|
| `image-digest` | SHA256 digest of the pushed image |
| `image-tags` | All tags applied to the image |

---

### 4. C# / .NET CI

**File:** `.github/workflows/csharp-dotnet-ci.yml`

Runs a full CI pipeline for a C# / .NET project:

1. Installs the .NET SDK.
2. Configures private NuGet feed authentication (optional).
3. Restores NuGet dependencies.
4. Builds the solution / project.
5. Runs the test suite.
6. Optionally collects code coverage with Coverlet and uploads the report as an artifact.

**Minimal usage**

```yaml
jobs:
  dotnet-ci:
    uses: BienTranNgoc/my-github-actions/.github/workflows/csharp-dotnet-ci.yml@main
```

**Full usage**

```yaml
jobs:
  dotnet-ci:
    uses: BienTranNgoc/my-github-actions/.github/workflows/csharp-dotnet-ci.yml@main
    with:
      dotnet-version: "8.0.x"
      working-directory: "src"
      solution-file: "MyApp.sln"
      build-configuration: "Release"
      test-verbosity: "normal"
      collect-coverage: true
    secrets:
      nuget-auth-token: ${{ secrets.NUGET_AUTH_TOKEN }}
```

| Input | Type | Default | Description |
|---|---|---|---|
| `dotnet-version` | string | `"8.0.x"` | .NET SDK version |
| `working-directory` | string | `"."` | Directory containing the solution/project |
| `solution-file` | string | `""` | `.sln` or `.csproj` file path (auto-discover if empty) |
| `build-configuration` | string | `"Release"` | Build configuration (`Debug` \| `Release`) |
| `test-verbosity` | string | `"normal"` | Test output verbosity |
| `collect-coverage` | boolean | `false` | Collect code coverage with Coverlet |

| Secret | Required | Description |
|---|---|---|
| `nuget-auth-token` | No | Token for authenticating private NuGet feeds |

---

## Inputs, secrets, and outputs reference

Each workflow file contains inline YAML comments at the top and on every `input`/`secret`/`output` field explaining its purpose and accepted values. Read the source files directly for the authoritative reference:

- [`.github/workflows/python-django-ci.yml`](.github/workflows/python-django-ci.yml)
- [`.github/workflows/react-ts-ci.yml`](.github/workflows/react-ts-ci.yml)
- [`.github/workflows/docker-build-push.yml`](.github/workflows/docker-build-push.yml)
- [`.github/workflows/csharp-dotnet-ci.yml`](.github/workflows/csharp-dotnet-ci.yml)

---

## Versioning & pinning

It is recommended to pin callers to a specific **commit SHA** for production workflows so that a future push to `main` cannot accidentally break your pipelines:

```yaml
# Pin to a specific commit (most secure)
uses: BienTranNgoc/my-github-actions/.github/workflows/python-django-ci.yml@abc1234

# Or use a named tag
uses: BienTranNgoc/my-github-actions/.github/workflows/python-django-ci.yml@v1.0.0

# Or track the latest on main (convenient, less stable)
uses: BienTranNgoc/my-github-actions/.github/workflows/python-django-ci.yml@main
```

---

## Contributing

1. Fork this repository and create a feature branch.
2. Add or modify a workflow file under `.github/workflows/`.
3. Update this README with any new inputs, secrets, or usage examples.
4. Open a pull request with a clear description of the change.
