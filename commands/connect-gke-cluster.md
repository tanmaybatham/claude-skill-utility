---
description: Connect to a GKE Kubernetes cluster by cluster name and verify the connection
argument-hint: [cluster-name]
---

Connect to a GKE cluster by running the following steps.

0. Determine the cluster name, in this priority order:
   1. The argument passed to this command: `$ARGUMENTS` (if non-empty)
   2. The `KUBE_CLUSTER` environment variable (check with `echo "$KUBE_CLUSTER"`)

   If neither is set, do NOT guess or pick a default. Run `kubectl config get-contexts -o name`, show the list to the user, and ask which cluster to use. Stop until they answer.

1. Resolve the cluster name to a kubectl context. GKE contexts are named `gke_<project>_<location>_<cluster-name>`, so list them with:
```
kubectl config get-contexts -o name
```
   Pick the context whose last `_`-separated segment equals the cluster name exactly (or that equals the input exactly, if the user gave a full context name).
   - If exactly one matches, call it `<context>`.
   - If several match (same cluster name in different projects/locations), show the matches and ask the user which one.
   - If none match, say so, show the available contexts, and stop.

2. Switch the kubectl context:
```
kubectl config use-context <context>
```

3. Verify the connection and show cluster info:
```
kubectl cluster-info
```

4. Show the current context to confirm:
```
kubectl config current-context
```

Report the cluster name, the resolved context, where the name came from (argument, env var, or user choice), the cluster control plane URL, and confirm the connection is successful.
