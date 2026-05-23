# Secrets Policy

No plaintext Talos configs, kubeconfigs, vSphere credentials, Cloudflare
tokens, or SOPS/age private keys are committed to Git.

## Storage targets

| Material                  | Where                                          |
| ------------------------- | ---------------------------------------------- |
| Talos machine secrets     | SOPS-encrypted in repo, or password manager    |
| Talos generated configs   | Private repo only, encrypted before commit     |
| kubeconfigs               | Local secure storage or SOPS-encrypted in repo |
| vSphere credentials       | Password manager or GitHub Actions secrets     |
| Cloudflare API token      | Password manager or GitHub Actions secrets     |
| age private key           | Local machine + secure offline backup          |

## Forbidden

- Plaintext `talosconfig` in any repo, public or private
- Plaintext `kubeconfig` in any repo
- vCenter password in `*.tfvars` (use env vars or a secret store)
- Cloudflare token in any YAML committed to Git
- SOPS/age private key in any repo

## Mechanisms

- **SOPS + age** for encryption-at-rest of any secret material that must
  live in Git
- **`.gitignore`** at the repo root blocks `talos/*/generated/`,
  `talos/*/secrets/`, `*.talosconfig`, `*.kubeconfig`, and age private
  keys by default (see `.gitignore`)
- **Pre-commit checks** (added in a later phase) scan for known secret
  patterns before push

## Process

1. Generate Talos secrets locally: `talosctl gen secrets`.
2. Encrypt with SOPS using the age public key before committing.
3. Decrypt locally only when running `talosctl apply-config` or similar.
4. Rotate any secret immediately if it ever lands unencrypted in a
   commit, even if force-pushed away. Treat the credential as
   compromised — Git history is forever for anyone who pulled.

## Repository visibility

The repository stays **private** until secrets handling is verified clean.
Publishing cluster configs publicly is not transparency; it is publishing
your house keys with syntax highlighting.
