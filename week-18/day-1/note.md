# Day 1 | Vault Introduction

ကျွန်တော်တို့ Application တွေကို Production ပေါ်မှာ Deploy လုပ်တဲ့အခါ Database Password, API Key, JWT Secret, Access Token စတဲ့ Sensitive Information တွေ မဖြစ်မနေ အသုံးပြုရပါတယ်။

ပုံမှန်အားဖြင့် Project စလုပ်တဲ့အချိန်မှာတော့ ဒီလို Secret တွေကို `.env` File ထဲထည့်တာ၊ CI/CD Variables ထဲမှာ သိမ်းထားတာ ဒါမှမဟုတ် Kubernetes Secret အနေနဲ့ Create လုပ်ထားတာမျိုးတွေ ပြုလုပ်ကြပါတယ်။

Application တစ်ခု၊ Server တစ်လုံးလောက်ပဲ ရှိတဲ့အချိန်မှာတော့ Manage လုပ်ရတာ အရမ်းမခက်သေးပါဘူး။ ဒါပေမယ့် Application တွေ၊ Environment တွေနဲ့ Kubernetes Cluster တွေ များလာတဲ့အခါ Secret တွေကို ဘယ်နေရာမှာ သိမ်းထားလဲ၊ ဘယ် Application က ဘယ် Secret ကို Access လုပ်ခွင့်ရှိလဲ၊ Credential တစ်ခု Leak ဖြစ်သွားရင် ဘယ်လို Revoke လုပ်မလဲဆိုတဲ့ ပြဿနာတွေ ရှိလာပါတယ်။

ဒီနေ့မှာတော့ ဒီလို Secret Management ပြဿနာတွေကို ဖြေရှင်းဖို့ အသုံးပြုနိုင်တဲ့ **HashiCorp Vault** အကြောင်းကို ပြောပြသွားပါမယ်။

## Secret ဆိုတာ ဘာလဲ?

Secret ဆိုတာ Public မဖြစ်သင့်တဲ့ Sensitive Information တွေကို ဆိုလိုတာ ဖြစ်ပါတယ်။

ဥပမာ -

- Database Username နဲ့ Password
- AWS Access Key နဲ့ Secret Access Key
- GitHub Personal Access Token
- Third-party API Key
- SSH Private Key
- TLS Private Key နဲ့ Certificate
- Encryption Key

Secret တွေကို Source Code ထဲမှာ တိုက်ရိုက် Hardcode ရေးထားမယ်ဆိုရင် Git Repository, Git Commit History, Build Log နဲ့ Container Image Layer တွေကနေ ပြန်လည်တွေ့ရှိနိုင်ပါတယ်။

Private Repository ဖြစ်နေရင်တောင် Repository ကို Access လုပ်ခွင့်ရှိတဲ့သူတွေက Secret တွေကို မြင်နိုင်တာကြောင့် Production Environment အတွက် လုံခြုံတဲ့နည်းလမ်းတစ်ခုလို့ မဆိုနိုင်ပါဘူး။

Secret တစ်ခု Git Repository ပေါ် မတော်တဆ Push တင်မိပြီး ပြန်ဖျက်လိုက်ရုံနဲ့လည်း မလုံလောက်ပါဘူး။ Git History ထဲမှာ ကျန်နေနိုင်တဲ့အတွက် သက်ဆိုင်ရာ Credential ကိုပါ Revoke ဒါမှမဟုတ် Rotate လုပ်ပေးဖို့ လိုအပ်ပါတယ်။

## Application တွေ များလာရင် ဘာပြဿနာတွေ ဖြစ်လာနိုင်လဲ?

ဥပမာ ကျွန်တော်တို့မှာ Dev, UAT နဲ့ Production ဆိုပြီး Environment သုံးခုရှိတယ်ဆိုပါစို့။ Environment တစ်ခုချင်းစီမှာ Database Password, API Key နဲ့ Access Token တွေရှိနေပါမယ်။

