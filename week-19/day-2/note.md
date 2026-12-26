# HashiCorp Vault Token Management

## 1. Inspect the Developer Token

```bash
vault login -method=userpass username=developer
vault token lookup
```

## 2. Create a Token

Login as root:

```bash
vault login
vault token create -policy=developer-policy -ttl=5m
```

## 3. Login Using the New Token

Enter the newly created token when prompted.

```bash
vault login
vault token lookup
vault kv get kv/dev/database
```

## 4. Renew the Token

```bash
vault token lookup
vault token renew -increment=5m
vault token lookup
```

## 5. Test Token Expiration

Login as root and create a short-lived, non-renewable token.

```bash
vault login
vault token create -policy=developer-policy -ttl=30s -renewable=false
```

Login using the new token:

```bash
vault login
vault token lookup
vault kv get kv/dev/database
```

Wait until the token expires:

```bash
sleep 35
vault kv get kv/dev/database
```

## 6. Revoke a Token

### Revoke a Specific Token (Root)

```bash
vault login
vault token revoke <TOKEN>
```

### Revoke the Current Token (Self)

```bash
vault token revoke -self
```

## References

- https://developer.hashicorp.com/vault/docs/commands/token/create
- https://developer.hashicorp.com/vault/docs/commands/token/lookup
- https://developer.hashicorp.com/vault/docs/commands/token/renew
- https://developer.hashicorp.com/vault/docs/commands/token/revoke
