# IELTS Telegram Coach Bot (n8n + Google Gemini + ElevenLabs)

An **IELTS preparation bot for Telegram**, built entirely in **n8n**.  
The bot helps students practice **Speaking, Listening, Reading, and Writing** by combining:

- Telegram Bot API  
- Google Gemini (chat + audio / speech-to-text)  
- ElevenLabs (text-to-speech)  
- SerpAPI (for official/sample IELTS materials)  
- n8n LangChain nodes (agents, tools, memory)

The bot acts like a **friendly IELTS examiner & coach**: it gives tasks, evaluates answers with band scores, and responds with both **voice messages and text summaries**. 

---

## ✨ Features

- **Telegram-based IELTS coach**
  - Text & voice interaction via a single Telegram bot.
  - Automatic routing of **voice vs text** using a `Switch` node.

- **Speaking & Listening coach (voice-first)**
  - Voice messages from students are **transcribed with Google Gemini**.
  - Gemini-powered **“Assistant Agent”** evaluates speaking on:
    - Fluency & Coherence  
    - Lexical Resource  
    - Grammatical Range & Accuracy  
    - Pronunciation  
  - Sends back feedback as:
    - **Voice reply** (ElevenLabs TTS)  
    - Short **text copy** for clarity in Telegram. :contentReference[oaicite:1]{index=1}  

- **Writing evaluation (Task 1 & Task 2)**
  - `EvaluateWriting` tool node:
    - Uses IELTS rubric (TR, CC, LR, GRA)
    - Returns category bands, **overall band score**, and **2–4 improvement tips**.

- **Automatic writing prompts**
  - `GenerateWritingPrompt` tool:
    - Creates **Task 1 / Task 2** prompts with proper instructions and word limits.

- **Quizzes & reading practice**
  - `GenerateQuiz` tool:
    - Builds **5-question** Reading/Grammar quizzes (MCQ with answers).  
  - `ReadingPractice` tool:
    - Generates a short IELTS-style passage + **5 mixed questions** + answer key.

- **Official IELTS material links**
  - `WebIELTSSamples` tool:
    - Uses **SerpAPI** to fetch links from trusted sites  
      (`ielts.org`, `cambridgeenglish.org`, `britishcouncil.org`, etc.).

- **Per-user conversation memory**
  - Multiple `memoryBufferWindow` nodes store **short-term context** per chat:
    - Session key = `Telegram chat.id`
    - Context window length = 10 messages (per memory node).

---

## 🧱 Workflow Architecture (High-level)

**Main flow:**

1. **`Telegram Trigger1`**
   - Listens for messages (text or voice) from your Telegram bot.

2. **`Switch`**
   - Branch **Voice**:  
     - `Get a file` → `Transcribe a recording` (Gemini audio)  
     - Transcribed text → `Assistant Agent`
   - Branch **Text**:  
     - `Set field` → `Assistant Agent`

3. **`Assistant Agent` (LangChain Agent)**
   - System prompt: “IELTS Speaking, Listening, Reading & Writing Coach”.  
   - Decides whether to:
     - Chat normally, or  
     - Call one of the tools:
       - `WritingReadingQuizes` (main tool wrapper)
       - `WebIELTSSamples`

4. **Tool graph via `WritingReadingQuizes`**
   - Connected tools:
     - `EvaluateWriting`
     - `GenerateWritingPrompt`
     - `GenerateQuiz`
     - `ReadingPractice`
   - Each has its own **Gemini chat model** + **memory** instance.

5. **Web search**
   - `SerpAPI` + `WebIELTSSamples` for external IELTS materials.

6. **Output**
   - Text: `Send a text message1` (Telegram)  
   - Voice: `Convert text to speech` (ElevenLabs) → `Send an audio file` (Telegram)

---

## 🛠️ Tech Stack

- **n8n** (workflow automation & orchestration)
- **Telegram Bot API** (bot interface)
- **Google Gemini**
  - Chat models via `lmChatGoogleGemini`
  - Audio transcription via `googleGemini` (audio)
- **LangChain for n8n**
  - Agents, tools, and memory (`memoryBufferWindow`)
- **ElevenLabs**
  - Text-to-speech (voice “Sarah” in this example)
- **SerpAPI**
  - Web search for official IELTS resources

---

## 📦 Getting Started

### 1. Prerequisites

- A running **n8n instance** (self-hosted or n8n Cloud)
- **Telegram bot token**
  - Create using **@BotFather** on Telegram.
- **Google Gemini / PaLM API key**
- **ElevenLabs API key**
- **SerpAPI key**

---

### 2. Import the Workflow

1. Save the provided JSON as `ielts-telegram-bot.json`.
2. In n8n:
   - Go to **Workflows → Import from File**.
   - Select `ielts-telegram-bot.json`.
   - Save the workflow.

---

### 3. Configure Credentials

In n8n, create or update credentials so the node names match your setup:

- **Telegram API**
  - Used by `Telegram Trigger1`, `Get a file`, `Send a text message1`, and `Send an audio file`.
- **Google Gemini / PaLM**
  - Used by:
    - `Google Gemini Chat Model` (and 1–6 variants)
    - `googleGemini` audio node (`Transcribe a recording`)
- **ElevenLabs API**
  - Used by `Convert text to speech`.
- **SerpAPI**
  - Used by `SerpAPI` node.

If your credential names differ from the JSON, just open each node and select your own credentials from the dropdown.

---

### 4. Connect Telegram Webhook

1. Open the `Telegram Trigger1` node in n8n.
2. Copy the **Webhook URL** shown there.
3. In Telegram (**@BotFather**):
   - Run `/setdomain` or `/setwebhook` depending on your n8n hosting.
   - Set the webhook to the URL from the node.
4. Click **“Test”** or **“Execute Node”** for `Telegram Trigger1` to confirm that updates arrive.

---

### 5. Activate the Workflow

- Turn the workflow **Active** in n8n.
- Send a message to your Telegram bot:
  - `hi` → it should introduce itself as your IELTS coach.
  - Send a **voice message** → it should transcribe and respond with voice + text.

---

## 💡 Example Interactions

You can try:

- **Speaking practice**
  - “Give me an IELTS Speaking Part 1 question.”
  - Send a voice answer → bot replies with band estimate + 1 tip.

- **Writing evaluation**
  - “Please evaluate this Task 2 essay:” and paste your essay.
  - Bot returns **TR, CC, LR, GRA**, overall band, and improvement tips.

- **Writing prompt**
  - “Give me an IELTS Writing Task 2 question about technology.”

- **Quizzes**
  - “Give me a grammar quiz.”
  - “Make a reading quiz for B1 level.”

- **Reading practice**
  - “I want reading practice on environmental issues.”

- **Official samples**
  - “Send me official IELTS listening practice tests.”

---

## 🧭 Customization

- Change the **system prompts** in:
  - `Assistant Agent`
  - `WritingReadingQuizes`
  - Individual tool nodes (e.g., `EvaluateWriting`, `GenerateQuiz`)  
- Adjust:
  - Context window sizes in `memoryBufferWindow` nodes.
  - Voice selection in `Convert text to speech`.
  - Language level (e.g., A2–C1) in quiz and reading prompts.

---


## 🙋 Author

**Kashif Khan**  
IELTS / Machine Learning / Automation enthusiast.  

Feel free to open issues or pull requests if you improve the workflow or add new IELTS tools!
