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

## Flags and config keys in use
| Key | Where | Meaning |
|---|---|---|
| `nice_score.engine` | nice-score | `v1` legacy rules, `v2` scoring v2 |
| `nice_score.nice_threshold` | nice-score | Nice iff score is at least this value |
| `nice_score.positive_category_cap` | nice-score | Cap on the sum of positive points per category |
| `nice_score.parent_report_weight` | nice-score | Weight of `parent_report` events; absent means 1.0 |
| `child_registry.api_versions_served` | child-registry | API versions the registry answers on |
| `child_registry.alias_resolution` | child-registry | Which alias rows resolve to a canonical child |
| `wish_intake.parent_validation` | wish-intake | Letters submitted by a parent must be validated before they count |
| `wish_intake.wishes_counted_top` | wish-intake | Number of distinct gifts considered per child |
| `wish_intake.premium_quantity_cap` | wish-intake | Quantity limit for premium gifts |
| `wish_intake.registry_api`, `gift_handover.registry_api` | wish-intake, gift-handover | child-registry API version called |
| `gift_handover.nice_score_endpoint` | gift-handover | nice-score endpoint called for the classification |
| `gift_handover.premium_allocation` | gift-handover | Allocation rule set for premium gifts |
| `gift_handover.handoff_cutoff` | gift-handover | Last day on which inbound stock counts |
| `gift_handover.chimney_less_delivery` | gift-handover | Chimney-less delivery mode (1.7.0 and later) |
