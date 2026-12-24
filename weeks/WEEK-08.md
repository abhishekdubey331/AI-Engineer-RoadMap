# Week 8: Ship It

> Month 2: Build and Ship an App · about 12 hours · Build: `docs-rag` v1.0

## In plain words

A dish that only the cook has tasted is not yet a restaurant. To open the door you need a table, a menu, a bill, and a plan for the day when forty people come at once. This week you do that for your app. You give it a screen, a record of what happens, and limits. You pack it so that it runs on another computer. Then you publish it, and watch three real people use it.

## What you will learn

- Build a chat page that shows its sources.
- Record every call in a small database, and ask that database questions in SQL.
- Set limits, and answer politely when something goes wrong.
- Pack your app with Docker and run it from the package.
- Publish a page that anyone can open, for free.
- Let GitHub run your tests on each push.

## Why it matters

A project that lives only on your laptop helps nobody else. When other people use it, they do things you never tried, and you learn more in one hour than in a week alone. Limits, logs and automatic tests are not decoration. They are how you find out that something is broken before your users tell you.

## Before you start

- **What you need to know:** your `docs-rag` v0.3 with tests from [Week 7](./WEEK-07.md).
- **What to install:** `uv add gradio`, and Docker on Day 4. Docker Desktop for Windows asks for at least [8 GB of memory](https://docs.docker.com/desktop/setup/install/windows-install/). Keep about 10 GB of disk space free (our guess).
- **Accounts:** GitHub. A Hugging Face account that is more than 30 days old is useful on Day 5, but there is another way without it.
- **Cost:** 0.
- **Hardware:** Path A, laptop only. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| Deploy | Put your app where other people can use it. |
| Log | A record of what happened. |
| SQL | A language for asking questions of a database. |
| Rate limit | A cap on how often someone can use your app. |
| Docker | A tool that packs an app with everything it needs. |
| Container | A running copy of a packed app, kept apart from your computer. |
| CI (continuous integration) | Tests that run by themselves on each push. |
| Secret | A value such as an API key that must never be in your repo. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: A page with sources (1 h 45 min)

**Goal:** Ask your app a question in the browser, and see which files the answer came from.

**Must do:** [Creating a Chatbot Fast](https://gradio.app/guides/creating-a-chatbot-fast), Gradio guide, 10 min. Read from "Defining a chat function" to the end of the first streaming example. You may remember it from Phase 0.

**Do this:**

1. In your `docs-rag` folder, run `uv add gradio`. Then make this file.

   **`app.py`**

   ```python
   """app.py: the web page of docs-rag."""
   import gradio as gr
   import store
   if not store.db.collection_exists("docs"):      # first start: build the index
       store.build()
   from rag import answer, cited                    # after the index exists, because search reads it

   def show(result):
       """Turn a result into text for the page: the answer, then the sources it used."""
       if "NOT_IN_DOCS" in result["text"]:
           return "I could not find this in the documents. Try other words, or ask a person."
       page = result["text"] + "\n\n**Sources**\n"
       used = cited(result["text"], result["hits"]) or range(1, len(result["hits"]) + 1)
       for number in used:
           hit = result["hits"][number - 1]
           start = " ".join(hit["text"].split())[:150]
           page += f"\n- [{number}] `{hit['file']}`: {start}..."
       return page

   def reply(message, history):
       """Gradio calls this for each question."""
       return show(answer(message))

   page = gr.ChatInterface(
       reply, title="Ask the roadmap",
       examples=["What is a token?", "Which week covers Docker?"], cache_examples=False)

   if __name__ == "__main__":
       page.launch()
   ```

2. Run `uv run python app.py` and open `http://localhost:7860`.
3. Ask three questions: one the documents answer, one they do not, and one follow-up such as "And how long does it take?".
4. The follow-up fails, because `reply` ignores `history`. Do not repair it now. Write it in the README under "What it gets wrong", and put a line on the page: "Ask full questions. I do not remember the last one." The usual repair is one extra model call before the search. It uses the earlier messages to turn "And how long does it take?" into a full question. It is the item "Remember the conversation" in this week's Stretch version.

**Check it worked:** You see an answer, and below it at least one file name with the start of the passage.

**Check yourself:** When the model gives no source number, the page shows all five passages. Why is that better than showing none?

<details><summary>Answer</summary>

The reader can still check the answer. If you hide the sources, a wrong answer and a right one look the same.

</details>

**If you are stuck:** `already accessed by another instance` means another program still uses the database. Stop it with `Ctrl+C`. If the page opens but every answer is an error, read the terminal. Usually Ollama is not running.

---

## Day 2: Write down what happens (1 h 45 min)

**Goal:** Save one row for each question, and answer five questions about your app with SQL.

**Must do:** [SQLBolt](https://sqlbolt.com/), lessons 1 to 4 and lesson 10, about 40 min. You practise in the browser. You did lessons 1 and 2 in Phase 0, so repeat them quickly. Lesson 10 teaches counting and averages, which you need today.

**The idea.** A shop writes each sale in a book. In the evening the owner can see how many sales there were and which hour was busiest. Your book is one table in a **SQLite** database. SQLite is a full database in one file, and Python can already use it.

**Do this:**

1. Make this file.

   **`calls.py`**

   ```python
   """calls.py: write one row for every model call into a small database file."""
   import os
   import sqlite3
   import time

   PATH = os.getenv("CALLS_DB", "calls.db")

   TABLE = """CREATE TABLE IF NOT EXISTS calls (
       id INTEGER PRIMARY KEY, time TEXT, app TEXT, model TEXT,
       tokens_in INTEGER, tokens_out INTEGER, seconds REAL,
       cost_usd REAL, cache_hit INTEGER, error TEXT)"""

   VOTES = """CREATE TABLE IF NOT EXISTS votes (
       id INTEGER PRIMARY KEY, time TEXT, app TEXT, useful INTEGER)"""

   def run_sql(command, values=()):
       """Open the file, run one SQL command, save, close. Returns the rows it found."""
       db = sqlite3.connect(PATH)
       try:
           db.execute(TABLE)
           db.execute(VOTES)
           rows = db.execute(command, values).fetchall()
           db.commit()
           return rows
       finally:                                     # do this even if something went wrong
           db.close()

   def log_call(app, model, seconds, tokens_in=0, tokens_out=0, cost_usd=0.0, cache_hit=0, error=None):
       """Add one row. sqlite3 puts the values safely in place of the ? marks."""
       run_sql("INSERT INTO calls (time, app, model, tokens_in, tokens_out, seconds,"
               " cost_usd, cache_hit, error) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)",
               (time.strftime("%Y-%m-%d %H:%M:%S"), app, model, tokens_in, tokens_out,
                round(seconds, 2), cost_usd, cache_hit, error))

   def log_vote(app, useful):
       """Save one vote from a visitor: 1 = useful, 0 = not useful."""
       run_sql("INSERT INTO votes (time, app, useful) VALUES (?, ?, ?)",
               (time.strftime("%Y-%m-%d %H:%M:%S"), app, int(useful)))

   if __name__ == "__main__":
       questions = {
           "How many calls?": "SELECT COUNT(*) FROM calls",
           "Average seconds?": "SELECT ROUND(AVG(seconds), 1) FROM calls WHERE error IS NULL",
           # TODO: add the three questions from step 5
       }
       for text, sql in questions.items():
           print(text, run_sql(sql))
   ```

   The columns `cost_usd` and `cache_hit` stay at 0 for now. You will use them in Week 12. The small table `votes` stays empty today. You fill it tomorrow.

2. In `app.py`, add `import time` at the top, and these two lines below the other imports:

   ```python
   from calls import log_call
   from llm import MODEL
   ```

3. Replace `reply` with this. An error is written down too. Those are the rows you most want to see.

   ```python
   def reply(message, history):
       """Gradio calls this for each question."""
       start = time.time()
       try:
           result = answer(message)
           log_call("docs-rag", MODEL, time.time() - start, result["tokens_in"], result["tokens_out"])
           return show(result)
       except Exception as error:
           log_call("docs-rag", MODEL, time.time() - start, error=type(error).__name__)
           print("ERROR:", error)                  # the details are for you, not for the visitor
           return "Sorry, something went wrong on our side. Please try again in a minute."
   ```

4. Start the app and ask five questions. Then stop Ollama, ask one more, and start Ollama again. Now you also have an error row. Closing the Ollama window is not enough. Do this:
   - **Windows:** click the Ollama icon near the clock (it may be behind the small arrow) and choose **Quit Ollama**. To start it again, open Ollama from the Start menu.
   - **Mac:** click the Ollama icon in the menu bar at the top and choose **Quit Ollama**. To start it again, open the Ollama app.
   - **Linux:** run `sudo systemctl stop ollama`, and later `sudo systemctl start ollama`.
   - **If you started it by hand** with `ollama serve`: press `Ctrl+C` in that terminal. Later, run the same full command again.
5. Write the SQL for three more questions, and add them to `calls.py`:
   - What are the three slowest calls?
   - How many calls were there on each day? `substr(time, 1, 10)` gives the date part.
   - Which errors happened, and how often?
6. Add `calls.db` to `.gitignore`.

**Check it worked:** `uv run python calls.py` prints five answers, and one of them shows your error, for example `[('APIConnectionError', 1)]`.

<details><summary>Answer to the three questions</summary>

```python
"Slowest three?": "SELECT time, seconds, tokens_in FROM calls ORDER BY seconds DESC LIMIT 3",
"Calls each day?": "SELECT substr(time, 1, 10) AS day, COUNT(*) FROM calls GROUP BY day",
"Errors?": "SELECT error, COUNT(*) FROM calls WHERE error IS NOT NULL GROUP BY error",
```

</details>

**Check yourself:** We do not save the text of the question. What do we lose, and why do it anyway?

<details><summary>Answer</summary>

We cannot read the questions that failed, which makes repairs harder. But people type private things into chat boxes, even when you ask them not to. Text that you never saved cannot leak. If you need the text one day, ask for permission on the page first.

</details>

**If you are stuck:** `no such column` means a typing mistake in a column name. If the table is empty, check that you restarted the app after changing it.

---

## Day 3: Limits and polite errors (1 h 45 min)

**Goal:** Nobody can overload your app by accident, and every problem gets a friendly sentence.

**Must do:** The build below.

**The idea.** A swimming pool has a limit on how many people may enter. The limit is not there because the visitors are bad. One pool can hold only so many. Your model answers one question at a time, so one person who sends 200 questions stops everybody else. Later, with a paid model, every question also costs money.

**Do this:**

1. Make this file.

   **`limits.py`**

   ```python
   """limits.py: small rules that protect your app and your computer."""
   import time

   MAX_LETTERS = 500          # longest question we accept
   MAX_PER_USER = 10          # questions from one browser tab in ten minutes
   MAX_PER_DAY = 200          # questions from everybody together in one day
   TEN_MINUTES, ONE_DAY = 600, 86_400

   seen = []                  # a list of (time, user) pairs

   def check_question(question, user, now=None):
       """Return a friendly message if the question is not allowed, or None if it is fine."""
       now = now or time.time()
       seen[:] = [(t, u) for t, u in seen if now - t < ONE_DAY]         # forget old ones
       mine = [t for t, u in seen if u == user and now - t < TEN_MINUTES]
       if not question.strip():
           return "Please type a question."
       if len(question) > MAX_LETTERS:
           return f"That is too long. Please use at most {MAX_LETTERS} letters."
       if len(mine) >= MAX_PER_USER:
           return "You have asked a lot of questions. Please wait a few minutes."
       if len(seen) >= MAX_PER_DAY:
           return "This app has reached its limit for today. Please come back tomorrow."
       seen.append((now, user))
       return None
   ```

2. Now the final `app.py`. Compare it with yours. New are the note, the limits, `request` and the votes. Your log can already show that the app is slow or broken. It cannot show that an answer was **wrong**. Only a person can tell you that, so each answer gets a thumb up and a thumb down.

   **`app.py`**

   ```python
   """app.py: the web page of docs-rag."""
   import time
   import gradio as gr
   from llm import MODEL
   import store
   if not store.db.collection_exists("docs"):      # first start: build the index
       store.build()
   from calls import log_call, log_vote
   from limits import check_question
   from rag import answer, cited                    # after the index exists, because search reads it

   NOTE = ("You are talking to an AI. It can be wrong, so check the sources. "
           "Do not type private details. Questions and votes are counted, but no text is saved. "
           "Ask full questions: I do not remember the last one.")

   def show(result):
       """Turn a result into text for the page: the answer, then the sources it used."""
       if "NOT_IN_DOCS" in result["text"]:
           return "I could not find this in the documents. Try other words, or ask a person."
       page = result["text"] + "\n\n**Sources**\n"
       used = cited(result["text"], result["hits"]) or range(1, len(result["hits"]) + 1)
       for number in used:
           hit = result["hits"][number - 1]
           start = " ".join(hit["text"].split())[:150]
           page += f"\n- [{number}] `{hit['file']}`: {start}..."
       return page

   def reply(message, history, request: gr.Request):
       """Gradio calls this for each question. `request` tells us which browser tab is asking."""
       problem = check_question(message, request.session_hash)
       if problem:
           return problem
       start = time.time()
       try:
           result = answer(message)
           log_call("docs-rag", MODEL, time.time() - start, result["tokens_in"], result["tokens_out"])
           return show(result)
       except Exception as error:
           log_call("docs-rag", MODEL, time.time() - start, error=type(error).__name__)
           print("ERROR:", error)                  # the details are for you, not for the visitor
           return "Sorry, something went wrong on our side. Please try again in a minute."

   def vote(data: gr.LikeData):
       """Gradio calls this when a visitor presses a thumb. We save the vote, not the text."""
       if data.liked != "":                         # empty means that the visitor took the vote back
           log_vote("docs-rag", data.liked)         # True = thumb up, False = thumb down

   page = gr.ChatInterface(
       reply, title="Ask the roadmap", description=NOTE,
       examples=["What is a token?", "Which week covers Docker?"], cache_examples=False)
   with page:
       page.chatbot.like(vote)                      # this line makes the thumbs appear

   if __name__ == "__main__":
       page.launch()
   ```

   `request: gr.Request` is a **type hint**. It tells Gradio which kind of value we want, and Gradio fills it in.

3. Add this question to the list in `calls.py`. Then start the app, give one thumb up and one thumb down, and run `uv run python calls.py`.

   ```python
   "Useful? (0 = no, 1 = yes)": "SELECT useful, COUNT(*) FROM votes GROUP BY useful",
   ```

4. Limit the length of an answer too. In `rag.py`, add `max_completion_tokens=300` to the `chat(...)` call.
5. Test each limit by hand. Set `MAX_PER_USER = 2` for a moment and ask three questions. Paste a very long text. Send only spaces. Then set the number back.
6. Write down in the README what your limits are.

**Check it worked:** You saw at least three different friendly messages, and none of them shows a Python error to the visitor. `calls.py` prints `[(0, 1), (1, 1)]` for your two votes.

**Check yourself:** The limit counts browser tabs. How can a person get around it, and what still protects you?

<details><summary>Answer</summary>

They open a new tab or reload the page, and are counted as a new user. The limit for the whole day still holds, because it counts everybody together. For a paid model you would also set a spending limit on the provider's website. That one works even when your own code has a mistake.

</details>

**If you are stuck:** If the count starts again at zero, you restarted the app. The list lives only in memory. That is good enough here.

---

## Day 4: Pack it with Docker (1 h 45 min)

**Goal:** Run your app from a package that holds Python, the libraries and your code.

**Must do:** [What is a container?](https://docs.docker.com/learn/content/what-is-a-container/), Docker Learn, 12 min. It explains the two words you need, *image* and *container*, and you do not run anything yet. Start the installation first and read while it runs: [Get Docker](https://docs.docker.com/get-docker/). On Windows and Mac, choose Docker Desktop. On Linux, choose Docker Engine, because the Linux command below is written for it.

**The idea.** "It works on my computer" is a famous excuse. Docker packs the computer around the program. Four words:

| Word | In a kitchen |
|---|---|
| `Dockerfile` | The recipe |
| Image | A frozen ready meal, made from the recipe |
| Container | One meal on the table, warm and in use |
| Volume | A shelf outside, which stays when the plate is thrown away |

**Do this:**

1. Make a file called `Dockerfile`, without an ending.

   ```dockerfile
   # Start from a small Linux with Python, and add uv
   FROM python:3.12-slim
   COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/
   WORKDIR /app

   # The libraries first. This slow step is repeated only when these two files change
   COPY pyproject.toml uv.lock ./
   RUN uv sync --locked --no-dev

   # Then our own code
   COPY . .

   # Keep the downloaded models and the call log on the volume
   ENV HF_HOME=/data/hf CALLS_DB=/data/calls.db GRADIO_SERVER_NAME=0.0.0.0
   CMD ["uv", "run", "--no-dev", "python", "app.py"]
   ```

2. Make a file called `.dockerignore`. These things must not go into the image.

   ```text
   .venv
   .git
   .env
   qdrant_data
   calls.db
   __pycache__
   data/extra
   *.jpg
   *.pdf
   ```

3. Build the image. The first time takes a while.

   ```bash
   docker build -t docs-rag .
   ```

4. Run it. Ollama stays outside the container, on your own computer, so the container must be told where to find it.

   Windows and Mac (Docker Desktop), on one line:

   ```bash
   docker run --rm -p 127.0.0.1:7860:7860 -v docs-rag-data:/data -e LLM_BASE_URL=http://host.docker.internal:11434/v1 docs-rag
   ```

   Linux, on one line:

   ```bash
   docker run --rm --network host -v docs-rag-data:/data -e GRADIO_SERVER_NAME=127.0.0.1 docs-rag
   ```

   | Part | Meaning |
   |---|---|
   | `--rm` | Throw the container away when it stops |
   | `-p 127.0.0.1:7860:7860` | Connect port 7860 of your computer to port 7860 of the container, only for you |
   | `-v docs-rag-data:/data` | Put a volume at `/data`, so its files stay |
   | `-e NAME=value` | Set an environment variable |
   | `host.docker.internal` | The name of your own computer, seen from inside the container |
   | `--network host` | Linux only here: the container uses your computer's network directly |

5. Wait until the index is built, then open `http://localhost:7860` and ask a question.
6. Stop it with `Ctrl+C`, and start it again. Which parts are faster now, and why?

**We have not run this Dockerfile.** Our test machine did not allow Docker. The parts follow the official guides from Docker and uv. If a step fails, please [tell us](../CONTRIBUTING.md).

**Check it worked:** The page answers, and `docker ps` in a second terminal shows one running container.

**Check yourself:** Why does the Dockerfile copy `pyproject.toml` first and the rest later?

<details><summary>Answer</summary>

Docker remembers each finished step and repeats only what changed. You change your code often and your libraries rarely. In this order, a small change in the code does not install all libraries again.

</details>

**If you are stuck:**

- **"Cannot connect to the Docker daemon"** means Docker is not running. On Windows and Mac, open Docker Desktop. On Linux, run `sudo systemctl start docker`.
- **Linux, "permission denied" on `docker.sock`:** your user may not use Docker yet. Follow the first part of Docker's [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/), then log out and in again. This gives your user the same power over the computer as an administrator, so do it only on your own laptop.
- **The build cannot find `uv.lock`:** look in your `docs-rag` folder. If the file is not there, `docs-rag` was probably made inside another project. See the `uv.lock` line in [When something breaks](../TOOLS.md#when-something-breaks).
- **The page opens, but the answer is an error:** the container cannot reach Ollama. Check the command for your system.
- **Docker does not run on your laptop at all:** read this day and continue with Day 5. The stretch version has a Docker step that builds the image on GitHub.

**Go further (optional):** [Docker in 100 Seconds](https://www.youtube.com/watch?v=Gjnup-PuquQ), video by Fireship. Very fast. It is a good repeat after you have done the steps yourself.

---

## Day 5: Put it in public (1 h 45 min)

**Goal:** A link that works on someone else's phone.

**Must do:** Choose one route. **Both count as finished.** Route 2 always works. Route 1 gives visitors the live app, but it needs an older Hugging Face account and more patience.

### Before either route: look for secrets

Run `git ls-files` and read the list. There must be no `.env`, no `calls.db`, and no private photo or document. A key that was once pushed must be deleted on the provider's website, because Git keeps old versions.

### Route 1: a live app on Hugging Face

Hugging Face can host an app in a **Space**. Most Gradio Spaces now need a paid plan. Free accounts that are [older than 30 days, with a confirmed email](https://huggingface.co/docs/hub/spaces-zerogpu), may host up to two on **ZeroGPU**. There, your app borrows a GPU for some seconds and gives it back. Ollama does not run there, so the Space needs its own `llm.py`.

1. Make a folder called `space` with three files. This `llm.py` has the same `chat` function as yours, so `rag.py` does not notice the difference.

   **`space/llm.py`**

   ```python
   """llm.py for a Hugging Face Space: the same chat() function, on a borrowed GPU."""
   import spaces                                   # keep this first
   from types import SimpleNamespace
   import torch
   from transformers import AutoModelForCausalLM, AutoTokenizer

   MODEL = "Qwen/Qwen3.5-2B"
   tokenizer = AutoTokenizer.from_pretrained(MODEL)
   model = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.bfloat16).to("cuda")

   @spaces.GPU(duration=30)                        # borrow a GPU for at most 30 seconds
   def generate(messages, max_new_tokens):
       inputs = tokenizer.apply_chat_template(
           messages, add_generation_prompt=True, enable_thinking=False,
           return_tensors="pt", return_dict=True).to("cuda")
       output = model.generate(**inputs, max_new_tokens=max_new_tokens, do_sample=False,
                               eos_token_id=tokenizer.eos_token_id)   # stop at the end mark
       start = inputs["input_ids"].shape[1]        # the prompt ends here, the answer begins
       text = tokenizer.decode(output[0][start:], skip_special_tokens=True)
       return text, start, len(output[0]) - start

   def chat(messages, max_completion_tokens=300, **options):
       """Give back an answer in the same shape as the one from Ollama."""
       text, tokens_in, tokens_out = generate(messages, max_completion_tokens)
       message = SimpleNamespace(content=text)     # a small object with one named value
       usage = SimpleNamespace(prompt_tokens=tokens_in, completion_tokens=tokens_out)
       return SimpleNamespace(choices=[SimpleNamespace(message=message)], usage=usage)
   ```

   **`space/requirements.txt`**

   ```text
   torch==2.13.0
   transformers
   sentence-transformers
   qdrant-client
   bm25s
   ```

   ZeroGPU supports only certain PyTorch versions. 2.13.0 was the newest one in its list on 24 December 2026.

   **`space/README.md`**

   ```text
   ---
   title: Ask the Roadmap
   sdk: gradio
   sdk_version: 6.34.0
   python_version: 3.12.12
   app_file: app.py
   ---
   A small AI app that answers questions about the AI Engineer Roadmap. It can be wrong.
   ```

2. On Hugging Face, choose **New Space**. Name it `docs-rag`, choose **Gradio**, choose the hardware **ZeroGPU**, and make it public.
3. In your account settings, make an access token that may **write**. It is a secret. Log in with it, then upload. Put your own user name in place of `YOUR-NAME`.

   ```bash
   uv run hf auth login
   uv run hf upload YOUR-NAME/docs-rag . . --repo-type space --include "app.py" --include "rag.py" --include "store.py" --include "chunks.py" --include "better_search.py" --include "calls.py" --include "limits.py" --include "data/docs/*"
   uv run hf upload YOUR-NAME/docs-rag space . --repo-type space
   ```

4. Open the Space and watch its log until it says "Running". Then test it from a phone, logged out.

**We have not tested Route 1 on Hugging Face.** We checked the code against the documentation and ran it with a stand-in for the model. Visitors get little time: on the day we looked, 2 minutes of GPU time a day without an account, and 5 minutes with a free one. If you are stuck for more than an hour, take Route 2 today.

### Route 2: a page with saved answers

GitHub Pages hosts simple pages for free. It cannot run a model, so you show ten **saved** answers and a short film of the live app.

1. Make this file. In `PICK`, choose ten of your questions and write your own verdict. Include at least two failures.

   **`make_page.py`**

   ```python
   """make_page.py: write a web page with saved questions, answers and sources."""
   import html
   import time
   from pathlib import Path
   from evals.search_eval import load
   from rag import answer, cited

   PICK = {                                        # question id: your own verdict
       "q01": "Right.",
       "q04": "Right. It said that the documents do not have this.",
       # TODO: eight more, with at least two that went wrong
   }

   TOP = """<!DOCTYPE html>
   <html lang="en"><head><meta charset="utf-8"><title>Ask the roadmap</title>
   <meta name="viewport" content="width=device-width, initial-scale=1">
   <style>body{font-family:sans-serif;max-width:42rem;margin:2rem auto;padding:0 1rem;line-height:1.5}
   article{border-top:1px solid #999;padding:1rem 0}</style></head><body>
   <h1>Ask the roadmap</h1>
   <p>A small AI app that answers questions from documents and shows where the answer came from.
   These are saved answers from DATE. The AI wrote them, and some are wrong.</p>"""

   cases = {c["id"]: c for c in load("evals/cases.jsonl")}
   page = TOP.replace("DATE", time.strftime("%d %B %Y"))
   for case_id, verdict in PICK.items():
       result = answer(cases[case_id]["input"])
       files = [result["hits"][n - 1]["file"] for n in cited(result["text"], result["hits"])]
       page += f"""
   <article><h2>{html.escape(cases[case_id]["input"])}</h2>
   <p>{html.escape(result["text"])}</p>
   <p>Sources: {html.escape(", ".join(files) or "none")}</p>
   <p><strong>My check:</strong> {html.escape(verdict)}</p></article>"""
       print(case_id, "done", flush=True)

   Path("docs").mkdir(exist_ok=True)
   Path("docs/index.html").write_text(page + "\n</body></html>\n", encoding="utf-8")
   print("Saved docs/index.html")
   ```

   `html.escape` turns signs such as `<` into safe text, so that an answer can never become part of the page's code.

2. Run `uv run python make_page.py`, and open `docs/index.html` in your browser. The program asked the model again, so an answer may differ from the one you marked. Read each one, and correct your verdicts if needed.
3. Push it. On GitHub, open your repo, then **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, then your branch and the folder `/docs`. GitHub says a page can take [up to 10 minutes](https://docs.github.com/en/pages/quickstart) to appear.
4. Record your screen for two minutes: one good question, one that the documents cannot answer, and one failure. Close private windows first. Put the film in your README.

**Check it worked:** Someone opens your link on their own phone, without your help.

**Check yourself:** Why can GitHub Pages show your answers, but not run your app?

<details><summary>Answer</summary>

It only sends finished files to the browser. Your app needs a computer that runs Python and a model while the visitor waits. That computer costs money, so free offers for it have strict limits.

</details>

**If you are stuck:** A 404 page means the page is not ready yet, or the folder is not `/docs`. In Route 1, read the first error in the Space's log, not the last one. A missing library must be added to `requirements.txt`.

---

## Day 6: Tests that run by themselves (1 h 45 min)

**Goal:** Each push starts your tests on GitHub's computers, and you get a green or a red mark.

**Must do:** [How to use GitHub Actions](https://www.youtube.com/watch?v=BQrohJ3PT7I), video by GitHub, 8 min. It shows where the file goes and how to read a run.

**What can run there?** Not your chat model, because it would be slow on those machines. But three things do not need it: your chunker, your checks and limits, and the search score. The small embedding model and the reranker run well without a GPU.

**Do this:**

1. Make this test file. Read each test and say in one sentence what it protects.

   **`test_docs_rag.py`**

   ```python
   """Tests that need no chat model and no database."""
   from chunks import by_headings, count_tokens
   from evals.checks import check
   from evals.scores import compare
   from evals.search_eval import first_right, mrr
   from limits import MAX_LETTERS, MAX_PER_USER, check_question

   CASE = {"id": "q01", "input": "Which port does Ollama use?", "expected": "11434", "source": "TOOLS.md"}

   def test_heading_is_copied_onto_every_chunk():
       text = "# Fruit\n" + "Mangoes are sweet and yellow.\n" * 60
       chunks = [c for c in by_headings(text) if c.strip()]
       assert len(chunks) > 1
       assert all(c.startswith("# Fruit") for c in chunks)
       assert all(count_tokens(c) <= 250 for c in chunks)

   def test_search_scores():
       assert first_right(["A.md", "B.md"], "B.md") == 2
       assert mrr([1, 2, 0]) == 0.5

   def test_check_finds_a_missing_number():
       assert check(CASE, "It uses port 11434 [2].", ["TOOLS.md"])[0]
       assert not check(CASE, "It uses port 8080 [1].", ["TOOLS.md"])[0]

   def test_compare_counts_fixed_and_broken():
       old = [{"id": "a", "passed": False}, {"id": "b", "passed": True}]
       new = [{"id": "a", "passed": True}, {"id": "b", "passed": False}]
       assert compare(old, new) == (["a"], ["b"])

   def test_limits():
       assert check_question("x" * (MAX_LETTERS + 1), "asha", now=1000)
       for _ in range(MAX_PER_USER):
           assert check_question("What is a token?", "asha", now=1000) is None
       assert check_question("What is a token?", "asha", now=1000)            # one too many
       assert check_question("What is a token?", "ravi", now=1000) is None    # another person is fine
       assert check_question("What is a token?", "asha", now=2000) is None    # after ten minutes
   ```

   Run `uv run pytest`. You should see `5 passed`.

2. Let the search score fail loudly when it drops. In `evals/search_eval.py`, add `import sys` at the top and this below `import time`:

   ```python
   USED_IN_APP = "rerank"          # the method that your rag.py uses
   ```

   In the main part, add one line before the loop and one line at the end of the loop:

   ```python
   rates = {}                                 # before "for name, method in ..."
   rates[name] = hit_rate(places)             # the last line inside the loop
   ```

   And at the very end, after the loop, still inside `if __name__ == "__main__":`

   ```python
   if "--min" in sys.argv:
       lowest = float(sys.argv[sys.argv.index("--min") + 1])
       if rates[USED_IN_APP] < lowest:
           sys.exit(f"Search got worse: {rates[USED_IN_APP]:.2f} is below {lowest}")
   ```

   `sys.exit("...")` ends the program with an error, and GitHub shows an error as red.

3. Choose your limit a little below your own score, so that one unlucky question does not stop you. If your hit rate is 0.88, use 0.80.
4. Make the file `.github/workflows/tests.yml`. The folder name starts with a dot.

   ```yaml
   name: tests
   on: [push]

   permissions:
     contents: read

   jobs:
     tests:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v7
         - uses: astral-sh/setup-uv@v10.4.2
         - run: uv sync --locked
         - run: uv run pytest
         - run: uv run python store.py
         - run: uv run python -m evals.search_eval --min 0.80
   ```

   Each `run` line is a command that you already know. The two `uses` lines are ready-made steps: get your code, and install uv.

5. Commit and push. `uv.lock` and `data/docs` must be in the repo. Open the **Actions** tab and watch.
6. Now make it red on purpose. In `limits.py`, change `>= MAX_PER_USER` to `> MAX_PER_USER`, push, and read the log. Which test noticed? Then undo the change and push again.

**Check it worked:** The Actions tab shows a green run, then a red one, then a green one. We ran the tests on our laptop, but we have not run this workflow file on GitHub.

**Check yourself:** The tests are green. Does that mean the answers are good?

<details><summary>Answer</summary>

No. These tests never ask the chat model. They only show that the cutting, the checks, the limits and the search still work. Before each release, run `evals.run --compare` on your own laptop too.

</details>

**If you are stuck:** An indentation error in the YAML file is the most common problem; use spaces, never tabs. If `uv sync --locked` fails, run `uv lock` on your laptop and commit `uv.lock`. If `docs-rag` has no `uv.lock` even then, see [When something breaks](../TOOLS.md#when-something-breaks).

---

## Day 7: Three real people (1 h 30 min)

**Goal:** Three people use your app, you learn from their failures, and version 1.0 is out.

**Do this:**

1. Ask three people. If you took Route 2, let them use the app on your laptop. Say only this: "This answers questions about a course. Please try it for five minutes, and say aloud what you think."
2. **Do not help, and do not explain.** Write down what they typed, where they stopped, and what they expected. Ask first if you may note their questions. Write no names. After each answer, ask them to press a thumb.
3. Turn at least three of their questions into new lines in `evals/cases.jsonl`, with the right answers. These are the most valuable cases you have, because you did not write them.
4. Start `uv run python -m evals.run --compare`. It can take 10 to 30 minutes, so begin step 6 while it runs. New cases have no old result, so look at them one by one.
5. Repair one thing if it is small. Put the rest under "What it gets wrong".
6. Finish the README:
   - what it does, in two sentences, with a picture of the page;
   - the link or the film;
   - how to install and run it;
   - how well it works, with a link to `EVALS.md`;
   - limits, privacy, and what it gets wrong.
7. Push, and mark the version: `git tag v1.0 && git push --tags`. In older Windows PowerShell, run the two commands on separate lines.
8. Start one habit, for as long as people use the app. **Once a week, run `uv run python calls.py` and read the "not useful" count.** Ask one user what went wrong, and with their permission add that question to `evals/cases.jsonl`. An app can get worse although your code stays the same, for example when its documents become old. This is called **drift**. Two limits: few people vote, so a low count does not prove that all is well. And on a free Space the log [is lost when the Space restarts](https://huggingface.co/docs/hub/spaces-storage), so there you must ask people directly.
9. Close this page and write five sentences from memory: what a log is for, which limits you set, what an image is, what CI checks, and what surprised you about the three people.

**Check it worked:** `v1.0` is on GitHub with a green mark. A stranger can open the link, use the app or read saved answers, and find out where it fails.

---

## The build: `docs-rag` v1.0

**Basic version** (Core)

- A chat page with sources, a note to the visitor, and friendly errors.
- A log of every call and every vote, and six SQL questions about it.
- Limits for length, for one user, and for the whole day.
- A `Dockerfile`, a public page, and tests that run on each push.
- Cases from three real people.

```text
docs-rag/
  app.py
  calls.py
  limits.py
  Dockerfile              and .dockerignore
  make_page.py            or the folder space/
  test_docs_rag.py
  .github/workflows/tests.yml
  README.md
```

**Stretch version** (Go further)

- **Build the image on GitHub.** Add a second job to `tests.yml` with `actions/checkout@v7` and `run: docker build -t docs-rag .`. This also helps if Docker does not run on your laptop.
- **Remember the conversation.** Use `history` to rewrite a follow-up into a full question before the search. Add five follow-up questions to your cases, and measure.
- **A hosted model behind the app.** Put the key in a secret or an environment variable, never in the code. Set a hard spending limit at the provider **before** the link is public. See [Accounts, age and money](../TOOLS.md#accounts-age-and-money).
- **Another host.** [Streamlit Community Cloud](https://docs.streamlit.io/deploy/streamlit-community-cloud) hosts Streamlit apps for free, but you must write the page again, and it has no Ollama. A small rented server can run your container. Then you are also responsible for updates, HTTPS and the bill.
- **A better chart of your log.** Draw the number of calls and the average seconds for each day.

## You are done when

- [ ] The page shows an answer with sources, and a note that this is an AI.
- [ ] `uv run python calls.py` answers six questions. One is about errors, and one is about votes.
- [ ] A too-long question and too many questions both get a friendly message.
- [ ] You ran the app from a Docker image, or you wrote down why Docker does not run on your laptop.
- [ ] A public link opens on another person's phone.
- [ ] The Actions tab shows one red run that you caused and a green run after it.
- [ ] Three questions from real people are in `evals/cases.jsonl`, and `v1.0` is on GitHub.

## Common mistakes

1. **Waiting until it is perfect.** Publish with an honest list of faults. Real users find more in an hour than you do in a week.
2. **Showing Python errors to visitors.** They do not help the visitor, and they can show private paths. Print them in your own log.
3. **Saving everything people type.** Save only what you need, and say what you save.
4. **Putting a key in the image or the repo.** Anyone who gets the image can read it. Pass secrets in when you start the app.
5. **Explaining the app while someone tests it.** Your real users will not have you beside them.

---

## Month checkpoint: Month 2 is finished

You have one repo that grew for four weeks: `docs-rag`. Together with Month 1 you now have five: `token-budget`, `mini-gpt`, `local-llm-bench`, `answer-checker` and `docs-rag`.

You can now:

- build an app that answers from documents and shows its sources;
- improve a search step by step, and show the numbers;
- test an AI app, and say how sure you are of the result;
- put an app in front of other people, with limits, logs and automatic tests.

Can you explain each line to a friend without opening the files? If one of them is weak, repeat that one day, not the whole week. Next month you train and shrink a model of your own.

---

Checked: December 2026. Next check due: June 2027.

← [Week 7: Evals: Prove It Works](./WEEK-07.md) · [All weeks](../README.md) · [Week 9: Fine-Tuning 1: Data and a First LoRA](./WEEK-09.md) →