ဒီ Secret တွေကို Server တစ်လုံးချင်းစီ၊ CI/CD Pipeline တစ်ခုချင်းစီနဲ့ Kubernetes Cluster တစ်ခုချင်းစီမှာ Copy ကူးပြီး သိမ်းထားမယ်ဆိုရင် Secret တစ်ခုကို ပြောင်းချင်တဲ့အခါ ဘယ်နေရာတွေမှာ လိုက်ပြောင်းရမလဲဆိုတာ စီမံရခက်လာပါတယ်။

ဒီလို Secret တွေ နေရာအနှံ့ ပြန့်ကျဲနေတာကို **Secret Sprawl** လို့ ခေါ်ပါတယ်။

နောက်ထပ်တွေ့ရတတ်တဲ့ ပြဿနာတွေကတော့ -

1. တစ်ခါ Create လုပ်ထားတဲ့ Password နဲ့ Token ကို အချိန်အကြာကြီး မပြောင်းဘဲ အသုံးပြုနေခြင်း
2. Application တစ်ခုလိုအပ်တာထက် ပိုများတဲ့ Permission ပေးထားခြင်း
3. Secret ကို ဘယ်သူက ဘယ်အချိန်မှာ Access လုပ်ခဲ့လဲ မသိနိုင်ခြင်း
4. Credential Leak ဖြစ်သွားတဲ့အခါ ချက်ချင်း Revoke မလုပ်နိုင်ခြင်း
5. Secret Rotation လုပ်တိုင်း Application အများကြီးကို Manual လိုက်ပြင်နေရခြင်း

ဒီလို Requirement တွေ ရှိလာတဲ့အခါ Secret တွေကို တစ်နေရာတည်းကနေ Manage လုပ်နိုင်မယ့် System တစ်ခု လိုအပ်လာပါတယ်။

## HashiCorp Vault ဆိုတာ ဘာလဲ?

HashiCorp Vault ဆိုတာ Password, API Key, Token, Certificate စတဲ့ Sensitive Information တွေကို စနစ်တကျ သိမ်းဆည်းဖို့၊ Access Control လုပ်ဖို့နဲ့ Manage လုပ်ဖို့ အသုံးပြုတဲ့ **Secret Management Tool** တစ်ခု ဖြစ်ပါတယ်။

Vault ကို Password သိမ်းထားတဲ့ Storage တစ်ခုလို့ပဲ မမြင်သင့်ပါဘူး။ ဘယ် User ဒါမှမဟုတ် Application က ဘယ် Secret ကို Access လုပ်ခွင့်ရှိမလဲဆိုတာ Policy နဲ့ ကန့်သတ်နိုင်သလို သက်တမ်းအကန့်အသတ်ရှိတဲ့ Credential တွေကိုလည်း Generate လုပ်ပေးနိုင်ပါတယ်။

Vault ကို အသုံးပြုခြင်းအားဖြင့် အောက်ပါ Feature တွေကို အသုံးပြုနိုင်ပါတယ်။

- Centralized Secret Management
- Encryption at Rest
- Policy-based Access Control
- Dynamic Secret Generation
- Credential Rotation
- Credential Revocation
- Audit Logging
- Multiple Authentication Methods

## Static Secret နဲ့ Dynamic Secret ဘာကွာလဲ?

ကျွန်တော်တို့ Database Password တစ်ခုကို Vault ရဲ့ Key-Value Secrets Engine ထဲမှာ ကိုယ်တိုင် ထည့်သိမ်းထားတယ်ဆိုရင် ဒါကို Static Secret လို့ သတ်မှတ်နိုင်ပါတယ်။ Password ပြောင်းချင်ရင် ကိုယ်တိုင် ပြန်ပြောင်းပေးရပါမယ်။

