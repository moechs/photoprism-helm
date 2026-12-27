# Changelog

## 2.0.0
### Added
- Gateway API: HTTPRoute, optional Gateway, HTTPS redirect
- Structured persistence (PVC / existingClaim / raw volume source)
- values.schema.json, unit tests, `helm test`, CI workflow, examples
- ServiceAccount, probes, security contexts, extra env/volumes, init containers, image digest
### Changed
- See UPGRADING.md
### Fixed
- `affinity` / `tolerations` rendered inside `volumeClaimTemplates`
- Config changes did not restart the pod
- `replicaCount: 0` was rendered as 1
