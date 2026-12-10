# Team Onboarding Checklist

## Platform Team

- [ ] Create a dedicated namespace with a team label.
- [ ] Configure ResourceQuota and LimitRange.
- [ ] Configure namespace-scoped RBAC.
- [ ] Create and bind the deployer ServiceAccount.
- [ ] Enforce Pod Security restricted with a pinned version.
- [ ] Deny ingress and egress traffic by default.
- [ ] Allow DNS and required application traffic.
- [ ] Verify team permissions and namespace isolation.
- [ ] Commit platform manifests to Git.

## Product Team

- [ ] Create a dedicated workload ServiceAccount without an API token.
- [ ] Create a Deployment with resource requests and limits.
- [ ] Configure startup, readiness and liveness probes.
- [ ] Configure pod and container security contexts.
- [ ] Configure topology spread constraints.
- [ ] Create a ClusterIP Service.
- [ ] Configure an immutable ConfigMap.
- [ ] Create a PodDisruptionBudget.
- [ ] Verify rollout status and application health.
- [ ] Test allowed and denied network connections.
- [ ] Commit application manifests to Git.

## Permission Checks

Example for team-payments:

`kubectl auth can-i get pods -n payments-dev --as=alice --as-group=team-payments`

Expected: yes.

`kubectl auth can-i get pods -n checkout-dev --as=alice --as-group=team-payments`

Expected: no.

`kubectl auth can-i create deployments -n payments-dev --as=system:serviceaccount:payments-dev:deployer`

Expected: yes.

`kubectl auth can-i get secrets -n payments-dev --as=system:serviceaccount:payments-dev:deployer`

Expected: no.
