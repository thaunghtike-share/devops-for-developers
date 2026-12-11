# HashiCorp Vault — KV Secrets Engine CLI Lab

**DevOps Bootcamp | Vault Video 4**  
**Topic:** Manage KV v2 secrets with Vault CLI  
**Environment:** macOS, local Vault server, Integrated Storage (Raft)  
**Estimated duration:** 10–12 minutes

## 1. Lab prerequisites

This lab continues from the earlier videos. You should already have:

- Vault installed and initialized on your local machine.
- A local Vault server configured in `~/vault-lab/vault.hcl`.
- Your **Unseal Key shares** and **Initial Root Token** stored securely.
- A **KV version 2** secrets engine mounted at `kv/` (enabled in the previous video).

> **Lab only:** The sample credentials below are fake. Never expose actual Unseal Key shares, Root Tokens, or production passwords in screenshots, videos, terminals, or Git repositories. The local HTTP configuration is not for production.

## 2. Start the Vault server

**Terminal 1** — keep this terminal open:

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

**Terminal 2** — point the CLI to the local server:

```bash
export VAULT_ADDR="http://127.0.0.1:8200"
vault status
```

If `Sealed` is `true`, unseal using the required number of **different** Unseal Key shares. For the earlier lab's default Shamir setup, enter **3 of 5 shares**:

```bash
vault operator unseal
vault operator unseal
vault operator unseal
```

Each command prompts for a key share (input hidden). **Do not** initialize the already initialized Vault again. Confirm `Sealed` is `false`:

```bash
vault status
```

If status reports `HA Mode: standby` and no active node, investigate the server's readiness before continuing.

## 3. Log in with Vault CLI

```bash
vault login
```

Enter the **Initial Root Token** at the prompt. For this local training lab only; real environments should use appropriately scoped authentication and policies.

Verify the KV v2 mount exists:

```bash
vault secrets list -detailed
```

Look for the `kv/` path with `Type: kv` and `version:2` in its options. If it already exists, **do not enable it again**.

## 4. Create a secret — `vault kv put`

Use a separate CLI demo path, leaving the previous Web UI demo (`myapp/db`) unchanged.

```bash
vault kv put -mount=kv myapp/cli-demo \
  DB_USERNAME=admin \
  DB_PASSWORD=Password123
```

**Expected:** The CLI reports `created_time` and `version: 1`.

- **KV mount path:** `kv/`
- **Secret path inside the mount:** `myapp/cli-demo`
- **Full logical path:** `kv/myapp/cli-demo`

> `vault kv put` writes a whole new version. If the path already exists, keys omitted from the new `put` are **not** automatically preserved. For changes to selected keys, use `vault kv patch`.

## 5. Read a secret — `vault kv get`

```bash
vault kv get -mount=kv myapp/cli-demo
```

Read only a specific field:

```bash
vault kv get -mount=kv -field=DB_USERNAME myapp/cli-demo
```

## 6. Update only one field — `vault kv patch`

Keep `DB_USERNAME` and change only `DB_PASSWORD`:

```bash
vault kv patch -mount=kv myapp/cli-demo \
  DB_PASSWORD=NewPassword456
```

Read the latest version:

```bash
vault kv get -mount=kv myapp/cli-demo
```

**Expected:** `version: 2`, with `DB_USERNAME=admin` still present and `DB_PASSWORD=NewPassword456`.

> This updates the secret **stored in Vault**; it does not automatically change any real database user's password.

## 7. Inspect version history

View version metadata:

```bash
vault kv metadata get -mount=kv myapp/cli-demo
```

Read the original version:

```bash
vault kv get -mount=kv -version=1 myapp/cli-demo
```

Read the newer version:

```bash
vault kv get -mount=kv -version=2 myapp/cli-demo
```

**Expected:** Version 1 contains `Password123`; version 2 contains `NewPassword456`.

## 8. Soft-delete an older version and restore it

Delete **version 1**, not the current version 2:

```bash
vault kv delete -mount=kv -versions=1 myapp/cli-demo
```

Inspect the history:

```bash
vault kv metadata get -mount=kv myapp/cli-demo
```

Version 1 now has deletion metadata. It cannot be read normally while deleted. The current version 2 remains available.

Restore the old version:

```bash
vault kv undelete -mount=kv -versions=1 myapp/cli-demo
```

Confirm version 1 can be read again:

```bash
vault kv get -mount=kv -version=1 myapp/cli-demo
```

**Important:** Undelete restores access to version 1 but **does not** make version 1 the latest version. The latest version is still version 2.

## 9. Quick recap

| CLI command | Purpose |
| --- | --- |
| `vault login` | Authenticate to Vault |
| `vault kv put` | Create or replace a secret with a new version |
| `vault kv get` | Read a secret or specific version |
| `vault kv patch` | Update selected fields without replacing the others |
| `vault kv metadata get` | Inspect version history and metadata |
| `vault kv delete -versions=1` | Soft-delete version 1 |
| `vault kv undelete -versions=1` | Restore version 1 |

## 10. Next lesson

Continue with Vault authentication methods and policies in a later lesson. This video intentionally **does not** cover permanent version destruction, metadata deletion, CAS, HTTP API integrations, or production deployment.

---

**Lab demo credentials (fake only):**

```text
Mount:          kv/
Secret path:    myapp/cli-demo
Version 1:      DB_USERNAME=admin, DB_PASSWORD=Password123
Version 2:      DB_USERNAME=admin, DB_PASSWORD=NewPassword456
```
