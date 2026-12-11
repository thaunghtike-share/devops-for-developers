# Day 2 | Vault Installation and Initialization

မနေ့ကတော့ HashiCorp Vault ကို ဘာကြောင့် အသုံးပြုသင့်လဲ၊ Secret Management မှာ ဘာပြဿနာတွေ ရှိနိုင်လဲနဲ့ Vault ရဲ့ အခြေခံ Concept တွေအကြောင်း ပြောပြခဲ့ပြီး ဖြစ်ပါတယ်။

ဒီနေ့မှာတော့ macOS ပေါ်မှာ Vault ကို Install လုပ်ပြီး Integrated Storage ဖြစ်တဲ့ Raft ကို အသုံးပြုထားတဲ့ Single-node Vault Server တစ်ခုကို လက်တွေ့တည်ဆောက်သွားပါမယ်။

ဒီ Lab မှာ `vault server -dev` ကို အသုံးမပြုပါဘူး။ Dev Mode က Vault ကို Auto Initialize နဲ့ Auto Unseal လုပ်ပေးတဲ့အတွက် စမ်းသပ်ဖို့လွယ်ပေမယ့် Vault Server တစ်ခုရဲ့ Initialize, Seal နဲ့ Unseal Process တွေကို နားလည်ဖို့တော့ မလုံလောက်ပါဘူး။

ဒါကြောင့် ဒီနေ့မှာ Normal Vault Server တစ်ခုကို Configuration File နဲ့ Run ပြီး Process အကုန်လုံးကို ကိုယ်တိုင် ပြုလုပ်သွားမှာ ဖြစ်ပါတယ်။

> ဒီ Configuration က Local Lab အတွက်ပဲ ဖြစ်ပါတယ်။ HTTP နဲ့ Localhost Listener ကို အသုံးပြုထားတာဖြစ်ပြီး Production Configuration မဟုတ်ပါဘူး။ Port `8200` ကို Internet ပေါ် တိုက်ရိုက်မဖွင့်ပါနဲ့။ Lab ပြုလုပ်နေစဉ်ရရှိလာမယ့် Unseal Key နဲ့ Root Token ကို GitHub, Screenshot နဲ့ Screen Recording ထဲမှာ မပြမိအောင် သတိထားပါ။

## Homebrew ရှိမရှိ စစ်ပါမယ်

macOS မှာ Vault ကို Install လုပ်ဖို့ Homebrew ကို အသုံးပြုပါမယ်။ အရင်ဆုံး ကိုယ့်စက်မှာ Homebrew ရှိမရှိ စစ်ပါ။

```bash
brew --version
```

