# Secrets the cluster needs that Git does not hold

Every Secret below must exist in the cluster before the workload that uses it can start.
None of them is in this repo, on purpose.

| Secret | Namespace | Keys | Used by | Who owns the value | Where the value is kept |
| --- | --- | --- | --- | --- | --- |
| `checkout-db` | `checkout-dev` | `password` | Deployment `checkout`, env `DB_PASSWORD` | team-checkout | Typed in by hand with `kubectl create secret` |

(Two sentences in your own words: what has to happen before checkout can start on a rebuilt cluster,
and who does it.)