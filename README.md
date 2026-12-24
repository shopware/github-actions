# Reusable GitHub Actions for Shopware

A collection of reusable GitHub Actions and Workflows for Shopware extensions and projects.

## Actions

### Code Quality

| Action | Description | Link |
|--------|-------------|------|
| [cs-fixer](cs-fixer/) | PHP-CS-Fixer action for checking and enforcing code style | [README](cs-fixer/README.md) |
| [phpstan](phpstan/) | Runs PHPStan static analysis for Shopware extensions | [README](phpstan/README.md) |
| [eslint](eslint/) | Runs ESLint on administration or storefront files | [README](eslint/README.md) |
| [extension-verifier](extension-verifier/) | Validates and formats Shopware extensions using shopware-cli | [README](extension-verifier/README.md) |
| [project-validate](project-validate/) | Validates a Shopware project code style and structure | [README](project-validate/README.md) |

### Testing

| Action | Description | Link |
|--------|-------------|------|
| [admin-jest](admin-jest/) | Runs administration Jest tests | [README](admin-jest/README.md) |
| [phpunit](phpunit/) | Runs PHPUnit tests for Shopware extensions | [README](phpunit/README.md) |
| [plugin-lifecycle](plugin-lifecycle/) | Validates a plugin's install/uninstall/reinstall lifecycle and DAL wiring | [README](plugin-lifecycle/README.md) |

### Build & Release

| Action | Description | Link |
|--------|-------------|------|
| [ai-release-notes](ai-release-notes/) | Generates AI-powered release notes and creates a draft GitHub release | [README](ai-release-notes/README.md) |
| [build-zip](build-zip/) | Builds the extension zip and validates it | [README](build-zip/README.md) |
| [store-release](store-release/) | Builds the extension and uploads it to the Shopware Store | [README](store-release/README.md) |

### AI

| Action | Description | Link |
|--------|-------------|------|
| [bedrock-assume-role](bedrock-assume-role/) | Assumes an AWS role for Bedrock with the owning team as a session tag | [README](bedrock-assume-role/README.md) |
| [bedrock-claude-code](bedrock-claude-code/) | Exports Claude Code's environment variables for Amazon Bedrock | [README](bedrock-claude-code/README.md) |
| [bedrock-codex](bedrock-codex/) | Writes Codex's config.toml entries for Amazon Bedrock | [README](bedrock-codex/README.md) |

### Setup & Configuration

| Action | Description | Link |
|--------|-------------|------|
| [setup-extension](setup-extension/) | Checkouts Shopware and extension, installs dependencies | [README](setup-extension/README.md) |
| [shopware-version](shopware-version/) | Gets the Shopware version that matches the current branch | [README](shopware-version/README.md) |
| [npm-ci-retry](npm-ci-retry/) | Runs npm install commands with retry handling | [README](npm-ci-retry/README.md) |
| [versions](versions/) | Gets version information for current and LTS major versions | [README](versions/README.md) |

### Reusable Workflows

