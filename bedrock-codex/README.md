# Bedrock Config for Codex

Writes the `~/.codex/config.toml` entries [Codex](https://developers.openai.com/codex) needs to select a model on Amazon Bedrock Runtime (cross-region inference) — not Mantle, Bedrock's other endpoint, which needs a different model-id format and its own IAM actions. Codex picks its model through config, not environment variables, so this action writes a file rather than exporting vars.

This action does not assume an AWS role itself — it assumes the calling workflow already holds ambient AWS credentials. Pair it with [`bedrock-assume-role`](../bedrock-assume-role/), which gets credentials tagged by owning team, so Bedrock spend is attributable per team even when many repositories share one role.

## Prerequisites

The calling workflow must:

1. **Grant `id-token: write`** permission.
2. **Assume an AWS role** that holds the inference profile(s) this job is allowed to invoke — via [`bedrock-assume-role`](../bedrock-assume-role/) for team-tagged attribution, or a plain `aws-actions/configure-aws-credentials` step when attribution doesn't matter.
3. **Run this action before any other step writes `~/.codex/config.toml`** — it refuses to run if the file already exists, rather than risk merging into or clobbering hand-written config.
4. **Run this action**, then any step that invokes `codex`.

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

      - uses: shopware/github-actions/bedrock-codex@main
        with:
          model: "global.openai.gpt-6-sol"

      - run: codex exec "Review the diff of this PR"
```

`BEDROCK_BOOTSTRAP_ROLE_ARN` and `BEDROCK_ROLE_ARN` are non-secret repository or organization **variables** — see [`bedrock-assume-role`](../bedrock-assume-role/) for what each role needs.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `model` | **yes** | — | Codex model id on Bedrock Runtime, e.g. `global.openai.gpt-6-sol`. No default — pin it to a model your account actually has access to. |

Runtime only, not configurable to Mantle — add that back if a model is ever only available there (e.g. the "Daybreak" approved-customers-only variants).

## What it writes

`${CODEX_HOME:-~/.codex}/config.toml`:

```toml
model_provider = "amazon-bedrock-runtime"
model = "<model input>"
```

Region and credentials come from whatever ran before it (e.g. `bedrock-assume-role`) — this action does not write a region into `config.toml`.
