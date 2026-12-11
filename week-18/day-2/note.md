# HashiCorp Vault Installation, Initialization, Seal & Unseal

ဒီ Lab မှာ macOS ပေါ်မှာ HashiCorp Vault ကို install လုပ်ပြီး Integrated Storage (Raft) သုံးထားတဲ့ Single-node Vault Server တစ်ခုကို ကိုယ်တိုင်တည်ဆောက်ပါမယ်။

အဓိကလေ့လာမယ့်အရာတွေက—

- Homebrew နဲ့ Vault install လုပ်ခြင်း
- `vault.hcl` server configuration ရေးခြင်း
- Normal Vault Server ကို run ခြင်း
- Vault ကို ပထမဆုံး initialize လုပ်ခြင်း
- Seal နှင့် Unseal state ကို စမ်းသပ်ခြင်း
- CLI နှင့် Web UI ကနေ login ဝင်ခြင်း
- Server restart ပြီး data persistence ကိုစစ်ခြင်း

Lab Environment:

```text
Operating System : macOS
Package Manager  : Homebrew
Vault Mode       : Single-node server (not dev mode)
Storage          : Integrated Storage (Raft)
Local Address    : http://127.0.0.1:8200
```

> ဒီ configuration က local lab အတွက်ပဲဖြစ်ပါတယ်။ HTTP, localhost listener နဲ့ `disable_mlock` ကို ရိုးရှင်းအောင်သုံးထားတာဖြစ်ပြီး Production configuration မဟုတ်ပါဘူး။ Port `8200` ကို Internet ပေါ် တိုက်ရိုက်မဖွင့်ပါနဲ့။ Unseal Key နဲ့ Root Token ကို screenshot, note, GitHub repository သို့မဟုတ် screen recording ထဲ မပြပါနဲ့။

## 1. macOS မှာ Vault Install လုပ်မယ်

Homebrew ရှိမရှိ အရင်စစ်ပါ။

```bash
brew --version
```

