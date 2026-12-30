<div align="center">

# ☁ Baadal

**Aapka apna Abliterated AI companion, Windows ke liye.**
<br>

<a href="https://github.com/Aakashsaini-0/baadal-updates/releases/latest/download/BaadalSetup.exe">
  <img src="https://img.shields.io/badge/⬇%20Download%20Baadal-Windows%2010%20%2F%2011-8b7cf6?style=for-the-badge&logo=windows&logoColor=white" alt="Download Baadal for Windows" height="56">
</a>

<br><br>

<img src="https://img.shields.io/github/v/release/Aakashsaini-0/baadal-updates?label=latest&color=8b7cf6" alt="latest version">
<img src="https://img.shields.io/github/downloads/Aakashsaini-0/baadal-updates/total?color=8b7cf6" alt="downloads">

</div>

---

### Install in 3 steps
1. **Download** above (`BaadalSetup.exe`, about 48 MB).
2. Open it and press **Install**. Admin password is not needed, and everything unpacks by itself.
3. Baadal opens. In **Settings**, pick a provider (Gemini / DeepSeek / OpenAI / Ollama …) and paste your API key. There is a "API key kahan milegi?" link right there.

> **Windows SmartScreen** may say *"Windows protected your PC"* the first time. Click **More info → Run anyway**.

📱 **Phone se chalana hai?** [Permanent server banane ka aasaan tareeka, step by step](#-permanent-server-phone-se-baadal-kahin-se-bhi)

### What you get
- 💬 Chat with a warm, flirty-but-respectful companion who has moods
- ⚡ Type **`/`** for 20 quick commands (`/new`, `/retry`, `/copy`, `/export`, `/mood`, `/model` …)
- 🗂 All chats are saved on your PC, listed in the sidebar
- ⚡ PC control **auto-run**: commands turant chalti hain, koi popup nahi (Settings me confirm on/off)
- 🔄 **Updates arrive by themselves**: when a new version is out, Baadal shows *"Update karo"*. One click and it's done.

## 🌍 Permanent server: phone se Baadal, kahin se bhi

Phone aur PC **ek hi Wi-Fi** par hain? Tab server ki zaroorat nahi. Baadal mein `/connect wifi` likhiye, bas.

Ghar se **bahar** se bhi PC chalana hai? Tab apna khud ka free server banaiye. Ek baar banana hai, phir hamesha online rehta hai.

- 💸 **Free:** Cloudflare ka free plan kaafi hai
- ⏱ **Time:** lagbhag 5 se 10 minute
- 🧑‍💻 **Coding:** bilkul nahi, bas neeche ki lines copy-paste

### Pehle ye do cheezein
1. PC par **Baadal v7.0 ya naya**. Server ki files usi ke saath aati hain, alag download nahi karni.
2. Phone mein **[Baadal app](https://github.com/Aakashsaini-0/baadal-android/releases/latest)**.

### Step 1: Free Cloudflare account banaiye
[dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up) kholiye, email aur password daaliye. Phir apne email mein aaya **verify** link dabaiye.

### Step 2: Node.js install kijiye
**Start** dabaiye, `cmd` likhiye aur **Command Prompt** kholiye. (PowerShell nahi, usme ye commands ruk sakti hain.) Ye line paste karke Enter dabaiye:

```bat
winget install OpenJS.NodeJS.LTS
```

Poora hone par Command Prompt **band karke dobara kholiye**. Node.js pehle se hai to ye step chhod dijiye.

### Step 3: Server ke folder mein jaiye
```bat
cd /d "%LOCALAPPDATA%\Programs\Baadal\app\relay"
```

### Step 4: Cloudflare mein login
```bat
npx wrangler@4 login
```

- `Ok to proceed? (y)` aaye to `y` likh kar Enter.
- Browser khulega. **Allow** dabaiye, phir Command Prompt par wapas aaiye.

### Step 5: Server chalu kijiye
```bat
npx wrangler@4 deploy
```

- Pehli baar ye **workers.dev** ke liye ek naam poochega. `y` dabaiye aur koi bhi chhota naam likhiye, jaise `mera-naam`.
- Aakhir mein aapke server ka address dikhega. **Ise copy kar lijiye:**

```
https://baadal-relay.mera-naam.workers.dev
```

Jaanchne ke liye ise browser mein kholiye. `Baadal relay is running.` dikhna chahiye. Naya address chalu hone mein kuch minute lag sakte hain.

### Step 6: PC par account banaiye (turant)
1. Baadal mein likhiye: `/connect server`
2. **Server:** Step 5 wala address
3. **Name:** koi naam, 3 se 32 akshar (a-z, 0-9)
4. **Password:** kam se kam 10 akshar
5. **Create account** dabaiye

> ⚠️ **Ye step turant kijiye.** Server par sirf **pehla** account banta hai. Uske baad koi aur aapke server par account nahi bana sakta.

### Step 7: Phone ko jodiye
1. Phone mein Baadal app kholiye aur **Permanent server** chuniye
2. Wahi **Server**, **Name** aur **Password** daaliye, phir **Sign in**
3. PC par Baadal poochega ki phone ko aane dena hai ya nahi. **Allow** dabaiye

🎉 **Ho gaya!** Ab phone kahin se bhi judega. Bas PC on ho aur Baadal khula ho.

### Kuch atak jaaye to

| Kya dikha | Kya karein |
|---|---|
| `'npx' is not recognized` | Command Prompt band karke dobara kholiye. Phir bhi aaye to Step 2 dobara |
| `The system cannot find the path specified` | Baadal install nahi hai ya purana hai. [Naya install kijiye](https://github.com/Aakashsaini-0/baadal-updates/releases/latest) |
| Deploy email verify karne ko kahe | Cloudflare ke email ka link dabaiye, phir Step 5 dobara |
| Phone par "Your PC did not come" | PC on hai? Baadal khula hai? PC par `/connect server` mein usi account se sign in hai? |
| "Too many wrong tries" | 15 minute rukiye |
| "This server already has its owner's account" | Account ban chuka hai. **Sign in** kijiye, Create account nahi |
| Password bhool gaye | Step 3 karke `npx wrangler@4 delete` chalaiye, phir Step 5 se dobara |

### Kya ye safe hai?
- Phone aur PC ke beech sab kuch **encrypted** rehta hai. Server use sirf aage bhejta hai, padh nahi sakta.
- Aapka password server tak jaata hi nahi. Server par account ka naam aur password se bana hash rehta hai. Chat ya log kuch nahi.
- Server **aapke apne** Cloudflare account mein hai.

### Free limit
Free plan mein roz 100,000 requests milti hain. Khatam ho jaayein to server subah **5:30 baje (IST)** phir chalta hai. Ghar ke Wi-Fi par phone seedha PC se judta hai, tab server kharch nahi hota.

---

### Privacy
Your chats, settings and API key stay **only on your PC** (`%APPDATA%\BaadalGUI`).
Nothing is sent anywhere except to the AI provider you choose.
Every update is digitally signed; Baadal refuses any update that isn't.

<div align="center"><sub>Windows 10 / 11 (64-bit) · no account needed</sub></div>
