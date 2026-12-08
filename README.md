# Flowgraph diagram sync

Keep the architecture diagrams in your README true to your code. On every push, this action redraws the diagrams you list in `flowgraph.yml`, from your source code (codebase map, module dependencies, routes, classes, call maps, function flowcharts) and from your configuration (Docker Compose, Kubernetes, Terraform, OpenAPI, CI pipelines, SQL, Prisma, workspaces). It then commits the ones that changed, or opens a pull request with them.

- **Private repositories need nothing extra.** The code is read on the runner, where the workflow checked it out, and never leaves it. Only the Mermaid of a diagram to render is sent to [Flowgraph Studio](https://flowgraph.studio)'s API.
- **Only what changed is rendered.** An unchanged diagram uses none of your monthly renders.
- **Only its own files are committed:** the images, the Mermaid files, the README blocks and `.flowgraph-sync.json`.

## Set up

1. **Get an API key.** Sign in to Flowgraph Studio and open **Account settings → Render API → Create key**. A free account works, and its images carry a small watermark. Add the key to your repository as a secret named `FLOWGRAPH_API_KEY` (**Settings → Secrets and variables → Actions → New repository secret**). Diagrams written as Mermaid (`format: mmd`) need no key.
2. **List the diagrams** in `flowgraph.yml` at the root of the repository:

   ```yaml
   diagrams:
     architecture: map            # docs/diagrams/architecture.svg
     services: compose            # from docker-compose.yml
   ```

3. **Mark where each goes** in `README.md`. Each sync replaces what is between the two lines:

   ```markdown
   <!-- flowgraph:architecture -->
   <!-- /flowgraph:architecture -->
   ```

4. **Add the workflow** as `.github/workflows/diagrams.yml`:

   ```yaml
   name: Diagrams
   on:
     push:
       branches: [main]
   permissions:
     contents: write
   concurrency: diagrams
   jobs:
     sync:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - uses: theorence-labs/flowgraph-sync-action@v1
           with:
             api-key: ${{ secrets.FLOWGRAPH_API_KEY }}
   ```

The first push draws every diagram and commits them. After that, a push commits only diagrams that changed.

## Through a pull request

When branch protection keeps direct pushes off `main`, or you'd rather review the diagrams first, use `mode: pull-request`. The action commits the diagrams to its own branch, `flowgraph/diagrams`, pushes it, and opens a pull request into the branch being built. When that request is open already, it updates it. When no diagram changed, it pushes nothing and opens nothing.

```yaml
name: Diagrams
on:
  push:
    branches: [main]
permissions:
  contents: write        # push the flowgraph/diagrams branch
  pull-requests: write   # open the pull request
concurrency: diagrams
jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: theorence-labs/flowgraph-sync-action@v1
        with:
          api-key: ${{ secrets.FLOWGRAPH_API_KEY }}
          mode: pull-request
```

- **Allow GitHub Actions to open pull requests.** Turn on **Settings → Actions → General → Workflow permissions → Allow GitHub Actions to create and approve pull requests**. In an organization, the organization's own setting must allow it first. Without it, the branch is pushed and the step fails with that hint.
- **The branch belongs to the action.** Each run that finds the diagrams out of date rebuilds `flowgraph/diagrams` on top of `main` and force-pushes it (with a lease, so it never overwrites a push made while it worked). Commits pushed to it by hand are replaced. Name another branch with `pull-request-branch`, and give each branch you sync its own.
- **Checks on the pull request.** GitHub starts no workflows for pushes and pull requests made with the workflow's own `GITHUB_TOKEN`. If branch protection requires checks, make a token that does start them (a GitHub App's installation token, or a fine-grained personal access token with Contents and Pull requests: Read and write), and give it to both `actions/checkout` (`token:`) and this action (`token:`). The default commit message, `Update diagrams`, has no `[skip ci]`, so those checks run.
- **Closing it.** A pull request you close without merging comes back on the next run that still finds the diagrams out of date. To stop it, fix what makes them differ, or change `flowgraph.yml`.

All the settings of `flowgraph.yml` (themes, PNG or SVG, one folder, a watermark, which Markdown files to fill in) are in the [flowgraph-cli README](https://www.npmjs.com/package/flowgraph-cli).

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `api-key` | | Your API key, from a secret. |
| `config` | `flowgraph.yml` | The file that lists the diagrams. |
| `mode` | `push` | `push` commits the changed diagrams and pushes them to the branch being built. `pull-request` commits them to `pull-request-branch` and opens a pull request into the branch being built, or updates the open one. `commit` commits without pushing. `files` changes the files only. `check` changes nothing and fails when a diagram is out of date. |
| `pull-request-branch` | `flowgraph/diagrams` | With `mode: pull-request`: the branch the diagrams are committed to. |
| `token` | `${{ github.token }}` | With `mode: pull-request`: the token that opens the pull request. |
| `message` | | The commit message. Empty for `Update diagrams [skip ci]`, or `Update diagrams` with `mode: pull-request`. |
| `cli` | `flowgraph-cli@0.6.0` | The flowgraph-cli version to run. |
| `node-version` | `22` | The Node.js version to set up, or empty to use the runner's. |

The output `committed` is `true` when the diagrams changed and were committed.

## Good to know

- **No loops.** A push made with the workflow's own `GITHUB_TOKEN` doesn't start workflows, and the commit message carries `[skip ci]` in case another token pushes it.
- **Pushes that overlap.** If someone pushes while the diagrams are being drawn, this run's commit isn't pushed and the step still succeeds. The newer push starts its own run, which draws them again. `concurrency: diagrams` stops runs from overlapping in the first place.
- **Protected branches.** With `mode: push`, the action pushes to the branch it builds. If branch protection blocks direct pushes there, the push fails until GitHub Actions is allowed to push; or use `mode: pull-request`.
- **Pull requests.** To see in a pull request whether its diagrams will change, run the action with `mode: check` on `pull_request`. It needs no key and no write permission.
- **Diagrams drawn in Flowgraph Studio.** With `draw: saved` in `flowgraph.yml`, a diagram from your account goes into the README too, with its own theme (a key with **Read and change saved diagrams**, Pro and Pro Max). Edits made in the app don't start workflows, so add `schedule: [{ cron: '0 6 * * *' }]` under `on:` to pick them up every morning.

## License

MIT
