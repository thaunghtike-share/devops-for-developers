# HashiCorp Vault ကို ဘာကြောင့်သုံးရတာလဲ?

Application တစ်ခု Production ပေါ်တင်ဖို့ စဉ်းစားလိုက်ရင် Database Password, API Key, Cloud Credential, TLS Certificate စတဲ့ Secret တွေ မဖြစ်မနေပါလာပါတယ်။

အဲ့ဒီ Secret တွေကို `.env` file ထဲထည့်တာ၊ CI/CD Variable ထဲထည့်တာ၊ Kubernetes Secret အဖြစ်သိမ်းတာတွေက စတင်ဖို့တော့ အဆင်ပြေပါတယ်။ ဒါပေမယ့် System ကြီးလာတာနဲ့အမျှ Secret တွေကို **ဘယ်သူက အသုံးပြုထားလဲ၊ ဘယ်အချိန်မှာ ပြောင်းရမလဲ၊ Leak ဖြစ်သွားရင် ဘယ်လို revoke လုပ်မလဲ** ဆိုတဲ့ပြဿနာတွေ စလာပါတယ်။

ဒီ Week မှာ အဲ့ဒီပြဿနာတွေကို ဖြေရှင်းဖို့ HashiCorp Vault ကို လေ့လာပါမယ်။

## Secret ဆိုတာဘာလဲ?

Secret ဆိုတာ Public မဖြစ်သင့်တဲ့ sensitive information ကို ဆိုလိုပါတယ်။ ဥပမာ—

- Database username နှင့် password
- AWS Access Key နှင့် Secret Access Key
- GitHub token
- Third-party API key
- SSH private key
- TLS private key နှင့် certificate
- Encryption key

Source code ထဲမှာ Secret ကို hardcode လုပ်ထားရင် Git history ထဲကနေ ပြန်ရှာနိုင်ပါတယ်။ Repository ကို private ထားတာတစ်ခုတည်းနဲ့လည်း လုံခြုံပြီလို့ မယူဆသင့်ပါဘူး။ Developer laptop, build log, container image နဲ့ deployment manifest တွေကနေပါ Secret leak ဖြစ်နိုင်ပါတယ်။

## Secret Management မရှိရင် ဘာတွေဖြစ်နိုင်လဲ?

### Secret sprawl

တူညီတဲ့ credential တစ်ခုကို server အများကြီး၊ pipeline အများကြီးမှာ copy လုပ်ထားမိပါတယ်။ ဘယ်နေရာတွေမှာသုံးထားလဲ မသိတော့တဲ့အခါ rotate လုပ်ဖို့ခက်သွားပါတယ်။

### Long-lived credentials

တစ်ခါထုတ်ထားတဲ့ password သို့မဟုတ် token ကို လနှင့်ချီ၊ နှစ်နှင့်ချီ မပြောင်းဘဲသုံးနေတတ်ပါတယ်။ Credential leak ဖြစ်သွားရင် attacker က revoke မလုပ်မချင်း ဆက်သုံးနိုင်ပါတယ်။

### Too much access

Application တစ်ခုလိုအပ်တာထက်ပိုတဲ့ credential ကိုပေးထားမိရင် compromise ဖြစ်တဲ့အချိန် impact ပိုကြီးပါတယ်။ Production မှာ Least Privilege သဘောတရားနဲ့ access ပေးသင့်ပါတယ်။

### No audit trail

Secret တစ်ခုကို ဘယ် user သို့မဟုတ် application က ဘယ်အချိန်မှာဖတ်သွားလဲ မသိရင် incident investigation လုပ်ဖို့ခက်ပါတယ်။

## Vault က ဘာကိုဖြေရှင်းပေးသလဲ?

Vault က Secret တွေကို central place တစ်ခုမှာ စနစ်တကျသိမ်းဆည်း၊ ထုတ်ပေး၊ revoke လုပ်နိုင်အောင် တည်ဆောက်ထားတဲ့ secrets management system ဖြစ်ပါတယ်။

Vault ရဲ့အဓိက capability တွေက—

- Static secrets ကို encrypted storage ထဲမှာ သိမ်းဆည်းနိုင်ခြင်း
- User နဲ့ application တွေကို authentication စစ်နိုင်ခြင်း
- Policy နဲ့ ဘယ်သူက ဘာကိုလုပ်နိုင်မလဲ သတ်မှတ်နိုင်ခြင်း
- Database နဲ့ cloud platform တွေအတွက် short-lived dynamic credentials ထုတ်ပေးနိုင်ခြင်း
- Lease သက်တမ်းကုန်သွားတဲ့ credential ကို အလိုအလျောက် revoke လုပ်နိုင်ခြင်း
- Secret access ကို audit log မှာ မှတ်တမ်းတင်နိုင်ခြင်း
- Encryption as a Service အဖြစ်အသုံးပြုနိုင်ခြင်း

