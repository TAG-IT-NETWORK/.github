# Organization defaults review guide

Review the exact PR head against the current base in two separate passes, one for correctness and one for security. Repeat both if either revision changes.
Keep sensitive findings private under the [reporting policy](https://github.com/TAG-IT-NETWORK/.github/blob/main/SECURITY.md). Omit findings and secrets from PRs, issues, logs and artifacts.

## Code Review Rules

- Check how each shared policy or template affects repositories that inherit it. Keep the private reporting route easy to find.
- Keep issue forms and PR prompts free of requests for credentials, production records or detailed security reports. Limit any workflow permissions to the job that needs them.

## Validation

Render changed Markdown locally and check links. Test templates with fictional submissions and inspect the fields visible to readers.
Use synthetic data and existing free tools only. Never sign, deploy or publish during review. Record what passed and what could not run.
