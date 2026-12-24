# HashiCorp Vault Authentication Methods (Userpass)

## 1. List Authentication Methods

```bash
vault auth list
```

## 2. Enable Userpass Authentication

```bash
vault auth enable userpass
vault auth list
```

## 3. Create a User Account

```bash
vault write auth/userpass/users/developer password="Developer123"
```

## 4. List and Verify Users

```bash
vault list auth/userpass/users
vault read auth/userpass/users/developer
```

## 5. Login as Developer

```bash
vault login -method=userpass username=developer
```

## 6. Verify the Token

```bash
vault token lookup
```

## 7. Test Secret Access

```bash
vault kv list secret/
vault kv get -mount=kv myapp/cli-demo
```

## 8. Login as Admin

```bash
vault login
```
