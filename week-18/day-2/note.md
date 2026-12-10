# HashiCorp Vault — Video 2 Hands-on Lab

**Topic:** Installation, Initialization, Seal & Unseal  
**Environment:** macOS + Homebrew  
**Vault Mode:** Single-node server (not dev mode)  
**Storage:** Integrated Storage (Raft)  
**Access:** `http://127.0.0.1:8200` (local machine only)

> **Lab only:** This example uses HTTP on localhost, disables `mlock`, and uses one unseal key share for simplicity. It is **not a production configuration**. Do not expose port 8200 to the Internet. Never show actual unseal keys or the root token in your screen recording.

## 1. Install Vault on macOS

Check Homebrew:

```bash
brew --version
```

Install Vault:

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/vault
```

Verify:

```bash
vault version
```

**Expected:** Vault prints its installed version.

## 2. Prepare the lab folder

```bash
mkdir -p ~/vault-lab/vault-data
cd ~/vault-lab
```

Create the config file:

```bash
touch vault.hcl
```

Folder structure:

```text
~/vault-lab/
├── vault.hcl
└── vault-data/
```

## 3. Configure `vault.hcl`

Open `~/vault-lab/vault.hcl` in your editor and paste:

```hcl
ui = true

storage "raft" {
  path    = "./vault-data"
  node_id = "vault-node-1"
}

listener "tcp" {
  address     = "127.0.0.1:8200"
  tls_disable = true
}

api_addr     = "http://127.0.0.1:8200"
cluster_addr = "https://127.0.0.1:8201"

disable_mlock = true
```

| Setting | Purpose |
|---|---|
| `ui = true` | Enable the Vault Web UI. |
| `storage "raft"` | Store Vault data persistently on local disk. |
| `path` | Location of Vault's local data directory. |
| `node_id` | Unique identifier for this Vault node. |
| `listener` | Listen on localhost, TCP port 8200. |
| `tls_disable = true` | Use HTTP for the **localhost-only lab**. |
| `api_addr` | Address that clients use to reach Vault. |
| `cluster_addr` | Internal node-to-node cluster address; no clustering exercise in this video. |
| `disable_mlock = true` | Lab-friendly setting for integrated storage. |

**Note:** Run the server from `~/vault-lab` because the Raft `path` above is relative (`./vault-data`). The cluster address uses `https` because Vault's internal cluster transport uses TLS independently of the local API listener.

## 4. Start the Vault server — Terminal 1

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

**Expected:** Vault starts and displays server logs. **Keep Terminal 1 open.**

> This starts a normal Vault server, **not** `vault server -dev`. It does not automatically initialize or unseal itself.

## 5. Check Vault status — Terminal 2

Open another Terminal window or tab:

```bash
export VAULT_ADDR="http://127.0.0.1:8200"
vault status
```

**Expected before initialization:**

```text
Initialized    false
Sealed         true
```

A non-zero command exit status before initialization/unseal can be normal. The important information is the displayed Vault status.

## 6. Initialize Vault

```bash
vault operator init
```

## 7. Check sealed state

```bash
vault status
```

**Expected:**

```text
Initialized    true
Sealed         true
```

Vault is initialized but not yet unsealed, so normal secret operations are unavailable.

## 8. Unseal Vault

```bash
vault operator unseal
```

When prompted, enter the **Unseal Key** you saved in Step 6.

> Avoid putting the unseal key directly in the command: it can end up in shell history or screen recordings.

Check the result:

```bash
vault status
```

**Expected:**

```text
Initialized    true
Sealed         false
```

## 9. Log in using the Vault CLI

```bash
vault login
```

When prompted, enter the **Initial Root Token** saved in Step 6.

Confirm you can communicate with Vault:

```bash
vault status
```

**Note:** The initial root token is extremely privileged. Use it only for this training lab; use appropriately scoped authentication and policies for real applications.

## 10. Open Vault Web UI

In your Mac browser, open:

**http://127.0.0.1:8200/ui/**

Choose **Token** authentication and paste the root token privately. Confirm that the Vault UI loads.

**Screen-recording reminder:** Do not show the actual token while logging in.

## 11. Test Seal and Unseal again

From **Terminal 2**, after logging in:

```bash
vault operator seal
```

Check:

```bash
vault status
```

**Expected:** `Sealed true`.

Unseal again:

```bash
vault operator unseal
```

Enter the same saved Unseal Key, then confirm:

```bash
vault status
```

**Expected:** `Sealed false`.

If a CLI command requires authentication again, use `vault login` and enter your root token.

## 12. Stop and restart Vault (optional quick demonstration)

Vault data persists in `~/vault-lab/vault-data`.

1. Return to **Terminal 1** and press `Ctrl+C` to stop Vault.
2. Start it again:

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

3. In **Terminal 2**, check:

```bash
vault status
```

4. With manual unseal, Vault normally starts **sealed** after restart. Unseal it with the **same saved key**:

```bash
vault operator unseal
vault status
```

**Do not initialize again.** The initialized data is still present in the Raft storage directory.

## 13. Common issues

| Problem | What to check |
|---|---|
| `brew: command not found` | Install Homebrew first: https://brew.sh/ |
| `vault: command not found` | Confirm Homebrew installation and your shell PATH. |
| Connection refused | Is Vault still running in Terminal 1? Does `VAULT_ADDR` point to `http://127.0.0.1:8200`? |
| Address already in use | Another process is already using port 8200; stop it before starting this server. |
| `server is not yet initialized` | Run `vault operator init` **once** on a new storage directory. |
| `Vault is sealed` | Run `vault operator unseal` with the saved unseal key. |
| `permission denied` | Check authentication, the token, and the token's policies. |
| `Vault is already initialized` | **Do not reset the data.** Continue with status/unseal/login instead. |
| Web UI does not open | Check the server is running, `ui = true`, and visit `http://127.0.0.1:8200/ui/`. |

## 14. Final lab checklist

- [ ] Vault installed using Homebrew.
- [ ] `vault version` works.
- [ ] `vault.hcl` created.
- [ ] Vault runs with Raft storage on localhost.
- [ ] `vault status` checked before initialization.
- [ ] Vault initialized **once**.
- [ ] Unseal Key and Root Token saved privately.
- [ ] Vault successfully unsealed.
- [ ] CLI login successful.
- [ ] Web UI login successful.
- [ ] Seal and Unseal tested again.
- [ ] Vault data directory preserved for Video 3.

## Next video

**Video 3 — KV Secrets Engine: Store and Retrieve Secrets**

Reuse the same `~/vault-lab` directory and Vault server. You do **not** need to initialize it again.

## Official references

- [Install HashiCorp Vault](https://developer.hashicorp.com/vault/install)
- [Integrated Storage (Raft) Configuration](https://developer.hashicorp.com/vault/docs/configuration/storage/raft)
- [TCP Listener Configuration](https://developer.hashicorp.com/vault/docs/configuration/listener/tcp)
- [Vault `operator init` Command](https://developer.hashicorp.com/vault/docs/commands/operator/init)
- [Vault Raft Storage Tutorial](https://developer.hashicorp.com/vault/tutorials/raft/raft-storage)