Dynamic Secret ကတော့ Application က လိုအပ်တဲ့အချိန်မှာ Vault က Credential အသစ်တစ်ခုကို Generate လုပ်ပေးတာ ဖြစ်ပါတယ်။

ဥပမာ Database Secrets Engine ကို Configure လုပ်ထားမယ်ဆိုရင် Application က Vault ဆီမှာ Database Credential တောင်းတဲ့အချိန်တိုင်း Username နဲ့ Password အသစ်တစ်ခု ထုတ်ပေးနိုင်ပါတယ်။ အဲ့ဒီ Credential မှာ သက်တမ်းရှိပြီး သက်တမ်းကုန်သွားရင် Vault က Revoke လုပ်ပေးနိုင်ပါတယ်။

```text
Application
    ↓
HashiCorp Vault
    ↓
Temporary Database Credential
    ↓
Expires and gets revoked
```

ဒီနည်းလမ်းကို အသုံးပြုခြင်းအားဖြင့် Application အများကြီးက Long-lived Database Password တစ်ခုတည်းကို Share လုပ်ပြီး အသုံးပြုနေစရာ မလိုတော့ပါဘူး။

Vault ထဲမှာ Password တစ်ခုကို ပုံမှန် Key-Value ပုံစံနဲ့ သိမ်းထားရုံနဲ့ Dynamic Secret ဒါမှမဟုတ် Automatic Rotation ဖြစ်လာတာတော့ မဟုတ်ပါဘူး။ သက်ဆိုင်ရာ Secrets Engine နဲ့ Rotation Mechanism တွေကို Configure လုပ်ပေးဖို့ လိုအပ်ပါတယ်။

## Vault က ဘယ်လို အလုပ်လုပ်သလဲ?

User ဒါမှမဟုတ် Application တစ်ခုက Vault ထဲက Secret ကို တန်းပြီး Access လုပ်လို့ မရပါဘူး။ အရင်ဆုံး Vault ဆီမှာ Authenticate လုပ်ဖို့ လိုအပ်ပါတယ်။

Authentication အောင်မြင်သွားရင် Vault က Token တစ်ခု ထုတ်ပေးပါမယ်။ အဲ့ဒီ Token နဲ့ ချိတ်ဆက်ထားတဲ့ Policy ကိုစစ်ပြီး လိုအပ်တဲ့ Secret Path ကို Access လုပ်ခွင့်ရှိမှသာ Secret ကို Read ဒါမှမဟုတ် Write လုပ်နိုင်မှာ ဖြစ်ပါတယ်။

```text
User / Application
        ↓
Authentication Method
        ↓
Vault Token
        ↓
Policy Check
        ↓
Secret Engine
```

Vault မှာ အသုံးပြုနိုင်တဲ့ Authentication Methods တွေ အများကြီးရှိပါတယ်။

- Token
- Username and Password
- GitHub
- LDAP
- Kubernetes
- AWS
- OIDC

Production Application တစ်ခုကို Root Token ထည့်ပေးပြီး အသုံးပြုတာမျိုး မလုပ်သင့်ပါဘူး။ Application Run နေတဲ့ Environment နဲ့ ကိုက်ညီတဲ့ Authentication Method ကိုရွေးပြီး လိုအပ်တဲ့ Permission ပဲ ရရှိအောင် Policy နဲ့ ကန့်သတ်ပေးသင့်ပါတယ်။

## Vault Policy ဆိုတာ ဘာလဲ?

Vault Policy က ဘယ် Secret Path ကို ဘယ်လို Access လုပ်ခွင့်ရှိမလဲဆိုတာ သတ်မှတ်ပေးတာ ဖြစ်ပါတယ်။

ဥပမာ Payment Application တစ်ခုက `secret/data/payments/` အောက်မှာရှိတဲ့ Secret တွေကို Read လုပ်ခွင့်ပဲ ရှိရမယ်ဆိုရင် အောက်ပါအတိုင်း Policy ရေးနိုင်ပါတယ်။

