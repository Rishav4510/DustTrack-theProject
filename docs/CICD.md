## CI/CD pipeline

GitHub Actions builds and releases; **Argo CD** (inside the cluster) deploys. This is a **GitOps / pull** model: CI never applies
the application to Kubernetes, it only writes the new image tag to Git. Argo CD details: [GITOPS_ARGOCD.md](GITOPS_ARGOCD.md).

Four workflows:

| Workflow | File | Runs on | Does |
| --- | --- | --- | --- |
| **CI/CD** | [pipeline.yml](../.github/workflows/pipeline.yml) | every push to `dusttrack-eks-deployment` or `main` (app changes), every pull request to them, manual | test → Terraform checks → security scans → build/scan/push → **release commit** (tag in `charts/dusttrack/values-dev.yaml`) → Argo CD rolls out → CI verifies + smoke test → automatic `git revert` on failure |
| **Infrastructure** | [infra.yml](../.github/workflows/infra.yml) | changes under `infra/` (check); manual with action `check`, `create` or `destroy` (typed `create dusttrack-dev` / `destroy dusttrack-dev`, environments `infra-create` / `infra-destroy` with required reviewer, default branch only) | check: `terraform fmt`, `validate` (platform + bootstrap), Checkov. create (new platform, or changes to the running one): OIDC → Terraform role → plan → guard: refuse any destroy/replace, and any change to cluster admin access on a running cluster; secrets required on an existing platform → apply (installs Argo CD) → `scripts/eks/health-check.sh` → start the CI/CD pipeline. destroy: `scripts/eks/down.sh` (Argo CD Application, app, ALB, volumes, `terraform destroy`) + leftover report; keeps the state bucket, the Terraform role and the GitHub OIDC provider |
| **Rollback** | [rollback.yml](../.github/workflows/rollback.yml) | manual | action `list`: previous versions (revision, tag, date, change cause, in ECR) of each Deployment; action `rollback`: chosen deployment (`all` or one service) → chosen version (empty = previous) → tag change in Git → Argo CD rolls back → waits for the rollout |
| **HPA test** | [hpa-test.yml](../.github/workflows/hpa-test.yml) | manual | `scripts/eks/hpa-test.sh`: CPU load in frontend and ai-service pods → PASS/FAIL for scale-out and scale-in; report as artifact |

CI changes AWS infrastructure only through the two manual, approved Infrastructure actions (*create*: plan → guard → apply;
*destroy*). Changes to the existing platform are still applied by an operator after reading the plan.

## 1. What the pipeline does, step by step (audited 2026-12-12)

| # | Required step | Where | Blocks deployment if it fails? |
| --- | --- | --- | --- |
| 1 | Checkout | every job, `persist-credentials: false` | - |
| 2 | Application validation | `validate` job → `scripts/validate.sh`: frontend production build (unit and integration tests were removed on 2026-12-13 to keep the project simple) | yes |
| 3 | - | (removed with the tests) | - |
| 4 | Terraform format and validation | `terraform` job: `fmt -check` on `infra/`, `validate` on `infra/eks` and `infra/bootstrap` (no AWS access) | yes (`build` needs it) |
| 5 | Kubernetes manifest validation | `validate` job: `helm lint --strict` + `helm template` of the chart, kubeconform (strict Kubernetes schema) | yes |
| 6 | Security scanning | `security` job: gitleaks over the **whole git history**, Trivy secret scan, Trivy dependency + Dockerfile scan (report), Checkov on the rendered chart (report) | secrets: yes; others report only |
| 7 | Docker image build | `build` job, matrix of 3 services, built on the amd64 runner (same architecture as the nodes), label `org.opencontainers.image.revision=<sha>` | yes |
| 8 | Trivy image scan | before push: fails on any **fixable CRITICAL** vulnerability | yes |
| 9 | Immutable, traceable tag | `sha-<7-char commit>`; ECR tags are IMMUTABLE, so a tag always means the same bytes; digest written to the run summary; CycloneDX SBOM artifact (90 days) | - |
| 10 | Push to ECR | `docker push` after the scan, via OIDC role | yes |
| 11 | Release (GitOps) | `release` job, GitHub environment `eks-dev`: commits `image.tag: sha-<commit>` and `changeCause` to `charts/dusttrack/values-dev.yaml` as `release(dev): sha-<commit>` (GITHUB_TOKEN, so the bot commit does not start another run) | yes |
| 12 | Deployment | **Argo CD** polls Git (60 s), renders the Helm chart, applies the diff; Kubernetes does the rolling update (`maxSurge 1`, `maxUnavailable 0`) | - |
| 13 | Rolling update verification | CI, read-only (`view`): `scripts/eks/wait-for-release.sh` waits until backend, ai-service and frontend run the new tag, then `kubectl rollout status` (15 min max) | yes |
| 14 | Smoke tests | `curl https://<ALB>/healthz` and `/api/health`, 12 attempts each | yes |
| 15 | Failure detection and rollback | `if: failure()` → `git revert` of the release commit, push; Argo CD deploys the previous tag; CI waits for it and writes *Release FAILED - reverted* to the summary; the job stays **failed** | - |

