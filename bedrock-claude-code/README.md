# Bedrock Credentials for Claude Code

Exports the environment variables [Claude Code](https://code.claude.com/docs/en/overview) needs to run against Amazon Bedrock instead of the Anthropic API.

This action does not assume an AWS role itself — it assumes the calling workflow already holds ambient AWS credentials. Pair it with [`bedrock-assume-role`](../bedrock-assume-role/), which gets credentials tagged by owning team, so Bedrock spend is attributable per team even when many repositories share one role.

## Prerequisites

The calling workflow must:

1. **Grant `id-token: write`** permission.
2. **Assume an AWS role** that holds the inference profile(s) this job is allowed to invoke — via [`bedrock-assume-role`](../bedrock-assume-role/) for team-tagged attribution, or a plain `aws-actions/configure-aws-credentials` step when attribution doesn't matter.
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

      - uses: shopware/github-actions/bedrock-assume-role@main
        with:
          bootstrap-role-arn: ${{ vars.BEDROCK_BOOTSTRAP_ROLE_ARN }}
          role-arn: ${{ vars.BEDROCK_ROLE_ARN }}
          aws-region: eu-central-1

      - uses: shopware/github-actions/bedrock-claude-code@main
        with:
          model: "eu.anthropic.claude-sonnet-5"

      - run: claude -p "Review the diff of this PR"
```

`BEDROCK_BOOTSTRAP_ROLE_ARN` and `BEDROCK_ROLE_ARN` are non-secret repository or organization **variables** — see [`bedrock-assume-role`](../bedrock-assume-role/) for what each role needs.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `model` | no | `"eu.anthropic.claude-sonnet-5"` | Value for `ANTHROPIC_MODEL` — an inference-profile id or an application-inference-profile ARN |

## What it sets

| Variable | Value |
|---|---|
| `CLAUDE_CODE_USE_BEDROCK` | `1` |
| `ANTHROPIC_MODEL` | the `model` input |

Region and credentials come from whatever ran before it (e.g. `bedrock-assume-role`) — this action does not set `AWS_REGION` itself.
