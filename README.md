# demo-fuego-devops

The [fuego-devops](https://github.com/gofuego/fuego-devops) demo: the
infrastructure repo of **Acme Parcel**, a fictional parcel-tracking platform,
scanned and rendered as an interactive site — zero config, nothing written
back to the repo.

**Live site:** [gofuego.github.io/demo-fuego-devops](https://gofuego.github.io/demo-fuego-devops/)

The repo exercises everything the scanner understands:

- **Dockerfiles** — two multi-stage builds (`services/api`, `services/worker`)
- **Kustomize** — a base plus `staging`/`production` overlays; only the leaf
  overlays render (`kustomize build`), so every resource is documented under
  its real namespace with the environment's actual replicas and patches
- **Helm** — a small `notifier` chart, rendered with `helm template`
- Deployments, StatefulSet + headless Service, ConfigMap, Ingress → the
  per-namespace **overview**, the **architecture diagram**, a page per
  resource, and the **by-kind** taxonomy

Render it locally (kustomize and helm optional — the scanner degrades
gracefully without them):

```bash
go run github.com/gofuego/fuego-devops/cmd/fuego-devops@latest -site-name "Acme Parcel Infrastructure" . serve
```

The manifests trace the decisions in
[demo-fuego-adr](https://github.com/gofuego/demo-fuego-adr) (the api/worker
split, Postgres, Kustomize overlays); the platform's agent workspace lives in
[demo-fuego-dotclaude](https://github.com/gofuego/demo-fuego-dotclaude).