Homebrew Version ထွက်လာရင် ဆက်လုပ်လို့ရပါပြီ။ `brew: command not found` ဆိုပြီး Error တက်နေရင် [Homebrew Official Website](https://brew.sh/) က Installation Command ကို အသုံးပြုပြီး Homebrew ကို အရင် Install လုပ်ပေးဖို့ လိုအပ်ပါတယ်။

## Vault ကို Install လုပ်ပါမယ်

HashiCorp ရဲ့ Official Homebrew Tap ကိုထည့်ပြီး Vault ကို Install လုပ်ပါမယ်။

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/vault
```

Installation ပြီးသွားရင် Vault CLI ကို အသုံးပြုလို့ရပြီလားဆိုတာ Version စစ်ကြည့်ပါ။

```bash
vault version
```

Vault Version ထွက်လာရင် Installation အဆင်ပြေပါတယ်။

## Vault Lab Folder တည်ဆောက်ပါမယ်

Vault Configuration နဲ့ Raft Data တွေကို တစ်နေရာတည်းမှာ စနစ်တကျထားဖို့ `vault-lab` Folder တစ်ခု တည်ဆောက်ပါမယ်။

```bash
mkdir -p ~/vault-lab/vault-data
cd ~/vault-lab
touch vault.hcl
```

Command တွေ Run ပြီးသွားရင် Folder Structure က အောက်ပါပုံစံ ဖြစ်နေပါမယ်။

```text
~/vault-lab/
├── vault.hcl
└── vault-data/
```

`vault.hcl` က Vault Server Configuration File ဖြစ်ပြီး `vault-data` ကတော့ Raft Storage Data တွေ သိမ်းမယ့် Directory ဖြစ်ပါတယ်။

## Vault Server Configuration ရေးပါမယ်

`vault.hcl` File ကို ကိုယ်အသုံးပြုတဲ့ Editor နဲ့ဖွင့်ပြီး အောက်ပါ Configuration ကို ထည့်ပါ။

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

ဒီ Configuration မှာ `ui = true` ကို အသုံးပြုထားတဲ့အတွက် Vault Web UI ကို ဖွင့်လို့ရပါမယ်။

Storage Backend အနေနဲ့ `raft` ကို အသုံးပြုထားပြီး Vault Data တွေကို `./vault-data` Directory ထဲမှာ သိမ်းပေးမှာ ဖြစ်ပါတယ်။ `node_id` ကတော့ ဒီ Vault Node ကို သတ်မှတ်ပေးထားတဲ့ Unique Name ဖြစ်ပါတယ်။

Listener က `127.0.0.1:8200` မှာ Request လက်ခံမှာ ဖြစ်တဲ့အတွက် ကိုယ့်စက်ထဲကနေပဲ Access လုပ်နိုင်ပါမယ်။ `tls_disable = true` ကို အသုံးပြုထားတာကလည်း Local Lab အတွက်ပဲ ဖြစ်ပါတယ်။ Production မှာ TLS မပါဘဲ Vault ကို အသုံးမပြုသင့်ပါဘူး။

Raft Storage Path ကို Relative Path ဖြစ်တဲ့ `./vault-data` လို့ ရေးထားတဲ့အတွက် Vault Server ကို `~/vault-lab` Folder ထဲကနေ Run ပေးဖို့ လိုအပ်ပါတယ်။

## Vault Server ကို Run ပါမယ်

Terminal 1 မှာ အောက်ပါ Command ကို Run ပါ။

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

Vault Server စတင်ပြီး Configuration Information နဲ့ Server Log တွေ ထွက်လာပါမယ်။ ဒီ Terminal က Vault Server Run နေတဲ့ Terminal ဖြစ်တဲ့အတွက် မပိတ်ဘဲ ဆက်ဖွင့်ထားပါ။

ဒီ Command က Normal Vault Server ကို Run တာဖြစ်ပါတယ်။ `vault server -dev` မဟုတ်တဲ့အတွက် Vault က သူ့ဘာသာ Auto Initialize ဒါမှမဟုတ် Auto Unseal လုပ်ပေးမှာ မဟုတ်ပါဘူး။

## Vault CLI ကနေ Server ဆီ ချိတ်ဆက်ပါမယ်

Terminal အသစ်တစ်ခုကို Terminal 2 အနေနဲ့ ဖွင့်ပါ။ Vault CLI က ဘယ် Address ကို ဆက်သွယ်ရမလဲ သိနိုင်ဖို့ `VAULT_ADDR` Environment Variable ကို သတ်မှတ်ပေးပါမယ်။

```bash
export VAULT_ADDR="http://127.0.0.1:8200"
```

ပြီးရင် Vault Status ကို စစ်ကြည့်ပါ။

```bash
vault status
```

Vault ကို Initialize မလုပ်ရသေးတဲ့အတွက် Result က အောက်ပါပုံစံ ဖြစ်နေပါမယ်။

```text
Initialized    false
Sealed         true
```

ဒီအချိန်မှာ Command Exit Code က Non-zero ဖြစ်နိုင်ပါတယ်။ အဓိကကြည့်ရမှာက Vault Server ကို ချိတ်ဆက်လို့ရနေပြီး `Initialized false` နဲ့ `Sealed true` ဖြစ်နေတာပါ။

## Vault ကို Initialize လုပ်ပါမယ်

Vault Storage အသစ်တစ်ခုကို စတင်အသုံးပြုဖို့ Initialization တစ်ကြိမ် ပြုလုပ်ပေးရပါတယ်။

ဒီ Local Lab မှာ လွယ်ကူအောင် Key Share တစ်ခုနဲ့ Threshold တစ်ခုကိုပဲ အသုံးပြုပါမယ်။

```bash
vault operator init -key-shares=1 -key-threshold=1
```

Command Run ပြီးသွားရင် Unseal Key နဲ့ Initial Root Token ထွက်လာပါမယ်။

```text
Unseal Key 1: <keep-this-private>
Initial Root Token: <keep-this-private>
```

ဒီ Value နှစ်ခုလုံးက Sensitive Information ဖြစ်တဲ့အတွက် လုံခြုံတဲ့နေရာမှာ သိမ်းထားပါ။ Article, GitHub Repository, Screenshot နဲ့ Screen Recording ထဲကို တန်ဖိုးအစစ် မထည့်ပါနဲ့။

Production Environment မှာတော့ Unseal Key Share အားလုံးကို လူတစ်ယောက်တည်းဆီမှာ ထားတာမျိုး မလုပ်သင့်ပါဘူး။ Key Shares, Threshold နဲ့ Recovery Process တွေကို သေချာစီစဉ်ထားဖို့ လိုအပ်ပါတယ်။

Initialization ပြီးသွားပြီလားဆိုတာ Status ပြန်စစ်ကြည့်ပါ။

```bash
vault status
```

```text
Initialized    true
Sealed         true
```

Vault က Initialize ဖြစ်သွားပေမယ့် Sealed ဖြစ်နေသေးတဲ့အတွက် Secret Read နဲ့ Write Operations တွေကို မလုပ်နိုင်သေးပါဘူး။

## Vault ကို Unseal လုပ်ပါမယ်

Vault ရဲ့ Encryption Barrier ကို ဖွင့်ဖို့ `vault operator unseal` Command ကို အသုံးပြုပါမယ်။

```bash
vault operator unseal
```

Prompt ပေါ်လာရင် Initialization လုပ်တုန်းက ရရှိထားတဲ့ Unseal Key ကို ထည့်ပါ။

Unseal Key ကို Command နောက်မှာ တိုက်ရိုက်ရေးတာမျိုး မလုပ်သင့်ပါဘူး။ Shell History ထဲမှာ ကျန်နေနိုင်တဲ့အတွက် Prompt ကနေ ထည့်ပေးတာ ပိုကောင်းပါတယ်။

ပြီးရင် Status ပြန်စစ်ပါ။

```bash
vault status
```

```text
Initialized    true
Sealed         false
```

`Sealed false` ဖြစ်သွားပြီဆိုရင် Vault Server က Request တွေကို လက်ခံဖို့ Ready ဖြစ်နေပါပြီ။

## Vault CLI ကနေ Login ဝင်ပါမယ်

Initialization လုပ်တုန်းက ရရှိထားတဲ့ Initial Root Token ကို အသုံးပြုပြီး Vault CLI ကနေ Login ဝင်ပါမယ်။

```bash
vault login
```

Prompt ပေါ်လာရင် Root Token ကို ထည့်ပါ။ Login အောင်မြင်သွားရင် Token Information နဲ့ ချိတ်ဆက်ထားတဲ့ Policy တွေကို မြင်ရပါမယ်။

Root Token မှာ Vault Permission အားလုံးရှိတဲ့အတွက် Production Application တွေမှာ Root Token ကို ထည့်ပြီး အသုံးပြုတာမျိုး မလုပ်သင့်ပါဘူး။ ဒီ Token ကို Local Training Lab အတွက်ပဲ အသုံးပြုပါမယ်။

Production မှာတော့ Application နဲ့ ကိုက်ညီတဲ့ Authentication Method, Role နဲ့ Least-privilege Policy တွေကို သီးခြား Configure လုပ်ပေးရမှာ ဖြစ်ပါတယ်။

## Vault Web UI ကို ဖွင့်ပါမယ်

Browser မှာ အောက်ပါ URL ကို ဖွင့်ပါ။

```text
http://127.0.0.1:8200/ui/
```

Login Method မှာ **Token** ကိုရွေးပြီး Root Token ကို အသုံးပြုကာ Login ဝင်ပါ။ Vault UI ထဲမှာ Secrets Engines, Access, Policies နဲ့ Tools စတဲ့ Menu တွေကို မြင်ရပါမယ်။

Screen Recording လုပ်နေတယ်ဆိုရင် Token Value အစစ် မပေါ်သွားအောင် သတိထားပါ။

## Seal နဲ့ Unseal ကို ပြန်စမ်းပါမယ်

Vault CLI မှာ Login ဝင်ထားပြီးနောက် Vault ကို Manual Seal လုပ်ကြည့်ပါမယ်။

```bash
vault operator seal
```

Status စစ်ကြည့်ပါ။

```bash
vault status
```

`Sealed true` ဖြစ်သွားရပါမယ်။ ဒီအချိန်မှာ Vault UI ကိုဖွင့်ထားရင်လည်း Vault က Sealed ဖြစ်နေကြောင်း ပြပါလိမ့်မယ်။

Vault ကို ပြန်အသုံးပြုဖို့ Unseal ပြန်လုပ်ပါ။

```bash
vault operator unseal
vault status
```

Prompt မှာ အရင်သိမ်းထားတဲ့ Unseal Key ကို ပြန်ထည့်ပေးပါ။ Status မှာ `Sealed false` ဖြစ်သွားရင် Vault ကို ပြန်အသုံးပြုလို့ရပါပြီ။

## Vault Server Restart ပြီး Data ရှိနေသေးလား စစ်ပါမယ်

ကျွန်တော်တို့က Storage Backend အနေနဲ့ Raft ကို အသုံးပြုထားတဲ့အတွက် Vault Data တွေကို `~/vault-lab/vault-data` Directory ထဲမှာ Persistent သိမ်းထားပါတယ်။

Terminal 1 မှာ `Ctrl+C` နှိပ်ပြီး Vault Server ကို ရပ်ပါ။ ပြီးရင် အောက်ပါ Command နဲ့ ပြန် Run ပါ။

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

Terminal 2 မှာ Status ပြန်စစ်ပါ။

```bash
vault status
```

Vault Server Restart ဖြစ်သွားပေမယ့် `Initialized true` ဖြစ်နေသေးတာကို မြင်ရပါမယ်။ Raft Storage ထဲမှာ Initialization Data ရှိနေပြီးသားဖြစ်တဲ့အတွက် `vault operator init` ကို နောက်တစ်ကြိမ် ထပ် Run စရာ မလိုပါဘူး။

Manual Unseal ကို အသုံးပြုထားတာဖြစ်တဲ့အတွက် Server Restart ပြီးရင် Vault က Sealed State နဲ့ ပြန်တက်လာပါမယ်။ အရင်သိမ်းထားတဲ့ Unseal Key ကို အသုံးပြုပြီး Unseal ပြန်လုပ်ပေးပါ။

```bash
vault operator unseal
vault status
```

## မကြာခဏ ကြုံရနိုင်တဲ့ Error တွေ

### Connection refused

Terminal 1 မှာ Vault Server Run နေသလား စစ်ပါ။ `VAULT_ADDR` ကလည်း `http://127.0.0.1:8200` ဖြစ်နေရပါမယ်။

```bash
echo $VAULT_ADDR
```

### Address already in use

Port `8200` ကို တခြား Process တစ်ခုက အသုံးပြုနေပြီးသား ဖြစ်နိုင်ပါတယ်။ အရင် Run ထားတဲ့ Vault Server ရှိမရှိ စစ်ပြီး သက်ဆိုင်ရာ Process ကို ရပ်ပေးဖို့ လိုအပ်ပါတယ်။

### Vault is sealed

Vault က Sealed State မှာ ရှိနေတဲ့အတွက် Secret Operations တွေကို ပြုလုပ်လို့ မရသေးတာ ဖြစ်ပါတယ်။ သိမ်းထားတဲ့ Unseal Key ကို အသုံးပြုပြီး Unseal လုပ်ပါ။

```bash
vault operator unseal
```

### Vault is already initialized

ဒီ Error ရရင် Vault Data ကို ဖျက်ပြီး Initialize ပြန်လုပ်တာမျိုး မလုပ်ပါနဲ့။ ရှိပြီးသား Storage ကို အသုံးပြုပြီး Status, Unseal နဲ့ Login Process ကိုပဲ ဆက်လုပ်ပါ။

## ဒီနေ့မှာ ဘာတွေ လေ့လာခဲ့လဲ?

ဒီနေ့မှာတော့ macOS ပေါ်မှာ HashiCorp Vault ကို Install လုပ်ပြီး Raft Storage ကို အသုံးပြုထားတဲ့ Normal Vault Server တစ်ခုကို Run ခဲ့ပါတယ်။

Vault Initialization ကို Storage တစ်ခုအတွက် တစ်ကြိမ်ပဲ ပြုလုပ်ရမယ်ဆိုတာ၊ Server Restart တိုင်း Manual Unseal ပြန်လုပ်ရတယ်ဆိုတာနဲ့ Unseal Key နဲ့ Root Token ရဲ့ အသုံးပြုပုံ မတူတာကိုလည်း လက်တွေ့စမ်းသပ်ခဲ့ပြီး ဖြစ်ပါတယ်။

နောက် Lesson တွေမှာတော့ KV Secrets Engine ကို အသုံးပြုပြီး Secret Create နဲ့ Read လုပ်တာ၊ Vault Policy နဲ့ Access Permission ကန့်သတ်တာ၊ Kubernetes Application တွေက Vault ဆီ Authenticate လုပ်တာတွေကို ဆက်လက်လေ့လာသွားပါမယ်။

## References

- [Install Vault](https://developer.hashicorp.com/vault/install)
- [Vault Server Configuration](https://developer.hashicorp.com/vault/docs/configuration)
- [Integrated Storage](https://developer.hashicorp.com/vault/docs/configuration/storage/raft)
- [Vault Operator Init](https://developer.hashicorp.com/vault/docs/commands/operator/init)
- [Vault Operator Unseal](https://developer.hashicorp.com/vault/docs/commands/operator/unseal)