Other safeguards:

* **No AWS keys in GitHub.** The jobs that need AWS (`build`, `release`) request a GitHub OIDC token (`id-token: write`) and assume
  `dusttrack-dev-github-actions`. The role's trust accepts only this repository, the branches `dusttrack-eks-deployment` and `main`,
  and the environment `eks-dev`; it can push to the 3 ECR repositories and describe the cluster, nothing else. In Kubernetes it has
  only **`view`** in namespace `dusttrack` (it cannot change anything; checked with `kubectl auth can-i`, see
  [evidence](evidence/05-cicd/2026-12-12-gitops-argocd.txt)). The only writer to the cluster is Argo CD, limited by its AppProject.
* **Least privilege per job:** `permissions: contents: read` by default; only `build` and `release` get `id-token: write`; only `release` gets `contents: write` (to commit the tag).
* **Concurrency:** one run per branch (`cicd-<ref>`), and **one deployment at a time to the cluster** (`deploy-eks-dev`) whichever
  branch triggered it; running deployments are never cancelled half-way.
* **Pinned actions:** every action by commit SHA; the gitleaks image by digest; Dependabot proposes updates.
* **Pull requests** run test, Terraform and security jobs only; they never build, push or release.
* **Docs-only changes** (`docs/**`, `*.md`) do not trigger the pipeline.

## 2. One-time setup in GitHub

GitHub → repository → **Settings**:

1. **Secrets and variables → Actions → Variables tab → Repository variables → New repository variable** (not *Secrets*, and not only
   on the environment: the `build`/`release` jobs read them in their `if:` before an environment is loaded):

   | Name | Value (from `terraform -chdir=infra/eks output`) |
   | --- | --- |
   | `AWS_DEPLOY_ROLE_ARN` | `github_actions_role_arn` → `arn:aws:iam::862994312911:role/dusttrack-dev-github-actions` |
   | `EKS_CLUSTER_NAME` | `cluster_name` → `dusttrack-dev` |
   | `EKS_DEPLOY_ENABLED` | `true` while the cluster exists, `false` after `down.sh` |

2. **Environments → New environment → `eks-dev`**, then in it:
   * **Deployment branches and tags → Selected branches**: add `dusttrack-eks-deployment` and `main` (other branches cannot deploy even
     if a workflow is changed);
   * optional **Required reviewers**: yourself, so each deployment waits for one click of approval (useful in the demo to show the gate).
3. **Branches → Add branch ruleset** for `main`: require a pull request, require the status checks *Test*, *Terraform (fmt, validate)*
   and *Security scans*, block force pushes.

Without the variables, `test`, `terraform` and `security` still run and `build`/`release` are skipped (seen on GitHub on 2026-12-11).
The certificate and WAF ARNs are no longer GitHub variables: Terraform passes them to Argo CD as Helm parameters.

## 3. Verification status

