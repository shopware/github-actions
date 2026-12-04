# Bedrock Credentials for Claude Code

Exports the environment variables [Claude Code](https://code.claude.com/docs/en/overview) needs to run against Amazon Bedrock instead of the Anthropic API.

This action does not assume an AWS role itself — it assumes the calling workflow already holds ambient AWS credentials, matching the [`ai-release-notes`](../ai-release-notes/) convention.

## Prerequisites

The calling workflow must:

1. **Grant `id-token: write`** permission.
2. **Assume an AWS role** via `aws-actions/configure-aws-credentials`, scoped to the inference profile(s) this job is allowed to invoke. The role's trust policy should condition on the `repo_property_team` OIDC claim so one role serves every repo tagged with a team, rather than a per-repo allow-list.
3. **Run this action**, then any step that invokes `claude`.

## Usage

```yaml
permissions:
  id-token: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.BEDROCK_ROLE_ARN }}
          aws-region: ${{ vars.BEDROCK_AWS_REGION }}

      - uses: shopware/github-actions/bedrock-claude-code@main
        with:
          model: "eu.anthropic.claude-sonnet-5"

      - run: claude -p "Review the diff of this PR"
```

`BEDROCK_ROLE_ARN` and `BEDROCK_AWS_REGION` are non-secret repository or organization **variables** — same convention as `ai-release-notes`' Bedrock path.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `model` | no | `"eu.anthropic.claude-sonnet-5"` | Value for `ANTHROPIC_MODEL` — an inference-profile id or an application-inference-profile ARN |

## What it sets

| Variable | Value |
|---|---|
| `CLAUDE_CODE_USE_BEDROCK` | `1` |
| `ANTHROPIC_MODEL` | the `model` input |

Region and credentials come from whatever `aws-actions/configure-aws-credentials` already exported — this action does not set `AWS_REGION` itself.