```hcl
path "secret/data/payments/*" {
  capabilities = ["read"]
}
```

ဒီ Policy ကို အသုံးပြုထားတဲ့ Identity က သတ်မှတ်ထားတဲ့ Path အောက်က Secret တွေကို Read လုပ်နိုင်ပေမယ့် Delete လုပ်တာ၊ တခြား Application ရဲ့ Secret ကို Access လုပ်တာမျိုး မလုပ်နိုင်ပါဘူး။

Production Environment မှာတော့ Default Deny နဲ့ Least Privilege Principle ကို အသုံးပြုပြီး လိုအပ်တဲ့ Permission ပဲ ပေးသင့်ပါတယ်။

## Vault Secrets Engine ဆိုတာ ဘာလဲ?

Secrets Engine က Vault ထဲမှာ Data သိမ်းဆည်းတာ ဒါမှမဟုတ် Credential Generate လုပ်ပေးတာတွေကို ပြုလုပ်ပါတယ်။

အသုံးများတဲ့ Secrets Engines တွေကတော့ -

- **KV Secrets Engine** - Key-Value ပုံစံနဲ့ Secret သိမ်းဆည်းဖို့
- **Database Secrets Engine** - Database Credential Generate လုပ်ဖို့
- **AWS Secrets Engine** - Temporary AWS Credential Generate လုပ်ဖို့
- **PKI Secrets Engine** - Certificate တွေ Generate လုပ်ဖို့
- **Transit Secrets Engine** - Application Data ကို Encrypt နဲ့ Decrypt လုပ်ဖို့

Use Case ပေါ်မူတည်ပြီး Secrets Engine တစ်ခုထက်ပိုပြီး Enable လုပ်ကာ အသုံးပြုနိုင်ပါတယ်။

## Vault Architecture မှာ ဘာတွေ ပါဝင်သလဲ?

Vault Architecture ကို အခြေခံအားဖြင့် Client, Vault Server နဲ့ Storage Backend ဆိုပြီး မြင်နိုင်ပါတယ်။

CLI, Web UI နဲ့ Application တွေက Vault Server ရဲ့ API ကို အသုံးပြုပြီး Request ပို့ကြပါတယ်။ Vault Server က Authentication နဲ့ Policy ကို စစ်ပြီးမှ သက်ဆိုင်ရာ Secrets Engine ဆီ Request ပို့ပေးမှာ ဖြစ်ပါတယ်။

Vault Data ကိုတော့ Storage Backend ထဲမှာ သိမ်းထားပါတယ်။ ဒီ Course မှာတော့ Vault ရဲ့ Integrated Storage ဖြစ်တဲ့ **Raft Storage** ကို အသုံးပြုသွားပါမယ်။

Storage Backend ထဲမှာရှိတဲ့ Data ကို Plain Text အနေနဲ့ တိုက်ရိုက်သိမ်းထားတာ မဟုတ်ပါဘူး။ Vault က Encryption Barrier ကို အသုံးပြုပြီး Data ကို Encrypt လုပ်ပြီးမှ Storage ထဲကို ရေးပါတယ်။

## Seal နဲ့ Unseal ဆိုတာ ဘာလဲ?

Vault Server ကို Start လုပ်လိုက်တဲ့အချိန်မှာ Storage ထဲမှာ Data ရှိနေရင်တောင် Vault က အဲ့ဒီ Data ကို ချက်ချင်းဖတ်လို့ မရသေးပါဘူး။ ဒီအခြေအနေကို **Sealed State** လို့ ခေါ်ပါတယ်။

Vault က Storage ထဲက Data ကို Decrypt လုပ်ဖို့ လိုအပ်တဲ့ Encryption Key ကို ပြန်လည်ရရှိအောင် လုပ်ပေးတဲ့ Process ကို **Unseal** လို့ ခေါ်ပါတယ်။

```text
Vault Server Starts
        ↓
     Sealed
        ↓
      Unseal
        ↓
Ready to serve requests
```