Vault ကို password manager တစ်ခုလိုပဲ မမြင်သင့်ပါဘူး။ Identity, policy, secret lifecycle နဲ့ audit ကိုတစ်နေရာတည်းမှာ ထိန်းချုပ်ပေးတဲ့ security system တစ်ခုဖြစ်ပါတယ်။

## Vault ရဲ့ အဓိက Flow

Application သို့မဟုတ် User တစ်ယောက်က Vault ထဲက Secret တစ်ခုကို တန်းဖတ်လို့မရပါဘူး။ ပုံမှန် flow က—

```text
User / Application
        |
        | 1. Authenticate
        v
      Vault
        |
        | 2. Return a token
        v
  Policy evaluation
        |
        | 3. Allow or deny the request
        v
 Secret Engine / Protected data
```

1. User သို့မဟုတ် Application က Vault ကို authenticate လုပ်ပါတယ်။
2. Authentication အောင်မြင်ရင် Vault Token တစ်ခုရပါတယ်။
3. Token နဲ့ချိတ်ထားတဲ့ Policy ကို Vault ကစစ်ပါတယ်။
4. Policy ကခွင့်ပြုမှသာ Secret ကိုဖတ်ခြင်း၊ ရေးခြင်း သို့မဟုတ် credential အသစ်ထုတ်ခြင်းကို လုပ်နိုင်ပါတယ်။

## Vault Architecture ကို နားလည်ထားသင့်တဲ့အချက်များ

### Vault Server

Vault API, authentication, policy checking, secret engines နဲ့ audit workflow တွေကို ကိုင်တွယ်ပေးတဲ့ အဓိက service ဖြစ်ပါတယ်။ CLI, Web UI နဲ့ Application တွေအားလုံးက Vault Server ကိုဆက်သွယ်ပါတယ်။

### Storage Backend

Vault configuration နဲ့ encrypted data တွေသိမ်းတဲ့နေရာဖြစ်ပါတယ်။ ဒီ lab မှာ Integrated Storage ဖြစ်တဲ့ Raft ကိုသုံးပါမယ်။ Storage ထဲမှာ data ရှိနေရုံနဲ့ plaintext secret ကို ဖတ်လို့မရပါဘူး။ Vault က data ကို encrypt လုပ်ပြီးမှ storage ထဲရေးပါတယ်။

### Barrier Encryption

Vault ထဲကိုဝင်လာတဲ့ sensitive data ကို encryption barrier ဖြတ်ပြီး storage backend ထဲသိမ်းပါတယ်။ Vault sealed ဖြစ်နေတဲ့အချိန်မှာ encryption key ကိုအသုံးမပြုနိုင်တဲ့အတွက် data ကိုဖတ်လို့မရပါဘူး။

### Auth Methods

Vault ကို ဘယ် identity နဲ့ဝင်လာတယ်ဆိုတာ စစ်ပေးပါတယ်။ ဥပမာ—

- Token
- Username and Password
- GitHub
- LDAP
- Kubernetes ServiceAccount
- AWS IAM
- OIDC

Production မှာ application ကို root token ပေးမသုံးသင့်ပါဘူး။ Run နေတဲ့ environment နဲ့ကိုက်ညီတဲ့ Auth Method ကိုသုံးသင့်ပါတယ်။

### Policies

Policy က Vault path တစ်ခုချင်းစီအတွက် read, create, update, delete စတဲ့ capability တွေကို သတ်မှတ်ပေးပါတယ်။ Default က deny ဖြစ်ပြီး လိုအပ်တဲ့ access ကိုပဲ ထပ်ပေးသင့်ပါတယ်။

```hcl
path "secret/data/payments/*" {
  capabilities = ["read"]
}
```

ဒီ policy က `secret/data/payments/` အောက်က secret တွေကို read လုပ်ခွင့်ပဲပေးထားတာဖြစ်ပါတယ်။

### Secret Engines

Secret Engine က data ကို သိမ်းပေးတာ သို့မဟုတ် credential ကို အချိန်တိုအတွင်း အသစ်ထုတ်ပေးတာလုပ်ပါတယ်။

- KV — Key/Value secret သိမ်းရန်
- Database — Database credential အလိုအလျောက်ထုတ်ရန်
- AWS — Temporary AWS credential ထုတ်ရန်
- PKI — Certificate ထုတ်ရန်
- Transit — Application data ကို encrypt/decrypt လုပ်ရန်

