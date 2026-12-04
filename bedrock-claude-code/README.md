# Bedrock Credentials for Claude Code

Exports the environment variables [Claude Code](https://code.claude.com/docs/en/overview) needs to run against Amazon Bedrock instead of the Anthropic API.

This action does not assume an AWS role itself — it assumes the calling workflow already holds ambient AWS credentials. Pair it with [`bedrock-assume-role`](../bedrock-assume-role/), which gets credentials tagged by owning team, so Bedrock spend is attributable per team even when many repositories share one role.

## Prerequisites

The calling workflow must:

1. **Grant `id-token: write`** permission.
2. **Assume an AWS role via [`bedrock-assume-role`](../bedrock-assume-role/).** Every call needs to be attributable to a team for split billing — don't substitute a plain `aws-actions/configure-aws-credentials` step here, even temporarily. This action can't detect that bypass itself; the Bedrock role's trust policy is what has to refuse an untagged assumption (see `bedrock-assume-role`'s README).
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

      - uses: shopware/github-actions/bedrock-claude-code@main
        with:
          model: "eu.anthropic.claude-sonnet-5"

      - run: claude -p "Review the diff of this PR"
```

`bedrock-assume-role` defaults both role ARNs to the org-wide constants — see its own README for the (currently assumed, not yet provisioned) values and what each role needs.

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