| Workflow | Description |
|----------|-------------|
| [ats.yml](.github/workflows/ats.yml) | Runs the platform (and optionally commercial) Acceptance Test Suite with the extension installed, against the latest release of each supported Shopware line and dev-trunk. See [Extension ATS](#extension-ats). |
| [ats-run.yml](.github/workflows/ats-run.yml) | One ATS leg (one Shopware version, one PHP version, one suite). Called by `ats.yml`; call it directly only for a custom matrix. |

### Workflow Orchestration

| Action | Description | Link |
|--------|-------------|------|
| [downstream](downstream/) | Triggers a downstream workflow and waits for it to finish | [README](downstream/README.md) |
| [upstream-connect](upstream-connect/) | Connects to upstream from downstream run | [README](upstream-connect/README.md) |

### Deployment

| Action | Description | Link |
|--------|-------------|------|
| [project-deployer](project-deployer/) | Builds and deploys a Shopware project using shopware-cli and deployer | [README](project-deployer/README.md) |

### SaaS

| Action | Description | Link |
|--------|-------------|------|
| [saas-preview-environment](saas-preview-environment/) | Creates or archives a SaaS Preview Environment | [README](saas-preview-environment/README.md) |
| [update-saas-refs](update-saas-refs/) | Triggers an update of SAAS upstream refs for a given branch | [README](update-saas-refs/README.md) |

### Notifications

| Action | Description | Link |
|--------|-------------|------|
| [version-bump](version-bump/) | Detects a `composer.json` version increase between two refs | [README](version-bump/README.md) |

## Usage

All actions follow the standard GitHub Actions format:

```yaml
steps:
  - uses: shopware/github-actions/[action-name]@main
    with:
      # action-specific inputs
```

## Extension Dependencies

For actions that support extension dependencies (e.g., `phpstan`, `phpunit`, `setup-extension`), you can specify them using the `dependencies` input:

```yaml
jobs:
  phpstan:
    uses: shopware/github-actions/phpstan@main
    with:
      extensionName: MyExtensionName
      dependencies: |-
        [
          {"name": "SwagPlatformDemoData", "repo": "git@github.com:shopware/SwagPlatformDemoData.git"}
        ]
```

For private dependencies, you can use variables that will be replaced with secrets:

```yaml
jobs:
  phpstan:
    uses: shopware/github-actions/setup-extension@main
    with:
      extensionName: MyExtensionName
      dependencies: |-
        [
          {"name": "MyPrivateExtension", "repo": "https://user:$MY_EXTENSION_TOKEN@gitlab.domain.com/org/my-extension.git"}
        ]
      env: MY_EXTENSION_TOKEN=${{ secrets.MY_EXTENSION_TOKEN }}
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Extension ATS

`ats.yml` boots a real shop, installs and activates your extension, and runs the Shopware Acceptance Test Suite against it. It catches extensions that break core shop behaviour.

| Mode | Default trigger | Legs |
|------|-----------------|------|
| `smoke` | `pull_request` | 1: platform suite, latest release of the PR's line, the PR's code. Skipped and reported green when the PR changes no file matching `smokePaths`. |
| `nightly` | `schedule` | Latest release of each line, plus a dev-trunk platform leg. Platform suite, and the commercial suite if `commercial: true` (dev-trunk on SwagCommercial trunk; turn off with `commercialTrunk: false`). |
| `full` | `workflow_dispatch` | Latest release of each line on every PHP its core allows, an update leg per line, plus dev-trunk. |
| `tag` | tag push | The released tag on the latest release of its line. |

The final job, **ATS result**, always runs and fails if any leg failed. Make `<your job> / ATS result` a required status check to block merging on a red smoke run.

```yaml
name: ATS
on:
  pull_request:
  schedule:
    - cron: '0 2 * * *'
  workflow_dispatch:

permissions:
  contents: read
  id-token: write
  actions: read
  pull-requests: read

jobs:
  ats:
    uses: shopware/github-actions/.github/workflows/ats.yml@main
    secrets: inherit
    with:
      commercial: true
      lines: |
        [
          { "minor": "6.7", "extensionRef": "",      "branches": ["main"],  "tagPattern": "^v?7\\." },
          { "minor": "6.6", "extensionRef": "6.6.x", "branches": ["6.6.x"], "tagPattern": "^v?6\\." }
        ]
```

`lines` lists the Shopware minors your extension supports, newest first:

| Field | Meaning |
|-------|---------|
| `minor` | Shopware minor, e.g. `6.7`. The newest released tag of it is resolved on every run. |
| `extensionRef` | Extension branch for that line. `""` = the default branch. |
| `branches` | Extension branches whose PRs belong to the line (picks the smoke leg's Shopware version). |
| `tagPattern` | `grep -E` pattern for the line's release tags. Needed for `tag` mode and the update leg. |
| `commercialBranch` | SwagCommercial dev branch used when a tag's spec commit cannot be resolved. Default: `trunk` for the first line, `<minor>.x` otherwise. |

The caller's `permissions` are what the jobs get; the reusable workflows request none themselves. Grant `contents: read`, `pull-requests: read` and `actions: read`, plus `id-token: write` for the commercial suite and the S3 report upload. On a public repository a fork PR's token is read-only; the platform smoke still runs.

The commercial suite needs:

- the `COMMERCIAL_LICENSE_KEY` secret on your repository, and
- an octo-sts trust policy that lets your repository read SwagCommercial (`octoStsScope`, default `shopware/SwagCommercial`). If the policy restricts `workflow_ref`, it must allow the workflow that calls `ats.yml`.

The commercial suite covers the happy paths: it skips the `@Extended` tests (`commercialGrepInvert`, empty = all tests). Each commercial leg runs on `commercialShards` runners (default 2, about 45 minutes each), each with its own shop. Every shard uploads its own report. On a SwagCommercial branch such as trunk, the leg first builds SwagCommercial's admin and storefront assets, which only release tags ship.

Optional secrets: `ATS_SLACK_WEBHOOK_URL` (the nightly posts a summary; manual runs post with `notify: true`) and `PLAYWRIGHT_TRACES_UPLOAD_ROLE_ARN` (publishes each leg's HTML report to S3).