## Static Secret နဲ့ Dynamic Secret

### Static Secret

တန်ဖိုးကို ကိုယ်တိုင်ထည့်ပြီး ကိုယ်တိုင်ပြောင်းရတဲ့ Secret ဖြစ်ပါတယ်။ ဥပမာ existing database password ကို KV Secret Engine ထဲသိမ်းထားတာမျိုးပါ။

### Dynamic Secret

Application ကလိုအပ်တဲ့အချိန်မှာ Vault က credential အသစ်ကို အလိုအလျောက်ထုတ်ပေးပါတယ်။ Credential မှာ lease duration ရှိပြီး သက်တမ်းကုန်ရင် revoke လုပ်နိုင်ပါတယ်။

```text
Application -> Vault -> Database user အသစ်ထုတ်ပေး
                         |
                         +-- TTL: 1 hour
                         +-- Expired ဖြစ်ရင် revoke
```

Dynamic Secret သုံးရင် application တွေကြားမှာ permanent password တစ်ခုကို share လုပ်နေစရာမလိုတော့ပါဘူး။

## Seal နဲ့ Unseal ဆိုတာဘာလဲ?

Vault Server စတင်တဲ့အချိန် data ရှိနေသော်လည်း plaintext အနေနဲ့ ဖတ်လို့မရသေးပါဘူး။ ဒီ state ကို **Sealed** လို့ခေါ်ပါတယ်။

Vault ကို operational ဖြစ်အောင် encryption key ကိုပြန်ဖွင့်ပေးတဲ့ process ကို **Unseal** လို့ခေါ်ပါတယ်။ Lab မှာ manual unseal ကိုလေ့လာမယ်။ Production မှာတော့ cloud KMS သို့မဟုတ် HSM နဲ့ Auto Unseal သုံးလေ့ရှိပါတယ်။

```text
Vault starts
    |
    v
  Sealed  -- unseal -->  Active and ready
```

Unseal Key နဲ့ Root Token က မတူပါဘူး။

- **Unseal Key** က encryption barrier ကိုဖွင့်ဖို့သုံးပါတယ်။
- **Root Token** က Vault ထဲမှာ privileged API operations လုပ်ဖို့သုံးပါတယ်။

နှစ်ခုလုံးကို source code, note, screenshot, chat သို့မဟုတ် screen recording ထဲ မထည့်သင့်ပါဘူး။

## Production မှာ ဘယ်လိုသုံးကြလဲ?

Kubernetes workload တစ်ခုအတွက် ဥပမာယူရင်—

1. Pod က Kubernetes ServiceAccount နဲ့ Vault ကို authenticate လုပ်ပါတယ်။
2. Vault က ServiceAccount identity ကို verify လုပ်ပါတယ်။
3. ချိတ်ထားတဲ့ Policy အတိုင်းလိုအပ်တဲ့ Secret ကိုပဲထုတ်ပေးပါတယ်။
4. Vault Agent Injector သို့မဟုတ် CSI Provider က Secret ကို Pod ထဲသို့ပေးနိုင်ပါတယ်။
5. Audit Device က access event ကိုမှတ်တမ်းတင်ထားပါတယ်။

ဒီလိုသုံးရင် application image နဲ့ Kubernetes manifest ထဲမှာ Secret တန်ဖိုးကို hardcode လုပ်စရာမလိုတော့ပါဘူး။

## ဒီ Week မှာ ဆက်လုပ်မယ့်အရာများ

Day 1 မှာ Vault ရဲ့ problem statement, architecture, authentication, policy, secret engine နဲ့ seal/unseal concept တွေကို နားလည်ထားပါပြီ။

Day 2 မှာ—

- macOS မှာ Vault install လုပ်မယ်
- Integrated Storage (Raft) နဲ့ normal Vault server run မယ်
- Vault ကို initialize လုပ်မယ်
- Seal / Unseal စမ်းမယ်
- CLI နဲ့ Web UI ကနေ login ဝင်မယ်
- Server restart ပြီး data persistence ကိုစစ်မယ်

ဒီ lab ပြီးသွားရင် နောက် lesson တွေမှာ KV Secret Engine, Policy, Auth Method နဲ့ Kubernetes integration ကို ဆက်သွားနိုင်ပါပြီ။

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
- [Vault Concepts](https://developer.hashicorp.com/vault/docs/concepts)
- [Vault Architecture](https://developer.hashicorp.com/vault/docs/internals/architecture)
