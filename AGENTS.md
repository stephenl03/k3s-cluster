# AGENTS.md

Guidance for coding agents working in this repo. The repo is public: keep it
free of secrets, real domains and personal details.

## What this repo is

GitOps source of truth for a single home k3s cluster, reconciled by Flux from
`main`. It started from the k8s-at-home `template-cluster-k3s` template (see
`README.md`), so parts of the README, `provision/`, `tmpl/` and
`configure.sh` describe the original bootstrap rather than the current state.
Changes reach the cluster by merging to `main`, not by `kubectl apply`.

## Layout

| Path | Purpose |
| --- | --- |
| `cluster/base/` | Flux entrypoint: `crds.yaml`, `core.yaml`, `apps.yaml` Kustomizations, `cluster-settings.yaml`, `cluster-secrets.sops.yaml` |
| `cluster/base/flux-system/` | Flux components (`gotk-*.yaml`, generated, do not edit) and chart sources in `charts/helm/` and `charts/git/` |
| `cluster/crds/` | CRDs applied first (cert-manager, external-secrets, metallb, nfd). `prune: false` |
| `cluster/core/` | Infrastructure (depends on crds, `prune: false`): longhorn, cert-manager, external-secrets, external-dns, metallb, traefik config, agent-sandbox, NFD, Intel device plugin, system-upgrade |
| `cluster/apps/` | Workloads (depends on core, `prune: true`), grouped by namespace or category: `default`, `media`, `observability`, `kube-system`, `networking`, `system-upgrade` |
| `cluster/optional/` | Not referenced by any Kustomization, so not deployed |
| `cluster/IMAGE-PINS.md` | How image tag + digest pins are verified and updated |
| `docs/` | Runbooks and recovery notes |
| `.github/` | CI workflows, lint configs, Renovate config |
| `.taskfiles/`, `Taskfile.yml` | go-task tasks (lint, format, pre-commit, flux sync, ansible, terraform) |
| `provision/`, `tmpl/` | Ansible/Terraform bootstrap from the template |

Only directories listed in a parent `kustomization.yaml` are deployed. For
example `cluster/apps/databases/` and `cluster/apps/default/emqx/` exist but
are not wired in.

## Substitution and secrets

- `apps` and `core` use Flux `postBuild.substituteFrom` with the
  `cluster-settings` ConfigMap and the SOPS-encrypted `cluster-secrets` Secret.
  Use `${SECRET_DOMAIN}` for the domain and `${TIMEZONE}` for the time zone.
  Never write the real domain in a manifest, comment or doc.
- Flux substitutes any `${...}`, including inside comments. Escape it or mark
  the resource with `kustomize.toolkit.fluxcd.io/substitute: disabled` (see
  `cluster/apps/default/openshell/kustomization.yaml`).
- In-repo secrets use SOPS + age (`.sops.yaml`): files named `*.sops.yaml`,
  only `data`/`stringData` encrypted. Do not decrypt, edit or re-encrypt them
  unless asked.
- App secrets normally come from Bitwarden via External Secrets. See
  `cluster/core/external-secrets/README.md`. The namespace needs the label
  `external-secrets.io/bitwarden-access: "true"`, and the `ExternalSecret`
  uses a `ClusterSecretStore` (`bitwarden-login`, `bitwarden-fields`,
  `bitwarden-notes`, `bitwarden-attachments`, `bitwarden-ssh`).

## Adding an app

