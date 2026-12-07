# Engineering standards

Applies to every repository of the organisation.

## Repository names

| Prefix | Use | Example |
| --- | --- | --- |
| `site-` | Dynamis websites | `site-web` |
| `tpl-` | Templates, marked as template repositories | `tpl-powerbi-project` |
| `lib-` | Reusable internal assets | `lib-powerbi-themes`, `lib-kpi-catalogue` |
| `pbi-` | Power BI client projects | `pbi-<client>-<scope>` |
| `pbi-demo-` | Internal Power BI demos on demo data (presentations, starting points) | `pbi-demo-supply-chain` |
| `fabric-` | Fabric notebooks, pipelines, lakehouses | `fabric-<client>-<scope>` |
| `ops-` | Automation and internal tooling | `ops-deploy` |
| `media-` | Video and design projects | `media-showreel` |

Lowercase, hyphens, no dates. Add topics (`internal`, `client`, `template`, `powerbi`, `fabric`) so repositories can be filtered.

## Visibility and access

- Every repository is **private** unless it is meant to be public (this one, open-source tools).
- Client work lives in our organisation **only when the contract allows it**. Otherwise it stays in the client's own environment (their Azure DevOps or GitHub), and only reusable, client-free material comes back here as a `lib-` or `tpl-` repository.
- Give access through teams, with the least permission needed. External collaborators get access to one repository, never to the organisation.

## Branches and pull requests

- `main` is always releasable. Work on short-lived branches: `feat/…`, `fix/…`, `content/…`, `model/…`.
- Every change reaches `main` through a pull request with passing CI. Keep pull requests small and describe what changes and how it was checked.
- Delete branches after merging.

## Commits

Short imperative subject (≤ 72 characters), blank line, then the why if it is not obvious. Example: `Add fill rate to the KPI dictionary`.

## Data, secrets and personal data

- **Never commit** client data, extracts, `.pbix` files, `.abf` caches, credentials, connection strings with passwords, or `.env` files.
- Secrets go in GitHub Actions secrets or in the client's key vault, never in code.
- If something sensitive is committed by mistake: tell the owner immediately, rotate the secret, then clean the history. Deleting the file in a new commit is not enough.

## Power BI and Fabric

- Save reports as **Power BI Project (`.pbip`)** with the semantic model in **TMDL**: text files that Git can compare and review. Start from `tpl-powerbi-project`.
- Every KPI has one definition, written in `docs/kpi-dictionary.md` next to the model.
- Fabric workspaces sync with Git through Fabric Git integration; `main` maps to the production workspace.
