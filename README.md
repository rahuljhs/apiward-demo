# Apiward demo

See what [Apiward](https://github.com/rahuljhs/apiward) says about a pull request that breaks an API.

**➡ [Open the example pull request](../../pull/1)** and look at the comment, the failed check, and the annotations under "Files changed".

The pull request adds support for several currencies. It looks reasonable in review, but it breaks existing clients of both APIs in this repository.

## What's here

| | |
|---|---|
| [`specs/orders/`](specs/orders/openapi.yaml) | An OpenAPI 3.1 description, split into files |
| [`graphql/`](graphql/catalog.graphql) | A GraphQL schema |
| [`.apiward.yaml`](.apiward.yaml) | The project: both APIs, the recommended rules, and one house rule written in YAML |
| [`api-contracts.yml`](.github/workflows/api-contracts.yml) | The whole CI setup: two steps |

## Try it yourself

With Node 24 or later:

```bash
git clone https://github.com/rahuljhs/apiward-demo && cd apiward-demo
npx apiward check                        # rules: no problems on main

git switch multi-currency
npx apiward check                        # finds the rule violations
npx apiward diff --base origin/main      # finds the breaking changes
```

Or paste your own spec into the [playground](https://rahuljhs.github.io/apiward/); nothing is uploaded.

To use it in your repository: `npx apiward init`, then copy the workflow.

The companies and APIs here are made up.
