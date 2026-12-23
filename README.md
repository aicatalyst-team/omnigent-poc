# Omnigent on OpenShift with OpenShell POC

[Omnigent](https://omnigent.ai/) is a meta-harness for AI agents.

In this POC we are running it on OpenShift using OpenShell for sandboxing the agents.

The demo folder contains the demo material.

Video Demo [link](https://drive.google.com/file/d/1pBVeMpGJ6WSRzDa9hBwcAi3kjqnwZdWa/view?usp=drive_link).

## Dockerfile

This is a custom OpenShell compliant UBI10 based image with:

* Installation of:
  * Codex
  * ClaudeCode
  * Antigravity
  * OpenCode
  * GH command
* a custom OpenShell policy to allow access to these harnesses
* opencode configuration to a local Lite Maas instance (in [opencode.json](./images/opencode.json)) It's just an example, ignore it if you don't need it
* Includes python WebSocket package > v15

This is pushed to `quay.io/aicatalyst/omnigent-host-openshell`.

### Build

To build it you first have to build the `host-openshell` target on Omnigent Dockerfile from where you have it checked out:

```
docker build -t omnigent-host-openshell-base:latest --target host-openshell -f deploy/docker/Dockerfile .
```



Then build this local image:

```
docker build -t omnigent-host-openshell:latest -f images/Dockerfile . 
```

and tag and push it as necessary

## Deployment

> OpenShell needs to be deployed first, with profiles and providers configured. See [OPENSHELL.md](./docs/OPENSHELL.md).

Please deploy on OpenShift with the accompanying Kustomize at the `scShiftShell` branch of the `https://github.com/aicatalyst-team/omnigent` fork:

[https://github.com/aicatalyst-team/omnigent/tree/scShiftShell](https://github.com/aicatalyst-team/omnigent/tree/scShiftShell)

with `kubectl apply -k deploy/kubernetes/overlays/openshift-openshell/`.

The Kustomize deploys:

* `quay.io/aicatalyst/omnigent-host-openshell:latest` (from above) as the sandbox container
  * referenced in `server-confg.yaml`

### Server Configuration

Inside the Kustomization, the `server-config.yaml` controls how Sandboxes are created by Omnigent.

It sets:

* the sandbox provider: `openshell`
* Optionally a list of OpenShell (credential) `providers`
* Optionally a `node_selector`
* Optionally configuration of the runtime class (default `runc`)
* Optionally an OpenShell `workspace` to create sandboxes in
  * Note the OpenShell `providers` must be in the same `workspace`.
* The name of the `image` for new sandboxes: `quay.io/aicatalyst/omnigent-host-openshell:latest` in our case.
