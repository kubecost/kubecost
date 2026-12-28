# Agents.md

## PR Reviews

- When asked to review a PR, compare this current branch against the `develop` branch. `git diff develop`.
- Document your PR review in a new markdown file
- Point out any critical architectural or templating bugs
- Validate that the changes are coherent and concise
- Validate that the changes are consistent with the project's coding standards
- Validate that the changes are backwards compatible
- Test all configuration changes via `helm template`. Document the BEFORE and AFTER. Validate the output is valid kubernetes YAML.

Testing the changes via `helm template`:

```sh
# Remove any existing subcharts
rm -rf ./kubecost/charts

# Ensure both subchart repos are present
helm repo add finops-agent-chart https://kubecost.github.io/finops-agent-chart
helm repo add mcp-kubecost https://kubecost.github.io/mcp-kubecost
helm repo update
helm dependency build ./kubecost

# Templating
helm template kubecost ./kubecost
```

## Secrets and credentials

Values set inline are stored in plaintext in Helm release storage (`sh.helm.release.v1.*` Secrets) and returned by `helm get values`. Every credential the chart accepts must also be accepted through an existing Secret, so users can manage it with a secret store (External Secrets, Vault, Secrets Store CSI).

- Every inline credential value MUST have an existing-Secret alternative, named `existingSecret` for new values (older values such as `secretName` or `apiMasterKeySecret` keep their names).
- When the existing-Secret value is set, the chart MUST NOT render its own Secret for that credential, and every volume or `secretKeyRef` MUST use the user's Secret name. Never hard-code a chart-created Secret name in a consumer.
- Do not make "Secret name is set" a reason to render a chart Secret. Gate the chart Secret on the inline value only, so it cannot collide with or overwrite a user-managed Secret.
- Setting both the inline and existing-Secret values MUST fail with a clear message naming both values. Add the check to `kubecost.existingSecretConflicts` in `_helpers.tpl` (run from `NOTES.txt` through `kubecost.v3-preconditions`).
- Document the expected key names in the Secret next to the value in `values.yaml`.
- Add helm-unittest cases in `kubecost/tests/` for the inline path, the existing-Secret path (no chart Secret, consumer mounts the named Secret), and the conflict failure. Conflict tests must target `templates/NOTES.txt`.
- Never put example credentials that look real in `values.yaml`, tests, or `.github/ci-files`, and never log or echo credential values from templates.

## Additional rules

Always check for rules that agents must follow in the [.bob/rules](.bob/rules) folder.

## Changelog

The file is [`CHANGELOG.md`](CHANGELOG.md) at the repository root (Keep a Changelog).

- Every commit that changes user-facing behavior MUST add an entry under `## [Unreleased]`, in Added / Changed / Fixed / Removed.
- Use Conventional Commits (`feat:`, `fix:`, `refactor:`) so entries can be generated from commit messages.
- Skip for: ci-only changes, docs-only changes, test-only changes, formatting/lint fixes.
- At release, move `[Unreleased]` into a new `## [X.Y.Z] - YYYY-MM-DD` section and retarget the compare links at the bottom of the file.
