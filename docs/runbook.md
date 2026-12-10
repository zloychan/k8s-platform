# Runbook

## Deployment has fewer replicas than requested

- **Symptom:** `kubectl -n checkout-dev get deployment` shows checkout-worker at 3/4 replicas. The fourth pod does not exist.

- **Where the reason was:** `kubectl -n checkout-dev describe rs -l app.kubernetes.io/name=checkout-worker`. ReplicaSet events report `FailedCreate: exceeded quota`.

- **Cause:** The namespace CPU requests quota is 500m. Existing pods consume all 500m, so another pod requesting 100m is rejected by Admission Control.

- **Fix:** Reduce the number of replicas, remove the unnecessary worker Deployment, or request a quota increase through a pull request.

- **Who owns it:** team-checkout owns the application. The platform team owns the namespace resource quota.
