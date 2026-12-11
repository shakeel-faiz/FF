# Google AI Studio Mukammal Tutorial (Developers Ke Liye Guide)

**Google AI Studio** (`aistudio.google.com`) Google ka aik muft (free) web-based AI workshop aur playground hai. Isay aap **"Developers ke liye ChatGPT"** samajh sakte hain jahan aap ko 1 Million (10 Lakh) tokens tak ki bari memory, mukhtalif Gemini models, aur API keys bilkul free milti hain.

---

## 1. Google AI Studio Kya Hai aur Kyun Khaas Hai?

Aam Gemini App (`gemini.google.com`) aur ChatGPT mein bari code files upload karne par limits aa jati hain, jabke Google AI Studio mein aap ko yeh faiday milte hain:

* **100% Free Tier:** Sirf apni aam Gmail ID se login karein; kisi credit card ki zaroorat nahi.
* **1 Million (10 Lakh) Tokens Memory:** Aap pooray ke pooray coding projects (70,000+ lines code) bina parts kiye aik hi baar mein upload kar sakte hain.
* **Full Model Control:** Right-side panel se aap khud model (Gemini Pro, Flash, Flash-Lite), Temperature (creativity), aur System Instructions set kar sakte hain.
* **API Key Generation:** Apne VS Code extensions (jaise Kilo Code ya Cline) ke liye muft API keys yahin se banti hain.

---

## 2. Shuru Kaise Karein? (Step-by-Step Setup)

1. Apne browser mein **`aistudio.google.com`** kholein.
2. Apni **Gmail ID** se Sign In karein aur Terms & Conditions accept karein.
3. Left menu mein **"Create Prompt"** (ya **Chat**) par click karein. Aap ke samne aik saaf chat screen khul jayegi.

---

## 3. Screen Ke Ahem Hissay (Interface Overview)

Google AI Studio ki screen 3 bunyadi hisson mein banti hoti hai:

### A. Left Sidebar (Menu)
* **Create Prompt:** Nayi chat ya coding session shuru karne ke liye.
* **My Library:** Aap ki purani chats aur prompts khud-ba-khud aap ki **Google Drive** mein save hoti rehti hain.
* **Get API Key:** VS Code ya apni apps mein lagane ke liye API key banane ka button.

### B. Center Area (Chat & System Instructions)
* **System Instructions (Top Box):** Yahan aap AI ko independent role dete hain (maslan: *"Tum aik senior React aur Laravel developer ho. Hamesha poori file ka code dena aur Roman Urdu mein samjhana."*). Yeh instructions poori chat mein yaad rehti hain.
* **Prompt Box (Bottom):** Yahan aap apne sawalat likhte hain aur **`+` (Add)** button daba kar apni code files, PDFs, images, ya Google Drive se folders attach karte hain.

### C. Right Sidebar (Run Settings - Sab Se Zaroori)
Yahan se aap AI ke dimagh ko control karte hain:

| Setting | Kya Kaam Karti Hai? | Coding Ke Liye Best Value |
| :--- | :--- | :--- |
| **Model** | AI model select karne ke liye | **Gemini 3.5 Flash-Lite** (fast edits ke liye) ya **Gemini Pro** (mushkil logic ke liye) |
| **Temperature** | AI ki creativity vs accuracy control karti hai (0 se 2 tak) | **0.0 se 0.2** (Is se AI tukkay nahi lagata aur bilkul accurate code likhta hai) |
| **Thinking / Reasoning** | Mushkil sawalon par gehri soch (agar model mein available ho) | Complex bugs ke liye **On / Medium** rakhein |
| **Output Length** | Jawab ki maximum lambai | Maximum par hi rehne dein taake code beech mein na kate |
| **Tools (Code Execution / Search)** | Google Search ya Python code run karne ki sahulat | Zaroorat ke mutabiq On/Off karein |

---

## 4. Apne Coding Projects Kaise Banwayein? (Best Workflow)

Agar Kilo Code mein API "High Demand" error de, toh Google AI Studio ko is tarah istemal karein:

### Step 1: Poore Project Ko Aik File Mein Badlein (Repomix)
Apne VS Code terminal mein project folder kholein aur yeh command chalayein:
```bash
npx repomix
```
Yeh command aap ke project ki tamam zaroori files ko jama karke **`repomix-output.xml`** naam ki aik file bana degi (aur `node_modules` ya `.git` ko khud ignore kar degi).

### Step 2: File Upload aur System Prompt Set Karein
1. Google AI Studio mein nayi chat kholein.
2. Right side par **Temperature ko `0.1`** par set karein.
3. **System Instructions** mein yeh likhein:
   > "Tum aik expert software developer ho. Di gayi codebase ko dhyan se parho. Jab bhi kisi file mein tabdeeli karo, mujhe us poori updated file ka mukammal code dena—beech mein '// ... existing code' likh kar code chhupana mat."
4. Neeche chat box mein **`+`** par click karke **`repomix-output.xml`** upload karein.

### Step 3: Kaam Karwayein aur VS Code Mein Paste Karein
Ab aap AI se pooch sakte hain:
* *"Is project mein authentication ka bug kahan aa raha hai? Fix karke poori file do."*
* *"Is mein aik naya dashboard page add karo jo mojooda design aur structure ko follow kare."*

AI jo code de, usay copy karke apne VS Code mein paste karein.

---

## 5. Free API Key Kaise Banayein? (Kilo Code / Cline Ke Liye)

1. Left menu mein **"Get API Key"** par click karein.
2. **"Create API Key"** button dabayein.
3. Aik project select karein (ya "Create API key in new project" par click karein).
4. Jo key screen par aaye usay copy karke apne VS Code ke **Kilo Code** mein paste kar dein.

---

## 6. Zaroori Tips aur Limits (Free Tier)

* **Data Privacy:** Free tier par Google aap ke prompts ko models behtar banane ke liye review kar sakta hai. Is liye apni company ka secret code, passwords, ya `.env` files kabhi bhi personal free account par upload na karein.
* **Rate Limits:** Free web interface par aap aaram se din bhar kaam kar sakte hain, lekin agar aik minute mein bohot zyada requests bhejein toh 30–60 seconds ka waqfa lein.
* **Nayi Chat Kab Banayein?** Jab aik feature mukammal ho jaye aur naya kaam shuru karna ho, toh **"Create Prompt"** par click karke nayi chat kholein aur fresh `repomix-output.xml` upload karein taake AI confuse na ho.
