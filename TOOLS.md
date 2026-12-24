# Tools, models and accounts

Checked: December 2026. Next check due: June 2027.

Every week uses the same small set of tools. This page lists them once, so the week files can stay short. You do not need to read it all today. Come back when a week sends you here.

**The short version:** you need a laptop, a free code editor, and free programs. You do not need a paid API, a graphics card or a bank card for the Core work.

On this page: [Set up](#set-up-your-computer) · [Models](#models) · [`llm.py`](#the-llmpy-helper) · [Accounts, age and money](#accounts-age-and-money) · [Ports](#ports-and-addresses) · [Hardware paths](#which-hardware-path-am-i-on) · [AI rules](#rules-for-using-ai-while-you-learn) · [When something breaks](#when-something-breaks)

---

## Set up your computer

Keep about 30 GB of disk space free. This is our estimate for the whole course, not a measured number. The largest part is Docker in Week 8, about 10 GB. Do the steps in this order.

### 1. VS Code, the editor

Download it from the [VS Code download page](https://code.visualstudio.com/download). Open it, go to Extensions, and install **Python** by Microsoft.

VS Code also has built-in AI helpers. Leave them off until Week 5. The reason is in the [AI rules](#rules-for-using-ai-while-you-learn).

### 2. uv, the project tool

**uv** installs Python, installs libraries and runs your code. A terminal is a window where you type commands. In VS Code, open one with **Terminal > New Terminal**.

Mac or Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Close VS Code, open it again, and check in a new terminal:

```bash
uv --version
```

You should see a version number. Other ways to install are on the [uv install page](https://docs.astral.sh/uv/getting-started/installation/).

### 3. Git, the history keeper

Get it from the [Git install page](https://git-scm.com/install/). Then tell Git who you are:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-noreply-address"
```

**Protect your email first.** Git writes this address into every commit, and `uv init` can copy it into your project file if you leave out `--no-package`. Both become public when you publish a project. GitHub gives every account a private "noreply" address for this, so make your GitHub account first. See [how to find your noreply address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address). A first name or nickname is fine too.

### 4. Ollama, the model runner

**Ollama** runs AI models on your own computer. After the first download it works without the internet. Get it from the [Ollama download page](https://ollama.com/download). Then:

```bash
ollama pull qwen3.5:2b
ollama run qwen3.5:2b "Say hello in five words."
```

The first command downloads about 2.7 GB. Use Wi-Fi if your phone data is limited. The model may print some hidden "thinking" before its answer. That is normal.

Ollama also offers "cloud" models. Those run on someone else's computer and need an account. This course uses **local** models only. A cloud model has `cloud` in its name.

### 5. Start a project

**Keep all projects side by side in one folder**, for example `ai-course`. Run `uv init` from that folder, never inside another project.

```text
ai-course/
  token-budget/
  mini-gpt/
```

Make the folder once with `mkdir ai-course`, and go into it with `cd ai-course`. Before each later project, go back up with `cd ..`. Check with `pwd`: the address must end in `ai-course`. Some weeks also read files from the project next door, so this order matters.

Then do this for every new project. Replace `my-project` with the project's name.

```bash
uv init --no-package --python 3.12 my-project
cd my-project
uv add openai
uv add --dev pytest
```

| Command | What it does |
|---|---|
| `uv init --no-package --python 3.12 <name>` | makes a simple project folder that uses Python 3.12 |
| `uv add <library>` | installs a library and writes it down in `pyproject.toml` |
| `uv run python app.py` | runs your file with the right Python and libraries |
| `uv run pytest` | runs your tests |

Put your own files next to `pyproject.toml`. uv also makes an example file, `main.py`. You may delete it. If you forget `--no-package`, new versions of uv make a folder called `src` too. We do not use it, but **do not delete it**, or `uv run` can fail with "Expected a Python module".

**Did uv say "Adding `my-project` as member of workspace"?** Then you ran `uv init` inside another project. The two now share one `uv.lock` file, so the new one can fail later on GitHub or in Docker. To undo it:

1. If you already wrote files in the new project, copy **your own files** to a safe place.
2. Delete the new project's folder.
3. Open `pyproject.toml` in the **old** project. Delete the line `[tool.uv.workspace]` and the `members` list under it.
4. Go up with `cd ..` until `pwd` ends in `ai-course`. Run `uv init` and `uv add` again, and put your files back.

Use Python 3.12 even if a newer one exists. Some AI libraries are slow to support the newest Python.

In a Colab notebook there is no uv step. Use `!pip install <library>` there.

### 6. Give Ollama more reading space

A model can read only so many tokens at once. (A token is a small piece of text.) On most laptops Ollama's [default is 4,096 tokens](https://docs.ollama.com/context-length). **With a longer prompt, the model may not see all of your text**, and its answer will not tell you. Raise it to 16,384 before Week 5.

- **Windows and Mac app:** open Ollama's settings and move the context length slider to 16k.
- **Linux:** run `sudo systemctl edit ollama.service`, add the two lines below, save, then run `sudo systemctl daemon-reload` and `sudo systemctl restart ollama`.

```ini
[Service]
Environment="OLLAMA_CONTEXT_LENGTH=16384"
```

- **If you start Ollama by hand** (Mac or Linux): `OLLAMA_CONTEXT_LENGTH=16384 ollama serve`

To check, talk to the model once, then run `ollama ps` and read the `CONTEXT` column. More context needs more memory. If your laptop becomes very slow, try 8,192.

We ran Ollama on Linux only. We have not tested these steps on Windows or Mac. If one fails, please [tell us](./CONTRIBUTING.md).

### The tools at a glance

| Job | Tool | First used |
|---|---|---|
| Write code | VS Code, uv, pytest, Git | Phase 0 |
| Run a model | [Ollama](https://docs.ollama.com/quickstart) | Phase 0 |
| Call a model from Python | the `openai` library through `llm.py` | Phase 0 |
| Check the shape of an answer | Pydantic | Week 4 |
| Turn text into embeddings | [sentence-transformers](https://www.sbert.net/) | Week 1 |
| Store and search embeddings | [Qdrant](https://qdrant.tech/documentation/), local mode, no Docker | Week 5 |
| Search by keyword | [bm25s](https://github.com/xhluca/bm25s) | Week 6 |
| Test an AI app | your own `evals/run.py` | Week 7 |
| Make a screen | [Gradio](https://gradio.app/) | Phase 0, Week 8 |
| Pack an app | Docker | Week 8 |
| Fine-tune | [TRL](https://huggingface.co/docs/trl/index) and [PEFT](https://huggingface.co/docs/peft/index) | Week 9 |
| Shrink and serve a model | [llama.cpp](https://github.com/ggml-org/llama.cpp) | Week 11 |
| Make a web API | [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps/) | Week 12 |
| Draw an agent as a graph | [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) | Week 14 |

Each week tells you what to install. Do not install everything now.

---

## Models

Models change every few months. The lessons do not depend on one model. When you meet a newer one, test it on your own questions before you switch.

### Local and free (used in the Core work)

| Job | Model | Why this one |
|---|---|---|
| Chat, JSON, tools, photos | `qwen3.5:2b` in Ollama, 2.7 GB | Default for Weeks 3-8 and 12-16. Open licence (Apache 2.0) |
| The same, on a weak laptop | `qwen3.5:0.8b`, 1.3 GB | Faster, but clearly less reliable |
| The same, on a stronger laptop | `qwen3.5:4b`, 3.3 GB or more | We have not tested it |
| Looking inside, fine-tuning, shrinking | [`Qwen/Qwen2.5-Coder-0.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct) on a laptop, [`Qwen/Qwen2.5-Coder-1.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct) on a free GPU | From 2024, but its design is plain, it has no hidden thinking, and the small one runs on a normal laptop |
| First embedding model | [`sentence-transformers/all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | Small and quick. Made for English. It reads only 256 tokens at a time |
| Reranker | [`cross-encoder/ms-marco-MiniLM-L6-v2`](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2) | Small and free |

**Go further (optional):** stronger embedding models for many languages are [`BAAI/bge-m3`](https://huggingface.co/BAAI/bge-m3), [`Qwen/Qwen3-Embedding-0.6B`](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) and [`google/embeddinggemma-2`](https://huggingface.co/google/embeddinggemma-2). A stronger reranker is [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3). A newer model to fine-tune is [`Qwen/Qwen3.5-2B`](https://huggingface.co/Qwen/Qwen3.5-2B); use plain LoRA with it, not 4-bit QLoRA.

### Hosted and paid (always optional)

A hosted model runs on a company's computers. You pay for each token. Prices are in US dollars for one million tokens, read on 24 December 2026.

| Company | Cheap model (in / out) | Stronger model (in / out) | Price page |
|---|---|---|---|
| OpenAI | `gpt-6-luna`: $0.10 / $0.50 | `gpt-6.1-terra`: $1 / $5 | [OpenAI prices](https://developers.openai.com/api/docs/pricing) |
| Anthropic | `claude-haiku-5-5`: from $0.10 / $0.50 | `claude-sonnet-5-6`: $2 / $10 | [Claude prices](https://platform.claude.com/docs/en/about-claude/pricing) |

"From" matters. The cheap Claude model costs $0.50 / $2.50 when a prompt is longer than 100,000 tokens. OpenAI's prices also rise for very long prompts.

**What does that mean in practice?** Say you send 1,000 questions. Each one uses 1,000 tokens in and 300 tokens out. On a model that costs $0.10 / $0.50, that is 1 million tokens in ($0.10) and 0.3 million out ($0.15), so $0.25 in total. Hidden thinking counts as output, so real bills can be higher.

Old tutorials often use `gpt-4o` or `gpt-4o-mini`. OpenAI shuts both down on [14 January 2027](https://developers.openai.com/api/docs/deprecations).

---

## The `llm.py` helper

Every project talks to a model through this one small file. Save it as `llm.py` in your project folder. It needs one library: `uv add openai`.

```python
"""llm.py: one small helper for every project. It uses a free local model by default."""
import os
from openai import OpenAI

MODEL = os.getenv("LLM_MODEL", "qwen3.5:2b")
EFFORT = os.getenv("LLM_EFFORT", "none")   # "none" = answer without a long hidden "thinking" step
client = OpenAI(
    base_url=os.getenv("LLM_BASE_URL", "http://localhost:11434/v1"),
    api_key=os.getenv("LLM_API_KEY", "ollama"),
    timeout=300,
)

def chat(messages, **options):
    """Send a list of messages. Get the full reply back, including token counts."""
    if EFFORT:
        options.setdefault("reasoning_effort", EFFORT)
    options.setdefault("max_completion_tokens", 800)
    return client.chat.completions.create(model=MODEL, messages=messages, **options)

def ask(prompt, **options):
    """Ask one question. Get plain text back."""
    reply = chat([{"role": "user", "content": prompt}], **options)
    return reply.choices[0].message.content

if __name__ == "__main__":
    print(ask("Say hello in five words."))
```

Test it with Ollama running:

```bash
uv run python llm.py
```

You should see a short greeting. The library is called `openai`, but nothing goes to OpenAI here. Ollama copies the same way of asking, so the same library works with both.

**What the parts mean.** `os.getenv("LLM_MODEL", "qwen3.5:2b")` says "use the setting `LLM_MODEL` if it exists, otherwise use `qwen3.5:2b`". `**options` collects any extra settings and passes them on. Week 3 goes through the file line by line.

### Use another model without changing code

You change settings, not the file. Settings kept outside your code are called environment variables. They last until you close the terminal.

Mac or Linux:

```bash
export LLM_MODEL="qwen3.5:0.8b"
uv run python llm.py
```

Windows (PowerShell):

```powershell
$env:LLM_MODEL = "qwen3.5:0.8b"
uv run python llm.py
```

| Setting | Meaning | Local default | OpenAI example | Claude example |
|---|---|---|---|---|
| `LLM_BASE_URL` | the address of the model server | `http://localhost:11434/v1` | `https://api.openai.com/v1` | `https://api.anthropic.com/v1/` |
| `LLM_API_KEY` | your password for that server | `ollama` (any text works) | your key | your key |
| `LLM_MODEL` | which model | `qwen3.5:2b` | `gpt-6-luna` | `claude-haiku-5-5` |
| `LLM_EFFORT` | how much hidden thinking | `none` | `none` | has no effect |

Some servers reject the effort setting. For those, make it empty. On Mac or Linux: `export LLM_EFFORT=""`. On Windows, PowerShell may delete an empty setting instead of keeping it, so open `llm.py` and change `"none"` to `""` in the `EFFORT` line.

**Claude needs two more changes.** We read these rules on [Anthropic's page](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk). We have not run them.

- **Temperature.** Many projects send `temperature=0`. Claude 4.7 and newer models, which include both Claude models in our price table, answer any temperature below 1 with a 400 error. In `llm.py`, add this line inside `chat`, just above `if EFFORT:`

  ```python
      options.pop("temperature", None)    # Claude: do not send a temperature
  ```

  The Week 7 judge does not use `chat`. There, delete `temperature=0,` in `evals/judge.py`. Undo both changes when you go back to the local model, or its answers will vary more.
- **Token limit.** Claude 5 and newer models may think before they answer, and `LLM_EFFORT` does not turn that off. If an answer is empty or cut short, raise `max_completion_tokens`.

Anthropic describes its [OpenAI-style address](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk) as a way to test and compare, not as its main API.

We have not run the two paid examples. They come from each company's documentation.

**Never write a real key in your code.** Week 4 shows the safe way with a `.env` file.

---

## Accounts, age and money

You need **two free accounts**. Make both in [Phase 0, step 6](./PHASE-0.md).

1. **GitHub**, to keep and show your projects.
2. **Hugging Face**, to publish a model and an app. **Make it now and confirm your email.** A free account must be [more than 30 days old](https://huggingface.co/docs/hub/spaces-zerogpu) before it can host an app in Week 8. If you do not want this account, every week that uses it has another way.

All other accounts are optional. Age rules, read on 24 December 2026:

| Service | Age rule | Used for |
|---|---|---|
| [GitHub](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) | 13 or older | Core |
| [Hugging Face](https://huggingface.co/terms-of-service) | 13 or older | Core, with another way given |
| Ollama with local models | no account needed | Core |
| [Google Colab](https://research.google.com/colaboratory/faq.html) | AI features need 18. We found no other age rule on its FAQ page | Path B, optional |
| [OpenAI](https://openai.com/policies/row-terms-of-use/) | 13 or older. Under 18 needs a parent's or guardian's permission | Optional |
| [Claude app](https://www.anthropic.com/legal/consumer-terms) | 18 or older | Optional |
| [Claude API](https://www.anthropic.com/legal/commercial-terms) | We found no age line in the API terms. Ask a parent and check | Optional |
| [Gemini API](https://aistudio.google.com/docs/terms) | 18 or older. Also not for apps aimed at under-18s | Not used here |
| [OpenRouter](https://openrouter.ai/terms) | 18 or older | Not used here |
| [Groq](https://console.groq.com/docs/legal/services-agreement) | 18 or older | Not used here |
| [Langfuse Cloud](https://langfuse.com/pricing) | We did not find an age rule. Read the terms first | Optional, Week 15 |

Rules change. Read the page before you sign up. If a service says 18 and you are 17, do not enter a false age. You can finish the whole Core course without it.

**If you do pay for something**

- Ask the person whose card it is.
- Put in a small prepaid amount, such as $5, and turn automatic top-up **off**.
- Set a monthly limit on the provider's website before your first call.
- Test with 3 calls, look at the cost, then multiply.
- If a key ever reaches GitHub, delete that key on the provider's website at once. Removing it from the file is not enough, because Git keeps old versions.

**Keep private things private.** Do not type names, phone numbers, school records or medical details into a hosted model. Some free services use what you send to improve their products.

---

## Ports and addresses

A **port** is like a flat number in a building. The address `localhost` means "this computer", and the number says which program answers.

| Program | Address | First used |
|---|---|---|
| Ollama | `http://localhost:11434/v1` | Phase 0 |
| Gradio (your app's screen) | `http://localhost:7860` | Phase 0 |
| llama.cpp server | `http://localhost:8080/v1` | Week 11 |
| vLLM (optional) | `http://localhost:8000/v1` | Week 11 |
| Your `ai-gateway` | `http://localhost:9000/v1` | Week 12 |

"Address already in use" means another program has that port. Often it is an old copy of your own app. Go to its terminal and press `Ctrl+C`.

Keep these programs on `localhost`. Do not open their ports to the internet. They have no password.

---

## Which hardware path am I on

| Path | What you need | What it is for |
|---|---|---|
| **Path A: laptop only** | Any fairly recent laptop. We think 8 GB of memory is the minimum, but we have not tested that. With 8 GB, the Docker days in Weeks 8 and 13 may be very slow or may not work. Both weeks say what to do then | **All Core work.** Start here |
| **Path B: free Colab GPU** | A Google account and a browser | Faster training in Weeks 9 and 10 |
| **Path C: rented GPU** | A bank card and care | Optional extras in Weeks 9 to 11 |

A **GPU** is a chip that does many small sums at the same time. That makes models faster.

**Path A.** Our tests ran on one Linux laptop with 12 processor threads and no GPU in use. Yours may be faster or slower. If `qwen3.5:2b` is too slow, close your browser first, then try `qwen3.5:0.8b`.

**Path B.** Open [Colab](https://colab.research.google.com/), then choose **Runtime > Change runtime type > T4 GPU**.
- Google says free GPUs are "[heavily restricted](https://research.google.com/colaboratory/faq.html)" and not guaranteed. If you get none, use Path A that day.
- Files on the machine are deleted when it stops. Download your results before you close the tab.
- The T4 is an older chip. In training settings use `fp16=True`, never `bf16=True`. It also cannot run FP8 models.

**Path C.** You pay for each hour or second, so a machine you forget keeps costing money. Compare the prices of [Runpod](https://www.runpod.io/pricing) and [Vast.ai](https://vast.ai/pricing) on the day. Set an alarm, and **delete** the machine and its disk when you finish. No Core task needs this path.

---

## Rules for using AI while you learn

1. In Phase 0 and Weeks 1 to 4, AI may explain, quiz you and give hints. It may not write your project code.
2. Try for 20 minutes before you ask.
3. If you cannot explain a line, delete it and write it again.
4. From Week 5, AI may write code if you read every line, run the tests, and can explain the change.

**From Week 5: how to ask for code**

1. **Commit first.** Then you can always go back to code that worked.
2. **Ask for one small change**, not a whole project.
3. **Say which files it may touch.** Say that all other files must stay the same.
4. **Ask for the plan first.** Read it. Change it if you disagree. Only then ask for the code.
5. **Read the change** with `git diff`. A line with `-` goes away, and a line with `+` is new. Press `q` to leave the list. Files that are new appear only in `git status`, so open those yourself.
6. **Run the tests.** Then commit, or throw the change away with `git restore <file>`.
7. **Never paste keys or private data** into the chat.

Example: "Add a `--top` option to `ask.py`. Change only `ask.py`. First tell me your plan in three lines. Do not write code yet."

In [Week 14](./weeks/WEEK-14.md) you write an `AGENTS.md` file, which gives rules like these to an AI helper once, so you do not have to repeat them.

**Why so strict at the start?** In a [2026 study](https://www.anthropic.com/research/AI-assistance-coding-skills) by Anthropic, 52 mostly junior software engineers learned a new library. The group with an AI helper scored 50% on a quiz afterwards. The group without it scored 67%. The biggest gap was in finding bugs. It is one small study of people who could already code, but it is a good reason to do the early work by hand.

**Good questions to ask an AI in the first weeks**
- "Explain this error message in simple words. Do not give me the fixed code."
- "Ask me five questions about loops, one at a time."
- "Here is my code. Which line should I look at again? Give a hint only."

You may copy code that is printed in this course. Type it by hand the first time. You will remember more of it.

---

## When something breaks

First read the **last line** of the error. It usually says what went wrong. Then look here.

| What you see | What it means | What to do |
|---|---|---|
| `Connection error` or `Connection refused` | Ollama is not running, or the address is wrong | Open the Ollama app, or run `ollama serve`. Open `http://localhost:11434` in a browser; it should say Ollama is running |
| `model '...' not found` | The model is not downloaded, or its name has a typing mistake | Run `ollama list`. Then run `ollama pull qwen3.5:2b` |
| The answer is empty | The model used all its tokens on hidden thinking | Set `LLM_EFFORT` to `none`, or raise `max_completion_tokens`. On Claude, only the second one works |
| Error 400 that mentions `temperature` | The hosted model does not let you set it. Newer Claude models do this | [Stop sending it](#use-another-model-without-changing-code) |
| The answer stops in the middle | It reached the token limit | Raise `max_completion_tokens` |
| The model ignores the start of a long text | The prompt is longer than the context window | [Raise the context length](#6-give-ollama-more-reading-space) |
| Answers are very slow | The model does not fit well in memory | Close other apps. Try `qwen3.5:0.8b`. Send shorter text |
| `out of memory`, or the program is "Killed" | The model or batch is too big | Use a smaller model, a smaller batch size or a shorter context. Restart the program |
| `ModuleNotFoundError` | The library is not in this project | Run `uv add <library>` in the project folder, and start code with `uv run` |
| `uv` or `git` is "not recognized" or "command not found" | The terminal opened before you installed it | Close VS Code and open it again |
| `Adding ... as member of workspace` | You ran `uv init` inside another project | [Undo it](#5-start-a-project), then run `uv init` from your `ai-course` folder |
| No `uv.lock` in your project, or `Unable to find lockfile` | uv makes this file at your first `uv add` or `uv run`. If it is still missing after that, the project sits inside another project | Look for `[tool.uv.workspace]` in the `pyproject.toml` one folder up. If it is there, [undo it](#5-start-a-project). If not, run `uv lock` and commit the file |
| `Expected a Python module at: src/...` | The `src` folder that uv made is gone | Bring back `src/<project name>/__init__.py`. The file can be empty |
| Colab: "Runtime disconnected" | Colab stopped your free machine | Connect again and run all cells from the top. Save files as you go |
| `Address already in use` | An old copy of the program is still running | Press `Ctrl+C` in its terminal |
| It worked yesterday | A library changed | Run `uv sync`. Commit `uv.lock` to Git so your versions stay the same |

**Still stuck after 20 minutes?** Make the smallest program that shows the problem. Search the exact error text in quotes. Then ask someone, and give three things: your system, the command, and the full error. If a step in this course is wrong, please [report it](./CONTRIBUTING.md).

← [All weeks](./README.md) · [Phase 0](./PHASE-0.md) · [Glossary](./GLOSSARY.md)
