# Bedrock Assume Role

Assumes an AWS role for Amazon Bedrock via GitHub OIDC, tagged with the calling repository's owning team — so Bedrock spend from that role shows up in AWS Cost Explorer / CUR 2.0 broken out by team, even when many repositories across different teams share the same role.

Pair this with [`bedrock-claude-code`](../bedrock-claude-code/) or [`bedrock-codex`](../bedrock-codex/), which pick up the credentials this action leaves ambient.

## Why two role assumptions

AWS has no way to attach a tag to a session at the moment of `AssumeRoleWithWebIdentity` (the GitHub-OIDC call) — tags on that call can only come from claims the identity provider embeds in the token itself, and GitHub's token doesn't carry the shape AWS expects for that. `custom-tags` on [`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials) is explicit about this: *"custom tags are not supported when using OIDC or web identity token authentication."*

So this action does the OIDC assumption into a narrow, unprivileged **bootstrap role** first (no tag needed — it can't carry one, and it can't do anything but hand off to the next role), then **role-chains** into the real Bedrock-permissioned role, which — because that second call uses ordinary credentials rather than a web-identity token — can carry a `custom-tags` value.

**What this buys you:** one shared Bedrock role, used by repositories across many teams, with Bedrock cost still attributable per team — no per-team role to provision and maintain.

**What this doesn't buy you:** cryptographic enforcement that the tag *value* is correct. The `Team` value comes from the repository's own `team` custom property — the same org-controlled property an IAM trust policy would condition on — so it isn't hand-typed free text, but nothing on the AWS side cross-checks the string this action sends against anything. If you need the tag value itself to be unforgeable, that requires remapping the OIDC claim through an intermediary like Amazon Cognito Identity Pools, which this action does not do.

Enforcement that a tag *exists at all* is a separate, solvable problem: see the Bedrock role's trust-policy condition in Prerequisites below. Without it, this action's tagging is cooperative, not mandatory — a workflow could skip it and assume the Bedrock role directly.

**Session duration:** role chaining caps the resulting session at AWS's standard chained-role limit. This is a non-issue for ordinary CI jobs; it matters for anything that runs long.

## Prerequisites

- Grant `id-token: write` permission.
- Set the org custom property `team` on the calling repository — this action **fails the job** if it's empty, rather than tag a Bedrock request with nothing.
- Provision the bootstrap role: trusts this repo's GitHub OIDC token, permissions limited to `sts:AssumeRole` and `sts:TagSession` on the Bedrock role — nothing else.
- Provision the Bedrock role: trusts **only** the bootstrap role as principal (not GitHub's OIDC provider directly — if it also trusted OIDC, any caller could assume it straight through, skipping this action and its tag entirely), permissions scoped to the specific Bedrock resources this job is allowed to invoke, **and a trust-policy condition requiring the tag**: `"Condition": {"Null": {"aws:RequestTag/Team": "false"}}`. Without that condition, someone holding the bootstrap role's credentials could still call `sts:AssumeRole` on the Bedrock role without `custom-tags` and get an untagged session — restricting the trust principal stops a direct bypass, but only the condition stops an *un-tagged* chained one.

`bootstrap-role-arn` and `role-arn` are org-wide constants, not per-repo configuration — there is exactly one of each, shared by every team (that's the entire point of the session-tag design: one role, many teams, attributed by tag). Both default to the ARNs below, so the common case needs no `with:` block at all — override only for migration or testing against a different account.

> **These defaults are assumed, not yet real.** Neither role is provisioned. See the checklist on [shopware/github-actions#213](https://github.com/shopware/github-actions/pull/213) for what has to exist before this action works.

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

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `bootstrap-role-arn` | no | `arn:aws:iam::968359503715:role/ci-bedrock-bootstrap-role` (assumed) | ARN of the narrow bootstrap role assumed via GitHub OIDC |
| `role-arn` | no | `arn:aws:iam::968359503715:role/ci-bedrock-role` (assumed) | ARN of the Bedrock-permissioned role, assumed via role chaining with the `Team` tag |
| `aws-region` | no | `"eu-central-1"` | AWS region for both assumptions |

## How the team is resolved

1. `github.event.repository.custom_properties.team` from the workflow's event context — works for most triggers.
2. If that's empty (notably on `schedule` triggers, which don't populate `custom_properties` in the event context), decode the job's own OIDC token and read its `repo_property_team` claim instead — the same property, by a different route.
3. If both are empty, the job fails. There is no third fallback: a request this action can't attribute to a team is not sent.