HashiCorp tap ကိုထည့်ပြီး Vault ကို install လုပ်ပါ။

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/vault
```

Installation ပြီးရင် version စစ်ပါ။

```bash
vault version
```

Version number ထွက်လာရင် Vault CLI ကိုအသုံးပြုလို့ရပါပြီ။

## 2. Lab Folder ပြင်ဆင်မယ်

```bash
mkdir -p ~/vault-lab/vault-data
cd ~/vault-lab
```

Server configuration အတွက် `vault.hcl` file တည်ဆောက်ပါ။

```bash
touch vault.hcl
```

Folder structure က အောက်ပါပုံစံဖြစ်ရပါမယ်။

```text
~/vault-lab/
├── vault.hcl
└── vault-data/
```

## 3. `vault.hcl` ရေးမယ်

`~/vault-lab/vault.hcl` ကို editor နဲ့ဖွင့်ပြီး အောက်ပါ configuration ကိုထည့်ပါ။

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

| Setting | အသုံးပြုပုံ |
|---|---|
| `ui = true` | Vault Web UI ကိုဖွင့်ပေးပါတယ်။ |
| `storage "raft"` | Vault data ကို local disk ပေါ် persistent သိမ်းပေးပါတယ်။ |
| `path` | Raft data သိမ်းမယ့် directory ဖြစ်ပါတယ်။ |
| `node_id` | Vault node ရဲ့ unique identifier ဖြစ်ပါတယ်။ |
| `listener` | Localhost ရဲ့ TCP port `8200` မှာ request လက်ခံပါတယ်။ |
| `tls_disable = true` | Local lab အတွက် HTTP ကိုသုံးထားပါတယ်။ |
| `api_addr` | Client တွေ Vault ကိုဆက်သွယ်မယ့် address ဖြစ်ပါတယ်။ |
| `cluster_addr` | Vault node အချင်းချင်းဆက်သွယ်မယ့် internal address ဖြစ်ပါတယ်။ |
| `disable_mlock = true` | ဒီ local lab environment အတွက် `mlock` ကိုပိတ်ထားပါတယ်။ |

Raft path ကို `./vault-data` လို့ relative path သုံးထားတဲ့အတွက် Vault Server ကို `~/vault-lab` directory ထဲကနေ run ပါမယ်။

## 4. Vault Server ကို Run မယ် — Terminal 1

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

Vault Server စတင်ပြီး log တွေထွက်လာပါမယ်။ **Terminal 1 ကို မပိတ်ပါနဲ့။**

> ဒီ command က normal Vault Server ကို run တာဖြစ်ပါတယ်။ `vault server -dev` မဟုတ်တဲ့အတွက် Vault က auto initialize နဲ့ auto unseal မလုပ်ပါဘူး။

## 5. Vault Status စစ်မယ် — Terminal 2

Terminal အသစ်တစ်ခုဖွင့်ပြီး Vault CLI ကဆက်သွယ်မယ့် address ကိုသတ်မှတ်ပါ။

```bash
export VAULT_ADDR="http://127.0.0.1:8200"
vault status
```

Initialize မလုပ်ခင် status က အောက်ပါပုံစံဖြစ်ပါမယ်။

```text
Initialized    false
Sealed         true
```

Initialize သို့မဟုတ် Unseal မလုပ်ရသေးခင် command exit status က non-zero ဖြစ်နိုင်ပါတယ်။ ဒီနေရာမှာ `Initialized` နဲ့ `Sealed` state ကိုအဓိကကြည့်ပါ။

## 6. Vault ကို Initialize လုပ်မယ်

```bash
vault operator init -key-shares=1 -key-threshold=1
```

ဒီ Lab မှာ လွယ်ကူအောင် Unseal Key Share တစ်ခုနဲ့ Threshold တစ်ခုကိုသုံးထားပါတယ်။ Production မှာ key shares တွေကို လူတစ်ယောက်တည်းဆီ မထားဘဲ recovery process သေချာစီစဉ်ရပါမယ်။

Command run ပြီးရင် အောက်ပါ sensitive values နှစ်ခုရပါမယ်။

```text
Unseal Key 1: <keep-this-private>
Initial Root Token: <keep-this-private>
```

Unseal Key နဲ့ Root Token ကို လုံခြုံတဲ့နေရာမှာသိမ်းပါ။ ဒီ values ပျောက်သွားရင် lab ကိုဆက်လုပ်လို့မရပါဘူး။

## 7. Sealed State ကိုစစ်မယ်

```bash
vault status
```

Expected result:

```text
Initialized    true
Sealed         true
```

Vault က initialize ဖြစ်သွားပေမယ့် sealed ဖြစ်နေသေးတဲ့အတွက် normal secret operations တွေကို မလုပ်နိုင်သေးပါဘူး။

## 8. Vault ကို Unseal လုပ်မယ်

```bash
vault operator unseal
```

Prompt ပေါ်လာရင် Step 6 မှာသိမ်းထားတဲ့ **Unseal Key** ကိုထည့်ပါ။

> Unseal Key ကို command နောက်မှာ တန်းမရေးပါနဲ့။ Shell history နဲ့ screen recording ထဲ ကျန်ခဲ့နိုင်ပါတယ်။

Status ပြန်စစ်ပါ။

```bash
vault status
```

Expected result:

```text
Initialized    true
Sealed         false
```

## 9. Vault CLI ကနေ Login ဝင်မယ်

```bash
vault login
```

Prompt ပေါ်လာရင် သိမ်းထားတဲ့ **Initial Root Token** ကိုထည့်ပါ။

Vault နဲ့ချိတ်ဆက်နိုင်ပြီလား စစ်ပါ။

```bash
vault status
```

Initial Root Token မှာ permission အကုန်ရှိပါတယ်။ ဒီ training lab အတွက်ပဲသုံးပါ။ Production Application တွေအတွက် သက်ဆိုင်ရာ Auth Method နဲ့ Least-privilege Policy ကိုသုံးရပါမယ်။

## 10. Vault Web UI ကိုဖွင့်မယ်

Browser မှာ အောက်ပါ URL ကိုဖွင့်ပါ။

**http://127.0.0.1:8200/ui/**

Authentication Method မှာ **Token** ကိုရွေးပြီး Root Token နဲ့ login ဝင်ပါ။

Screen recording လုပ်နေတယ်ဆိုရင် Token တန်ဖိုးကို မပြမိအောင်သတိထားပါ။

## 11. Seal နဲ့ Unseal ကို ထပ်စမ်းမယ်

**Terminal 2** မှာ login ဝင်ထားပြီးနောက် Vault ကို seal လုပ်ပါ။

```bash
vault operator seal
```

Status စစ်ပါ။

```bash
vault status
```

`Sealed true` ဖြစ်သွားရပါမယ်။ Sealed ဖြစ်နေချိန်မှာ Secret တွေကိုဖတ်လို့မရပါဘူး။

Vault ကိုပြန် unseal လုပ်ပါ။

```bash
vault operator unseal
```

သိမ်းထားတဲ့ Unseal Key ကိုထည့်ပြီး status ပြန်စစ်ပါ။

```bash
vault status
```

`Sealed false` ဖြစ်သွားရပါမယ်။

CLI က authentication ပြန်တောင်းရင် `vault login` ကို run ပြီး Root Token ထည့်ပါ။

## 12. Vault Server Restart စမ်းမယ်

Vault data ကို `~/vault-lab/vault-data` ထဲမှာ persistent သိမ်းထားပါတယ်။

**Terminal 1** မှာ `Ctrl+C` နှိပ်ပြီး Vault Server ကိုရပ်ပါ။ ပြီးရင် ပြန် run ပါ။

```bash
cd ~/vault-lab
vault server -config=./vault.hcl
```

**Terminal 2** မှာ status ပြန်စစ်ပါ။

```bash
vault status
```

Manual unseal သုံးထားတဲ့အတွက် restart ပြီးရင် Vault က sealed state နဲ့ပြန်တက်လာပါမယ်။ အရင်သိမ်းထားတဲ့ Key နဲ့ပဲ unseal ပြန်လုပ်ပါ။

```bash
vault operator unseal
vault status
```

> `vault operator init` ကို ထပ်မလုပ်ပါနဲ့။ Initialize လုပ်ထားတဲ့ data က Raft storage directory ထဲမှာရှိနေပြီးသားဖြစ်ပါတယ်။

## 13. မကြာခဏတွေ့ရတဲ့ Error များ

| ပြဿနာ | စစ်ဆေးရမည့်အချက် |
|---|---|
| `brew: command not found` | [Homebrew](https://brew.sh/) ကိုအရင် install လုပ်ပါ။ |
| `vault: command not found` | Vault installation နဲ့ shell `PATH` ကိုစစ်ပါ။ |
| Connection refused | Terminal 1 မှာ Vault run နေသလား၊ `VAULT_ADDR` မှန်သလားစစ်ပါ။ |
| Address already in use | Port `8200` ကိုသုံးနေတဲ့ process ရှိနေပါတယ်။ အဲ့ဒီ process ကိုအရင်ရပ်ပါ။ |
| `server is not yet initialized` | Storage အသစ်ဆိုရင် `vault operator init` ကိုတစ်ကြိမ်ပဲ run ပါ။ |
| `Vault is sealed` | သိမ်းထားတဲ့ Unseal Key နဲ့ `vault operator unseal` လုပ်ပါ။ |
| `permission denied` | Token, authentication နဲ့ ချိတ်ထားတဲ့ policy ကိုစစ်ပါ။ |
| `Vault is already initialized` | Data ကိုမဖျက်ပါနဲ့။ Status စစ်ပြီး unseal/login ဆက်လုပ်ပါ။ |
| Web UI မဖွင့်နိုင်ခြင်း | Server run နေသလား၊ `ui = true` ဖြစ်သလားစစ်ပြီး `/ui/` URL ကိုဖွင့်ပါ။ |

## 14. Lab ပြီးရင် ရထားရမယ့် Result

- Vault CLI ကို Homebrew နဲ့ install လုပ်ထားနိုင်ခြင်း
- `vault.hcl` နဲ့ normal Vault Server run နိုင်ခြင်း
- Raft Storage ဘယ်နေရာမှာသိမ်းထားလဲ နားလည်ခြင်း
- Initialize ကို storage တစ်ခုအတွက် တစ်ကြိမ်ပဲလုပ်ရမယ်ဆိုတာ သိခြင်း
- Seal နဲ့ Unseal ရဲ့ကွာခြားချက်ကို လက်တွေ့စမ်းထားခြင်း
- Root Token နဲ့ Unseal Key ရဲ့တာဝန် မတူတာကိုနားလည်ခြင်း
- CLI နဲ့ Web UI နှစ်ခုလုံးကနေ login ဝင်နိုင်ခြင်း
- Restart ပြီးနောက် data persistence နဲ့ sealed state ကိုစစ်ထားခြင်း

## နောက် Lesson မှာ ဘာဆက်လုပ်မလဲ?

Vault Server ကိုတည်ဆောက်ပြီး operational ဖြစ်အောင်လုပ်နိုင်ပါပြီ။ နောက် Lesson တွေမှာ KV Secret Engine ကိုသုံးပြီး Secret ရေးခြင်း/ဖတ်ခြင်း၊ Policy နဲ့ access ကန့်သတ်ခြင်း၊ Application နဲ့ Kubernetes ကနေ Vault ကို authenticate လုပ်ခြင်းတွေ ဆက်လေ့လာနိုင်ပါပြီ။

## References

- [Install Vault](https://developer.hashicorp.com/vault/install)
- [Vault Configuration](https://developer.hashicorp.com/vault/docs/configuration)
- [Integrated Storage](https://developer.hashicorp.com/vault/docs/configuration/storage/raft)
- [Vault Operator Init](https://developer.hashicorp.com/vault/docs/commands/operator/init)
- [Vault Operator Unseal](https://developer.hashicorp.com/vault/docs/commands/operator/unseal)

**Video 3 — KV Secrets Engine: Store and Retrieve Secrets**

Reuse the same `~/vault-lab` directory and Vault server. You do **not** need to initialize it again.

## Official references

- [Install HashiCorp Vault](https://developer.hashicorp.com/vault/install)
- [Integrated Storage (Raft) Configuration](https://developer.hashicorp.com/vault/docs/configuration/storage/raft)
- [TCP Listener Configuration](https://developer.hashicorp.com/vault/docs/configuration/listener/tcp)
- [Vault `operator init` Command](https://developer.hashicorp.com/vault/docs/commands/operator/init)
- [Vault Raft Storage Tutorial](https://developer.hashicorp.com/vault/tutorials/raft/raft-storage)
