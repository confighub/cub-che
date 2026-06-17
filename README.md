# che — ConfigHub Enterprise

`che` is a [`cub`](https://docs.confighub.com) plugin that installs and operates
**ConfigHub Enterprise (CHE)**. Run it as `cub che <command>`.

This repository publishes the released `che` binaries. The plugin stands up the
full ConfigHub stack — API/UI, OCI registry, bridgeworker, Postgres, and Keycloak
as the identity backend — on a local [kind](https://kind.sigs.k8s.io) cluster, on
AWS/EKS, or on an existing Kubernetes cluster.

## Install

```sh
cub plugin install confighub/cub-che           # latest
cub plugin install confighub/cub-che@v0.1.2     # pin a version
cub che version
```

To upgrade later:

```sh
cub plugin upgrade che
```

## Quick start (local)

Needs a running Docker and [kind](https://kind.sigs.k8s.io).

```sh
# Make the local hostnames resolve (adds them to /etc/hosts; uses sudo)
cub che setup

# Stand up ConfigHub on a local kind cluster named "che"
cub che install --ghcr-username <you> --ghcr-token <token>

# Check it's up, then open the UI (accept the self-signed cert)
cub che status
cub che console
```

`cub che install` targets local kind by default. The `cub che aws …` and
`cub che kube …` groups install to EKS and to an existing cluster.

A GHCR token with `read:packages` is needed to pull the ConfigHub container
images during install. Save it once with `cub che config set ghcr-token <token>`.

## What you get

A cluster running the whole stack, served with a self-signed certificate (local
mode) at:

| URL | What |
| --- | --- |
| `https://hub.confighub.local/` | ConfigHub UI + API |
| `https://oci.hub.confighub.local/` | OCI registry |
| `https://keycloak.confighub.local/` | Keycloak |

## Documentation

- ConfigHub docs: <https://docs.confighub.com>
- `cub che <command> --help` for any command.
