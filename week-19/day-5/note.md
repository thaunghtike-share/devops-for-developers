# HashiCorp Vault - Response Wrapping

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

## 4. Generate a Secret ID Without Response Wrapping

```bash
vault write -f auth/approle/role/dev-app/secret-id
```

## 5. Generate a Secret ID With Response Wrapping

```bash
vault write -wrap-ttl=10m -f auth/approle/role/dev-app/secret-id
```

## 6. Unwrap the Wrapping Token

```bash
vault unwrap <wrapping-token>
```

## 7. Reuse the Wrapping Token (Expected to Fail)

```bash
vault unwrap <wrapping-token>
```

## 8. Authenticate Using AppRole

```bash
vault write auth/approle/login \
  role_id="<role-id>" \
  secret_id="<unwrapped-secret-id>"
```

## 9. Verify Access

```bash
vault login <client-token>
vault kv get kv/dev/database
```
