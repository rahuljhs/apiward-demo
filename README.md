# Apiward demo

Two things that [Apiward](https://github.com/rahuljhs/apiward) does for your APIs:

**➡ [Open the example pull request](../../pull/1)** to see what it says when a change breaks an API: look at the comment, the failed check, and the annotations under "Files changed".

**➡ [Open the documentation](https://rahuljhs.github.io/apiward-demo/)** of the Orders API here, with a mock that answers **Send**, and both of its versions.

The pull request adds support for several currencies. It looks reasonable in review, but it breaks existing clients of both APIs in this repository.

## What's here

| | |
|---|---|
| [`specs/orders/`](specs/orders/openapi.yaml) | An OpenAPI 3.1 description, split into files |
| [`specs/orders-v1/`](specs/orders-v1/openapi.yaml) | Its version before, which is deprecated and has a last day |
| [`graphql/`](graphql/catalog.graphql) | A GraphQL schema |
| [`.apiward.yaml`](.apiward.yaml) | The project: all APIs, the recommended rules, and one house rule written in YAML |
| [`api-contracts.yml`](.github/workflows/api-contracts.yml) | The whole CI setup: two steps |
| [`index.html`](index.html) | The whole documentation page, with a [guide](guides/getting-started.md) in Markdown |
| [`docs.yml`](.github/workflows/docs.yml) | Publishes that page to GitHub Pages, only if the checks pass |

## Try it yourself

With Node 24 or later:

```bash
git clone https://github.com/rahuljhs/apiward-demo && cd apiward-demo
npx apiward check                        # rules: no problems on main
npx apiward mock orders                  # a server that answers as the API says; Ctrl+C stops it
python3 -m http.server 8123              # the documentation, on http://127.0.0.1:8123

git switch multi-currency
npx apiward check                        # finds the rule violations
npx apiward diff --base origin/main      # finds the breaking changes
```

Or paste your own spec into the [playground](https://rahuljhs.github.io/apiward/); nothing is uploaded.

To use it in your repository: `npx apiward init`, then copy the workflows you want. For `docs.yml`, set **Settings → Pages → Source** to **GitHub Actions**.

The companies and APIs here are made up.
