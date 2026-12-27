# Upgrading from 1.x to 2.0

## Before you start
1. **Back up** the database and the storage volume.
2. Preview the change with `helm template` or the `helm diff` plugin, and check that the
   StatefulSet `volumes` and `volumeMounts` still point at your data. Chart-created PVCs
   start **empty**; nothing is copied from your old volumes. Keep your `persistence.volumes`,
   or point `existingClaim` / `volume` at the existing data.
3. Do **not** use `--reuse-values` (rendering fails because new defaults are missing).
   Pass your values file with `-f`, or use `--reset-then-reuse-values` (Helm >= 3.14).

```bash
helm repo update
helm upgrade photoprism photoprism/photoprism -n photoprism -f my-values.yaml
```

## What stays the same
- StatefulSet, Service, selector labels and `serviceName`.
- All 1.x value names, including `persistence.volumes`, `volumeMounts` and `volumeClaimTemplates`.
- If you set only `volumes` or `volumeClaimTemplates`, the 1.x default mounts are still applied
  (`originals` with `subPath: photos/family`, and `storage`).
- Database DSN, admin password handling, `existingSecret`.

## Breaking changes
| Change | Action |
|---|---|
| Kubernetes >= 1.25 required; `v1beta1` Ingress removed | Upgrade the cluster first |
| Default NFS volumes (`my.nas.hostname`) removed; PVCs are created instead | None if you set your own volumes |
| `replicaCount > 1` with SQLite is rejected | Use 1, or an external database |
| ConfigMaps/Secret are prefixed with the chart fullname, not the release name | Only matters if something else references them and the release name does not contain `photoprism` (or you use name overrides) |
| `volumeMounts` without any volume source is rejected | Add `volumes` or `volumeClaimTemplates` |

## Behaviour changes (all configurable)
| Setting | 1.x | 2.0 |
|---|---|---|
| ServiceAccount | `default`, token mounted | dedicated, token not mounted (`serviceAccount.automount`) |
| `enableServiceLinks` | `true` | `false` |
| `terminationGracePeriodSeconds` | 5 | 30 |
| Probes | `/`, no startup probe | `/api/v1/status` with startup probe |
| Config changes | manual restart | automatic restart for chart-managed ConfigMaps/Secret; restart manually after editing an external Secret |

The upgrade restarts the pod once.

## Moving from Ingress to Gateway API
Both can be enabled together. Enable `httpRoute`, verify it is `Accepted`, switch DNS,
then set `ingress.enabled=false`.

## Migrating raw volumes to the structured form (optional)
Keep volume names `originals` and `storage`, and carry over any `subPath`:

```yaml
persistence:
  volumes: []
  volumeMounts: []
  originals:
    volume: {nfs: {server: nas.example.com, path: /media}}
    subPath: photos/family   # the 1.x default; omit only if you overrode volumeMounts without it
  storage:
    volume: {nfs: {server: nas.example.com, path: /photoprism}}
```

`volumeClaimTemplates` is immutable on a StatefulSet. If you use it, stay in raw mode.

## Rollback
`helm rollback photoprism <revision>`. PhotoPrism itself is not upgraded by 2.0.0
(same `appVersion` as 1.4.9), so there is no database migration from this chart change.
