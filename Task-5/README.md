# Task 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD
 
GitOps repository: https://github.com/maryoussef149-cell/webapp-gitops
 
## What I did
 
1. Built and loaded the `webapp-api:task5` image into minikube (the `task3` images were kept for the rollback).
2. Added probes to the Helm chart `webapp-stack`:
   - `webapp-api`: startup (`/health`), liveness (`/health`), readiness (`/ready`, set by `app.readinessPath`).
   - `mysql-write` and `mysql-read`: startup, liveness (`mysqladmin ping`) and readiness (`SELECT 1`), all `exec`.
3. Zero-downtime settings on `webapp-api`: `RollingUpdate` (`maxSurge: 1`, `maxUnavailable: 0`), `terminationGracePeriodSeconds: 30`, `preStop` hook (`sleep 5`), and `APP_VERSION` set from the image tag.
4. Added a PodDisruptionBudget `webapp-api` (`minAvailable: 1`).
5. Created the public repo `webapp-gitops` (chart in `charts/webapp-stack`, dev values in `environments/dev/values.yaml`, Application in `argocd/application.yaml`), starting on `task3`.
6. Removed the Task 3 Helm release (MySQL data kept on the hostPath) and installed Argo CD with Helm (pinned chart version `10.20.12`).
7. Created the Argo CD Application `webapp` with automated sync (`prune` and `selfHeal`).
8. Released `task5` by changing `environments/dev/values.yaml` in Git while a loop kept calling the app.
9. Tested self-heal, rolled back with `git revert`, then released `task5` again.
10. Drained a node while the PDB protected the app.
 
## Files in this folder
 
| File | Purpose |
|------|---------|
| `charts/templates/webapp.yaml` | `webapp-api` Deployment + Service with probes, rolling update, preStop |
| `charts/templates/pdb.yaml` | PodDisruptionBudget |
| `charts/templates/mysql-write.yaml`, `mysql-read.yaml` | MySQL with probes |
| `charts/values.yaml` | Chart values (`readinessPath`, `pdb.minAvailable`) |
| `environments/dev/values.yaml` | Dev overrides (image tag, readiness path) |
| `argocd/application.yaml` | Argo CD Application |
 
## Screenshots
 
### Argo CD: Synced and Healthy
![Argo CD UI](images/01-argocd-ui.png)
 
### Probes and zero-downtime settings in the rendered chart
![Helm template](images/02-helm-template.png)
 
### Release `task3` to `task5` (loop terminal, no FAILED line)
![Release loop](images/03-release-loop.png)
 
### Self-heal: `kubectl scale` to 5 is reverted to 2
![Self-heal](images/04-self-heal.png)
 
### Rollback with `git revert`
![Git log](images/05-git-revert.png)
 
### PDB and node drain
![PDB](images/06-pdb.png)
![Drain](images/07-drain.png)
 
### Final verification
![Verify](images/08-verify.png)
 
## Verification
 
| # | Check | Result |
|---|-------|--------|
| 1 | Argo CD Pods | all Running |
| 2 | Application `webapp` | Synced, Healthy |
| 3 | `helm list -n webapp-stack` | empty (Argo CD owns the objects) |
| 4 | App probes | `/ready` and `/health` |
| 5 | Rollout settings | `maxSurge 1`, `maxUnavailable 0` |
| 6 | preStop | `sleep 5` |
| 7 | `/api/info` | `"version": "task5"` |
| 8 | Release loop | no `FAILED` line |
| 9 | Self-heal | back to `2/2` |
| 10 | Git history | release commit and its Revert commit |
| 11 | PDB | `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1` |
| 12 | Drain | Pod moved to another node, node uncordoned afterwards |
| 13 | Data | Task 3 messages still returned by `/api/messages` |
 
## Notes
 
- Answers to what I learned:
  - Readiness removes a Pod from the Service without restarting it. Liveness restarts it. The database is checked only in readiness, never in liveness.
  - `maxUnavailable: 0` kept the old Pods running while the new `task5` Pod could not start (image not loaded yet), so the app stayed up.
  - With `selfHeal: true`, a manual change is reverted, so releases and rollbacks go through Git.
- After the drain, `minikube-m02` ran out of memory (it hosts all MySQL Pods because the PV is pinned to it, plus Argo CD Pods that moved there). It became NotReady, the MySQL Services lost their endpoints and `/ready` failed. I cordoned it, restarted the kubelet, moved the Argo CD Pods away and uncordoned it. The data survived because it is on the hostPath.
 
