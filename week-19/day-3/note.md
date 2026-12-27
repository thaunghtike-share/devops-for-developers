# HashiCorp Vault AppRole Authentication

## 1. Enable AppRole

```bash
vault login
vault auth list
vault auth enable approle
vault auth list
```

## 2. Create an AppRole

```bash
vault write auth/approle/role/dev-app \
  token_policies="developer-policy" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=30m \
  secret_id_num_uses=1

vault read auth/approle/role/dev-app
```

## 3. Retrieve Role ID

```bash
vault read auth/approle/role/dev-app/role-id
```

## 4. Generate Secret ID

```bash
vault write -f auth/approle/role/dev-app/secret-id
```

## 5. Authenticate Using AppRole

```bash
vault write auth/approle/login \
  role_id="eb55962b-6af2-fc3c-0707-9a871dc5301e" \
  secret_id="513add6d-e8e4-b036-b222-b7cf2dcf01b3"
```

## 6. Login Using the Issued Token

Enter the token returned by the AppRole login.

```bash
vault login
vault token lookup
```

## 7. Test Development Secret Access

```bash
vault kv get kv/dev/database
```

## 8. Test Production Secret Access

```bash
vault kv get kv/production/database
```

Expected: Permission denied.

## Reference

https://developer.hashicorp.com/vault/docs/auth/approle
