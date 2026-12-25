# HashiCorp Vault Policies (Access Control)

## 1. Login as Root

```bash
vault login
vault token lookup
vault secrets list
```

## 2. Create Development and Production Secrets

Use the existing KV v2 mount at `kv/`.

```bash
vault kv put kv/dev/database username=admin password=dev-password
vault kv put kv/production/database username=admin password=prod-password

vault kv list kv/
vault kv get kv/dev/database
vault kv get kv/production/database
```

## 3. Explore Existing Policies

```bash
vault policy list
vault policy read default
```

## 4. Create a Custom Policy

`developer-policy.hcl`

```hcl
path "kv/data/dev/*" {
  capabilities = ["create", "read", "update", "delete"]
}

path "kv/metadata/dev" {
  capabilities = ["list"]
}

path "kv/metadata/dev/*" {
  capabilities = ["read", "list"]
}
```

```bash
vault policy write developer-policy developer-policy.hcl
vault policy list
vault policy read developer-policy
```

## 5. Assign the Policy to the Developer Account

```bash
vault write auth/userpass/users/developer/policies token_policies=developer-policy
vault read auth/userpass/users/developer
```

## 6. Login as Developer

```bash
vault login -method=userpass username=developer
vault token lookup
```

## 7. Test Development Access

```bash
vault kv list kv/dev/
vault kv get kv/dev/database
vault kv put kv/dev/application api_key=demo-key
vault kv delete kv/dev/application
```

## 8. Test Production Access (Expected: Permission Denied)

```bash
vault kv list kv/production/
vault kv get kv/production/database
```

## 9. Verify Token Capabilities

```bash
vault token capabilities kv/data/dev/database
vault token capabilities kv/metadata/dev/
vault token capabilities kv/data/production/database
vault token capabilities kv/metadata/production/
```

## 10. Test Access via Web UI

Login using the developer account. Navigate directly to the dev path if root-level listing is denied.

## 11. Update the Existing Policy

Login as root:

```bash
vault login
```

Update `developer-policy.hcl`:

```hcl
path "kv/data/dev/*" {
  capabilities = ["create", "read", "update"]
}

path "kv/metadata/dev" {
  capabilities = ["list"]
}

path "kv/metadata/dev/*" {
  capabilities = ["read", "list"]
}
```

```bash
vault policy write developer-policy developer-policy.hcl
vault policy read developer-policy
```

## 12. Test Updated Permissions

```bash
vault login -method=userpass username=developer
vault token capabilities kv/data/dev/database
vault kv put kv/dev/application api_key=demo-key
vault kv delete kv/dev/application
```

Expected: Permission denied for the delete operation.

## References

- https://developer.hashicorp.com/vault/docs/concepts/policies
- https://developer.hashicorp.com/vault/api-docs/secret/kv/kv-v2
- https://developer.hashicorp.com/vault/api-docs/auth/userpass#update-policies-on-user
