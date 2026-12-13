# 😂 Meme Reply Bot

**English** | [العربية](README.ar.md)

Tell the bot what happened, and it replies the way a friend in a group chat would: a short caption and a couple of reaction GIFs. You choose the tone (Friendly, Mean, Sarcastic, Dramatic or Chaotic).

> 🎓 Solo learning project, built while following the lessons of the **Agentic AI Bootcamp** (Saudi Digital Academy × WeCloudData) to practice Streamlit and LLM app development.

![Home screen](screenshots/home.png)

![Example reply in Friendly mode](screenshots/chat.png)

## Features

- **5 meme modes**, each with its own voice and style of GIF:

  | Mode | Vibe |
  |------|------|
  | 🤗 Friendly | warm, supportive, on your side |
  | 😈 Mean | savage roast, zero sympathy |
  | 🙃 Sarcastic | dry, deadpan, heavy eye-roll |
  | 🎭 Dramatic | everything is a catastrophe |
  | 🤪 Chaotic | unhinged, random, no thoughts |

- **Chat history** that stays for the session, with a message counter and a **Clear chat** button.
- **Robust under failure.** If the model's output can't be parsed, the bot builds a search from your own words. If one GIF search fails, it tries the next one. A failed request never breaks the chat.

## How it works

1. **Plan.** An OpenAI model (through LangChain) reads your message, works out the feeling behind it, and suggests 3 short GIF search phrases that fit the chosen mode.
2. **Search.** Each phrase is searched on DuckDuckGo Images (via `ddgs`), filtered to GIFs only. A small loop guard skips near-duplicate searches and caps the number of searches.
3. **Caption.** The model writes a one-line reply (10 words or fewer) in the mode's voice.
4. **Show.** The caption and the top 2 unique GIFs appear in the chat.

## Run it locally

You need **Python 3.13** (other recent versions may work) and an **OpenAI API key**.

```powershell
# 1. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1        # macOS/Linux: source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt
```

3. Create `.streamlit/secrets.toml` and add your key:

   ```toml
   OPENAI_API_KEY = "your-key-here"
   ```

4. Start the app:

   ```powershell
   streamlit run streamlit_app.py
   ```

   Then open **http://localhost:8501** in your browser.

> **Tip:** If `pip install` fails with `Read timed out`, your connection is slow. Retry with
> `pip install --default-timeout=120 --retries 10 -r requirements.txt`.

## Configuration

| What | Where |
|------|-------|
| Model | `MODEL` in `meme_bot.py` (default `gpt-5.4-mini`) |
| Modes, voices, GIF styles | the `MODES` dict in `meme_bot.py` |
| GIFs per reply | `how_many=2` in `streamlit_app.py` |

## Security

- Your API key lives only in `.streamlit/secrets.toml`, which is listed in `.gitignore`. Never commit it.
- The caption prompt tells the model to stay funny, not hateful: no slurs and no jokes about appearance, identity, race, gender or religion. This applies in Mean mode too.

## Tech stack

[Streamlit](https://streamlit.io) · [LangChain](https://www.langchain.com) · [OpenAI](https://platform.openai.com) · [ddgs](https://pypi.org/project/ddgs/) (DuckDuckGo search)