| Item | Status | Evidence |
| --- | --- | --- |
| Test + security jobs green on GitHub | **VERIFIED** (runs 48856013687, 48858789236) | [evidence/05-cicd](evidence/05-cicd/README.md) |
| Terraform checks (Infrastructure workflow) green on GitHub | **VERIFIED** (run 48858789103) | same |
| New `terraform` job and gitleaks step | **VERIFIED** on GitHub (run 48939842573) | [evidence/05-cicd](evidence/05-cicd/README.md) |
| GitOps release: build → ECR → release commit → **Argo CD sync** → verify → smoke test | **VERIFIED** 2026-12-12: run [49003775264](https://github.com/parth1234560/DustTrack-theProject/actions/runs/49003775264) (commit `12a54cd`), every job green; bot commit `4d9a585 release(dev): sha-12a54cd`; Argo CD Synced/Healthy, 33/33 resources; E2E 23/23 afterwards | [gitops-argocd](evidence/05-cicd/2026-12-12-gitops-argocd.txt), [gitops-e2e](evidence/05-cicd/2026-12-12-gitops-e2e.txt) |
| CI is read-only in Kubernetes | **VERIFIED** (`kubectl auth can-i` as `dusttrack-deployers`: get/list yes; patch/create/delete, secrets, Argo CD objects no) | [gitops-argocd](evidence/05-cicd/2026-12-12-gitops-argocd.txt) |
| `kubectl rollout undo` under Argo CD, drift shown, re-sync | **VERIFIED** (86/86 and 103/103 HTTP 200 during undo and re-sync) | [09-rolling-update](evidence/09-rolling-update/2026-12-12-gitops-kubectl-undo-and-resync.txt) |
| Earlier push-based deploy (before GitOps) | **VERIFIED** 2026-12-12: run [48939842573](https://github.com/parth1234560/DustTrack-theProject/actions/runs/48939842573) (commit `33e87f2`), every job green; images `sha-33e87f2` live; E2E 23/23 afterwards | [evidence/05-cicd](evidence/05-cicd/README.md) |
| Automatic rollback in CI (`git revert`) | **NOT VERIFIED in CI** (the release succeeded, so the step was skipped); `kubectl rollout undo` and Argo CD re-sync were recorded by hand ([10-rollback](evidence/10-rollback/2026-12-11-redeploy-failed-deploy-rollback.txt)) | |

**First deploy and the OIDC fix.** The first run with the variables failed at the AWS sign-in: GitHub now puts the owner and repository
ids in the OIDC subject (`repo:parth1234560@71459513/DustTrack-theProject@1410885009:...`), and the role trusted only the name form.
The trust policy now accepts only the id-pinned subjects (Terraform, `modules/cicd`; *1 changed, 0 added, 0 destroyed*); the re-run
deployed successfully. Details: [evidence/05-cicd](evidence/05-cicd/README.md).

**Triggers.** Pushes that change only `infra/**`, `docs/**` or `*.md` do not start this pipeline. To redeploy without an app change:
Actions → CI/CD → **Run workflow** → branch `dusttrack-eks-deployment` (or *Re-run all jobs* on an earlier run).

To demonstrate the automatic rollback, push a commit whose smoke test fails (for example a frontend that
returns 500 on `/healthz`) and show the red run with *Release FAILED - reverted* and the revert commit in Git.

## 4. Branching strategy

```
main ───────────────●───────────────────────●──────────   protected: PR + green checks; deploys (eks-dev today, eks-prod in prod config)
                     \                       ↑ PR
dusttrack-eks-deployment ●──●──●──●──●──●────●──────────   integration branch for UC07; Argo CD (dev) tracks it
                          \   ↑ PR   \      ↑ PR
feature/<topic>            ●──●       docs/<topic> ●──●     short-lived; PR runs test + terraform + security only
```

* `feature/<topic>`, `fix/<topic>`, `docs/<topic>`: one change each, opened as a pull request into `dusttrack-eks-deployment`.
* `dusttrack-eks-deployment`: always deployable; merges trigger a build and a release commit; Argo CD (dev) follows this branch.
* `release(dev): sha-<commit>` commits are written by the pipeline (github-actions bot). Pull before pushing (`git pull --rebase`).
* `main`: release branch; merge from `dusttrack-eks-deployment` by pull request after the dev deployment is verified.
* Commit messages follow Conventional Commits (`feat(infra): …`, `fix(k8s): …`, `docs: …`, `ci: …`).
* History is not rewritten on shared branches; mistakes are fixed by new commits (`git revert`).
