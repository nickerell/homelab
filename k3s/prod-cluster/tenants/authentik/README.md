# Authentik

[Authentik](https://goauthentik.io/) is an open-source identity provider (IdP)
that exposes native OIDC and LDAP. It provides SSO for Harbor and other homelab
components.

## Files

| File | Purpose |
|------|---------|
| `namespace.yaml` | `authentik` namespace |
| `helm-repository.yaml` | `HelmRepository` pointing to `https://charts.goauthentik.io` |
| `helm-release.yaml` | Deploys Authentik with bundled PostgreSQL + Redis |
| `secrets.yaml` | **SOPS-encrypted** Secret holding `AUTHENTIK_SECRET_KEY` |

## Prerequisites (SOPS + age)

This repo uses [Mozilla SOPS](https://github.com/getsops/sops) with
[age](https://github.com/FiloSottile/age) to encrypt secrets before committing
them to Git. Flux decrypts them in-cluster.

### 1. Install `age` and `sops` locally

```bash
# macOS
brew install age sops

# Linux (Debian/Ubuntu)
# age: https://github.com/FiloSottile/age/releases
# sops: https://github.com/getsops/sops/releases
```

### 2. Generate an age keypair

```bash
# This creates key.txt containing BOTH public and secret keys.
age-keygen -o key.txt
```

### 3. Create the cluster-side decryption secret

```bash
kubectl create secret generic sops-age \
  --namespace flux-system \
  --from-file=age.agekey=./key.txt
```

### 4. Update `.sops.yaml` with your public key

Open the repo-root `.sops.yaml` and replace `<AGE_PUBLIC_KEY_HERE>` with the
public key printed by `age-keygen` (the line starting with `age1...`).

### 5. Set the real secret value and encrypt it

```bash
# Edit the plaintext secret (this will open your $EDITOR)
sops k3s/prod-cluster/tenants/authentik/secrets/authentik-secrets.yaml
```

Change `AUTHENTIK_SECRET_KEY` to a 50+ character random string, save, and
quit. `sops` encrypts automatically on save.

> **Alternative:** edit normally, then encrypt manually:
> ```bash
> # Edit first
> vi k3s/prod-cluster/tenants/authentik/secrets/authentik-secrets.yaml
> # Then encrypt in-place
> sops --encrypt --in-place k3s/prod-cluster/tenants/authentik/secrets/authentik-secrets.yaml
> ```

### 6. Commit and push

```bash
git add .sops.yaml k3s/prod-cluster/tenants/authentik/
git commit -m "add authentik with sops-encrypted secrets"
git push
```

## After Flux syncs Authentik

1. **Browse to** `https://auth.home` and complete the initial setup flow.
2. **Log into the admin interface.**
3. **Create an OIDC provider for Harbor**

   Admin interface → Applications → Providers → Create → **OAuth2/OpenID Provider**
   - Name: `harbor`
   - Client type: Confidential
   - Redirect URIs: `https://harbor.home/c/oidc/callback`
   - Save → copy **Client ID** and **Client Secret**

4. **Create a group (optional)**

   Directory → Groups → Create: `harbor-admins`
   Add users to it.

5. **Map the group claim**

   Customization → Property Mappings → `authentik default OAuth Mapping: OpenID 'groups'`
   Ensure it returns group names without a leading slash so Harbor can read them.

6. **Wire Harbor**

   Harbor UI (Administration → Configuration → Authentication):

   | Field | Value |
   |---|---|
   | Auth Mode | OIDC |
   | Primary Auth Mode | off |
   | OIDC Provider Name | `Authentik` |
   | OIDC Endpoint | `https://auth.home/application/o/harbor/` |
   | OIDC Client ID | _(from provider)_ |
   | OIDC Client Secret | _(from provider)_ |
   | OIDC Scope | `openid,profile,email,groups` |
   | OIDC Group Claim Name | `groups` |
   | OIDC Admin Group | `harbor-admins` |
   | Verify Certificate | off |
   | Automatic onboarding | on |

## Adding more applications

Create a new Application + Provider in Authentik for each service.

| Service | Typical Redirect URI |
|---|---|
| Grafana | `https://grafana.home/login/generic_oauth` |
| Argo CD | `https://argocd.home/auth/callback` |

## Backup

Authentik stores everything in PostgreSQL. The PVC `authentik-postgresql-0`
holds your users, applications, and provider configs. Back it up alongside your
other cluster PVCs.
