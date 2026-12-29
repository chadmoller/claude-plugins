---
name: tofu-apply
version: 1.1.0
description: This skill should be used when the user asks to "apply", "run tofu", "tofu apply", "apply the terraform", "deploy network changes", or wants to run OpenTofu against the opnsense or unifi network layers in this repo. Handles sops credential decryption, the Admin VLAN requirement and KUBE_CONFIG_PATH for the in-cluster state.
---

# Tofu Apply

Run OpenTofu plan/apply for the network layers in this repo (`network/opnsense` or `network/unifi`)
from the laptop. Handles sops credential decryption automatically.

## CI first, laptop as fallback

Since 2026-11-25, `network/` changes go through Gitea Actions: PRs get a `tofu plan` in the job log
(`network.yml`), and a merge to `main` auto-applies (`network-apply.yml`). Changes the gate holds back
(new/changed firewall rules, WireGuard) end with `RESULT gated`; read the plan in the job log, then
dispatch the manual `network-apply` run (see the repo's Claude memory note on tofu apply).

Use this skill's laptop path for a quick `plan`, or when CI can't run (runner down, urgent fix).
If both CI and the laptop would touch the same layer, wait for the CI run to finish: they share one
state lock.

## Prerequisites (check before running tofu)

State lives in a Kubernetes Secret (`tofu-state` namespace, `kubernetes` backend), encrypted
client-side with `TF_VAR_state_passphrase` from each layer's `secrets.sops.env`. So tofu needs:

1. **Admin VLAN.** The K8s API (192.168.130.10:6443) is only reachable from the Admin VLAN
   (192.168.251.0/24). Check with the `check-admin-vlan` skill. If not on it, tell the user and
   **stop and wait** for them to switch; don't retry. A `tofu init`/`plan` that hangs or fails
   with `i/o timeout` on the backend means the wrong network.
2. **`KUBE_CONFIG_PATH`** set to the kubeconfig (`~/.kube/config`). home-manager sets it
   (`nixos/modules/home/default.nix`); in an old shell, export it by hand. The backend ignores
   `KUBECONFIG`.

   ```bash
   echo "${KUBE_CONFIG_PATH:-unset}"   # unset → export KUBE_CONFIG_PATH="$HOME/.kube/config"
   ```

## Credential pattern

Both layers store encrypted credentials (provider keys and the state passphrase) in a
`secrets.sops.env` file one level above the `terraform/` directory. Decrypt and export before
running tofu (`set -a` is required so the variables reach tofu):

```bash
set -a && eval "$(sops --decrypt --output-type dotenv ../secrets.sops.env)" && set +a
```

## Paths

| Layer | Terraform dir | Secrets file | State Secret (`tofu-state`) |
|---|---|---|---|
| OPNsense | `network/opnsense/terraform/` | `network/opnsense/secrets.sops.env` | `tfstate-default-opnsense` |
| UniFi | `network/unifi/terraform/` | `network/unifi/secrets.sops.env` | `tfstate-default-unifi` |

## Workflow

1. **Determine the target layer** from context (e.g. recent edits, user's explicit mention).
   If ambiguous, ask: "Should I apply opnsense, unifi, or both?"

2. **Determine the command**: default to `plan` unless the user explicitly asked to apply.
   For changes that are merged or about to be, suggest the CI path above instead of a laptop apply.

3. **Check the prerequisites** (Admin VLAN, `KUBE_CONFIG_PATH`).

4. For each target layer, run from the repo root:

   ```bash
   cd network/<layer>/terraform
   export KUBE_CONFIG_PATH="${KUBE_CONFIG_PATH:-$HOME/.kube/config}"
   set -a && eval "$(sops --decrypt --output-type dotenv ../secrets.sops.env)" && set +a && tofu <command>
   ```

   Use `-auto-approve` only when the user explicitly said "apply" (not just "plan").

5. **Report** what was created/changed/destroyed. If the plan showed unexpected changes,
   stop and ask before proceeding to apply.

## Error handling

- If sops decryption fails (e.g. missing age key), tell the user and stop. Do not proceed.
- Backend `i/o timeout` / connection refused: wrong VLAN. Ask the user to switch, then wait.
- Backend auth or "no configuration" errors: `KUBE_CONFIG_PATH` unset or pointing at the wrong file.
- State decryption error: `TF_VAR_state_passphrase` missing from the env (the sops step didn't run
  or didn't export). Never remove the `enforced` encryption setting to get past it.
- **A plan that wants to create every resource means tofu can't see the state.** Never apply it.
  Check the backend/passphrase first; DR steps are in `network/docs/tofu-state.md`.
- State lock held: another run (often CI) is going. Wait for it. Only `tofu force-unlock <id>`
  after confirming nothing else is running.
- If tofu plan shows changes the user didn't ask for, surface them and ask before applying.
- If tofu apply fails mid-way, show the error and do not retry automatically.
