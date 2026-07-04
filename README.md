# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) configuration presets for all james-gonzalez repositories.

## Usage

Add the following to your repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>james-gonzalez/renovate-config"]
}
```

## What's included

- Weekly batched dependency PRs (Monday mornings) for:
  - Go modules
  - npm / Node.js
  - GitHub Actions
  - Dockerfile base images
  - Helm charts
  - Terraform providers and modules
  - Ansible Galaxy
  - Python (pip, pipenv, poetry)
- Patch updates automerged automatically
- Security/vulnerability alerts automerged immediately
- PR rate limiting (max 2/hour, 10 concurrent)
- Conventional commit messages (`chore(deps):` prefix)
- PRs assigned to `james-gonzalez` and labelled `dependencies`