Follow `cluster/apps/default/gramps/` (plain manifests, PR #240) or a
`helm-release.yaml` app such as `cluster/apps/default/atuin/`. Typical files in
`cluster/apps/<group>/<app>/`:

- `namespace.yaml`: a dedicated namespace, with the Bitwarden label if it
  needs secrets.
- `kustomization.yaml`: `namespace: <app>` and the resource list. Then add
  the directory to the parent, for example
  `cluster/apps/default/kustomization.yaml`.
- `external-secrets.yaml`: an `ExternalSecret` with `secretStoreRef` kind
  `ClusterSecretStore`, `target.creationPolicy: Owner`, and `remoteRef.key`
  set to the Bitwarden item ID. Add the annotation
  `secret.reloader.stakater.com/reload: <secret>` on the pod template.
- Workload:
  - Image pinned as `repo:tag@sha256:...` (see `cluster/IMAGE-PINS.md`).
    Add `# yamllint disable-line rule:line-length` if needed.
  - PVCs use `storageClassName: longhorn` and `ReadWriteOnce`. A single
    replica with `strategy: Recreate` when using RWO volumes.
  - Requests and memory limits set.
  - `automountServiceAccountToken: false`, pod
    `seccompProfile: RuntimeDefault`, container
    `allowPrivilegeEscalation: false`. Also `runAsNonRoot`, dropped
    capabilities and `readOnlyRootFilesystem` where the image allows (see
    `gramps/redis.yaml`).
  - Probes on a real health endpoint.
- `ingress.yaml`:
  - A Traefik `Middleware` `lan-only` (`ipAllowList` of RFC 1918 ranges).
  - An `Ingress` with `ingressClassName: traefik` and these annotations:
    - `cert-manager.io/cluster-issuer: letsencrypt-production`
    - `traefik.ingress.kubernetes.io/router.entrypoints: websecure`
    - `traefik.ingress.kubernetes.io/router.middlewares:
      <ns>-lan-only@kubernetescrd`
  - Host `<app>.k8s.${SECRET_DOMAIN}` with a matching `tls` block.
    external-dns (UniFi webhook, `sources: [ingress]`) creates the DNS
    record from the Ingress, so no extra annotation is needed.
- `network-policy.yaml`: allow ingress only from the Traefik pods in
  `kube-system` (`app.kubernetes.io/name: traefik`) on the app port, plus any
  in-namespace paths (for example app to redis).
- Helm apps: put the chart source in `cluster/base/flux-system/charts/helm/`
  (HelmRepository) or define an `OCIRepository` + `chartRef` next to the
  HelmRelease (see `openshell/helm-release.yaml`). Name the file
  `helm-release.yaml` so Renovate's `helm-values` manager finds it.

## Workflow

1. Branch from an up-to-date `main` (`feat/<app>`, `fix/...`, `chore/...`).
2. Commit with conventional commits and a scope, matching `git log`:
   `feat(gramps): deploy Gramps Web at gramps.k8s (LAN only)`,
   `fix(external-dns): ...`, `chore(deps): ...`. Explain the why in the body.
3. Open a PR. Its body lists what changed and how it was validated.
4. Wait for CI, then squash-merge. GitHub appends `(#N)` to the squash subject.
5. Flux applies `main` (GitRepository interval 1m, Kustomizations 10m).

### CI (`.github/workflows/`)

- `lint.yaml`: yamllint with `.github/lint/.yamllint.yaml` on changed YAML.
- `flux-local.yaml`: `flux-local test` on `cluster/base`, plus
  HelmRelease/Kustomization diffs posted as PR comments.
- `lint-markdown.yaml` and `lint-shell.yaml` on changed `.md` and `.sh`.
- `flux-schedule.yaml` opens daily Flux upgrade PRs. Renovate
  (`.github/renovate.json5`) proposes chart, image and digest updates.

### Local validation

```sh
yamllint -c .github/lint/.yamllint.yaml cluster/apps/default/<app>
kubectl kustomize cluster/apps > /dev/null
kubectl kustomize cluster/apps/default/<app> \
  | SECRET_DOMAIN=example.com TIMEZONE=UTC flux envsubst --strict \
  | kubectl apply --server-side --dry-run=server \
      --field-manager=kustomize-controller -f -
```

`yamllint` also works as `uvx yamllint`. The dry run needs cluster access.
Without `--field-manager=kustomize-controller` it reports conflicts with the
fields Flux owns. flux-local runs only in CI
(`ghcr.io/allenporter/flux-local`).

The pre-commit config (`task pre-commit:init`, `task pre-commit:run`) has a
known problem: `Lucas-C/pre-commit-hooks` v1.1.10 (`remove-crlf`,
`remove-tabs`) depends on `python-Levenshtein-wheels`, which does not build on
Python 3.14+. Run the commands above instead, or use an older Python for
pre-commit. Do not bump hook versions as a side effect of other work.

### After merge

```sh
flux reconcile source git flux-system   # or: task flux:sync
flux reconcile kustomization apps --with-source
flux get kustomizations
kubectl -n <ns> get pods,pvc,ingress,externalsecret,certificate
```

Check that the Kustomization is Ready, pods are Running, PVCs are Bound, the
ExternalSecret is `SecretSynced`, the Certificate is Ready and the app's
health endpoint answers over HTTPS.

## Rules

- Never commit plaintext secrets, tokens, kubeconfigs or age keys. Use
  External Secrets or SOPS.
- Use `${SECRET_DOMAIN}` (or `<domain>` in prose). Do not add new IPs,
  hostnames or personal details beyond what is already committed.
- Pin every image by tag and digest. Never use `latest` or a floating tag.
  Keep app upgrades separate from pin-only changes.
- Ingresses are LAN-only (`lan-only` middleware) unless the user asks
  otherwise.
- Keep changes scoped. Do not touch unrelated untracked files in the working
  tree (for example `undionly.kpxe`) or generated Flux files.
- Do not `kubectl apply` cluster state by hand, except for short checks and
  one-off operations the user asked for.

## Gotchas

- Longhorn volumes are `ReadWriteOnce` (2 replicas). Containers that need
  the same volume must share a pod. Gramps runs web + Celery in one pod for
  this reason, with an init container that migrates the DB first. Use
  `Recreate`, not `RollingUpdate`, for RWO workloads.
- There is no volume backup tool (no VolSync or similar) in the repo. Treat
  PVC data as unbacked unless the app has its own backup.
- OpenShell sandbox web services (`openshell/hermes-webapp.yaml`): Traefik
  sends to a plain HTTP/1.1 Service on the gateway and rewrites `Host` to
  `<ns>--<sandbox>--<service>.openshell.localhost`. The gateway then routes to
  the port exposed with `openshell service expose`. The workload pod cannot
  be a backend directly (NetworkPolicy allows only the supervisor).
- The gateway caps pending relays at 32 per sandbox (OpenShell 0.1.10). Over
  HTTP/2 a browser's burst of requests hits the cap and gets 502s, so that
  host uses the `http1-only` TLSOption (ALPN `http/1.1`).
- k3s ships Traefik. Its overrides live in
  `cluster/core/kube-system/traefik-config.yaml` (HelmChartConfig), not in
  `cluster/optional/traefik-helm/`.
- Some tag + digest pairs must change together. See `cluster/IMAGE-PINS.md`.
