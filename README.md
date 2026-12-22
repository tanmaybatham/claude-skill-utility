# gke-tools

Claude Code plugin providing `/gke-tools:connect-gke-cluster`.

## Choosing the cluster
Pass the GKE **cluster name**; the command finds the matching kubectl context
(`gke_<project>_<location>_<cluster-name>`).

Priority order:
1. Argument: `/gke-tools:connect-gke-cluster my-cluster`
2. Env var:  `KUBE_CLUSTER` (e.g. set in `~/.claude/settings.json` under `"env"`, or your shell profile)
3. Neither set: the command lists your contexts and asks you to pick one (no default).

If the same cluster name exists in several projects/locations, you'll be asked which one.
List your available contexts with `kubectl config get-contexts`.

## Install
Local test:   `claude --plugin-dir <path-to-clone>`
Via git:      push this folder to a repo, then `/plugin marketplace add <repo>` and `/plugin install gke-tools`

Requires `kubectl` with access to the target cluster.