ဒီ Course Lab မှာတော့ Manual Unseal ကို အသုံးပြုပြီး လေ့လာသွားပါမယ်။ Production Environment တွေမှာတော့ AWS KMS, Azure Key Vault, Google Cloud KMS ဒါမှမဟုတ် HSM တွေကို အသုံးပြုပြီး Auto Unseal Configure လုပ်ထားနိုင်ပါတယ်။

Unseal Key နဲ့ Root Token က မတူပါဘူး။

- **Unseal Key** ကို Vault ရဲ့ Encryption Barrier ဖွင့်ဖို့ အသုံးပြုပါတယ်။
- **Root Token** ကို Vault ထဲမှာ Privileged API Operations တွေ ပြုလုပ်ဖို့ အသုံးပြုပါတယ်။

ဒီ Values နှစ်ခုလုံးကို GitHub, Note, Screenshot, Chat နဲ့ Screen Recording ထဲမှာ မပြမိအောင် သတိထားဖို့ လိုအပ်ပါတယ်။

## Kubernetes နဲ့ Vault ကို ဘယ်လို အသုံးပြုနိုင်လဲ?

Kubernetes ပေါ်မှာ Run နေတဲ့ Application တစ်ခုက Kubernetes Service Account ကို အသုံးပြုပြီး Vault ဆီ Authenticate လုပ်နိုင်ပါတယ်။

Vault က Service Account Identity ကို Verify လုပ်ပြီး ချိတ်ဆက်ထားတဲ့ Role နဲ့ Policy အတိုင်း လိုအပ်တဲ့ Secret ကိုပဲ Access လုပ်ခွင့်ပေးမှာ ဖြစ်ပါတယ်။

ဒီနည်းလမ်းကို အသုံးပြုခြင်းအားဖြင့် Long-lived Vault Token ကို Deployment YAML ထဲမှာ Hardcode ရေးထားစရာ မလိုတော့ပါဘူး။ Secret တွေကို Application ဆီပေးဖို့ Vault Agent Injector, Secrets Store CSI Driver နဲ့ External Secrets Operator စတဲ့ Integration နည်းလမ်းတွေကို အသုံးပြုနိုင်ပါတယ်။

ဘယ် Integration Method ကို အသုံးပြုမလဲဆိုတာက Application Requirement နဲ့ ကိုယ်လိုချင်တဲ့ Secret Flow ပေါ် မူတည်ပါတယ်။ ဒီအပိုင်းတွေကို နောက်ပိုင်း Lesson တွေမှာ လက်တွေ့ဆက်လေ့လာသွားပါမယ်။

## နောက်နေ့မှာ ဘာဆက်လုပ်မလဲ?

ဒီနေ့မှာတော့ HashiCorp Vault ကို ဘာကြောင့်အသုံးပြုသင့်လဲ၊ Static Secret နဲ့ Dynamic Secret ဘာကွာလဲ၊ Authentication, Policy, Secrets Engine နဲ့ Seal/Unseal Concept တွေ ဘယ်လိုအလုပ်လုပ်လဲဆိုတာ လေ့လာခဲ့ပြီး ဖြစ်ပါတယ်။

နောက်နေ့မှာတော့ macOS ပေါ်မှာ Vault ကို Install လုပ်ပြီး Integrated Storage ဖြစ်တဲ့ Raft ကိုအသုံးပြုထားတဲ့ Vault Server တစ်ခုကို ကိုယ်တိုင် Run ကြည့်ပါမယ်။ ပြီးရင် Vault Initialization, Seal, Unseal နဲ့ Web UI Login တွေကို လက်တွေ့ပြုလုပ်သွားပါမယ်။

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs)
- [Vault Concepts](https://developer.hashicorp.com/vault/docs/concepts)
- [Vault Architecture](https://developer.hashicorp.com/vault/docs/internals/architecture)
