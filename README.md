# santaops-gitops

Environment configuration and deployment history of the fictional Digital Workshop (SantaOps training simulation; no real customer, company or person is depicted).

This repository records what is deployed where. Application code lives in `santaops-services`; a tag there is only a candidate until a commit here points an environment at it.

## Layout
| Path | Content |
|---|---|
| `base/` | Configuration shared by all environments, one file per service |
| `environments/dev/`, `environments/prod/` | One file per service: deployed version, the services tag and commit it resolves to, and the environment's config and flags |
| `releases/` | Release notes (`rel-YYYY-MM-DD`) and operational notes |
| `catalog-info.yaml` | Service ownership record |

## Reading an environment file
- `source.tag` and `source.commit` identify the code and tests in `santaops-services`.
- `config` is applied on top of `base/` and on top of the code defaults of that tag. A key that is absent means: use the default.
- The date of a deployment is the date of the commit that changed the file. Release notes describe intent; they are not deployment evidence.
- Prod deployments carry a tag `rel-YYYY-MM-DD` on the deploying commit. Rollbacks are ordinary commits (`git log -- environments/prod`).
