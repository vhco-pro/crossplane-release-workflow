# Crossplane delivery

The diagram shows the path through the review branch.

| ID | Label | Parent ID | Status | Evidence |
| --- | --- | --- | --- | --- |
| call | Calling repository | 1 | documented | `examples/k8s-resources/workflow.yml:21-27` |
| ci | CI job | 1 | documented | `.github/workflows/crossplane.yml:54-85` |
| upload | Workflow artifact | 1 | documented | `.github/workflows/crossplane.yml:99-106` |
| gate | Release job | 1 | documented | `.github/workflows/crossplane.yml:58-69,108-135` |
| cd | CD action | 1 | documented | `.github/workflows/crossplane.yml:137-146` |
| delivery | Release outputs | 1 | documented | `crossplane-cd-action/action.yml:90-108` |

| ID | Source ID | Target ID | Label | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| e0 | call | ci | Call | documented | `.github/workflows/crossplane.yml:54-85` |
| e1 | ci | upload | Upload | documented | `.github/workflows/crossplane.yml:99-106` |
| e2 | upload | gate | Tag only | documented | `.github/workflows/crossplane.yml:58-69,108-135` |
| e3 | gate | cd | Run CD | documented | `.github/workflows/crossplane.yml:137-146` |
| e4 | cd | delivery | Verify | documented | `crossplane-cd-action/action.yml:90-108` |

## Unresolved

The review branches have local execution evidence. A hosted run remains pending.
