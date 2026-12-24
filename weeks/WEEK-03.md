# Week 3: Run Open Models and Choose One

> Month 1: Foundations · about 12 hours · Build: `local-llm-bench`

## In plain words

Last week you trained a very small model. This week you run real ones on your own laptop. You also open one up, to see how it chooses each word and how it saves work. At the end you pick a model the way you would pick a used bicycle: you do not trust the advert, you ride two of them on the same road and compare.

## What you will learn

- Talk to a local model from Python, and show its answer piece by piece.
- See the model's list of possible next tokens, and change the choice with temperature.
- Explain what a chat template is, and what goes wrong without it.
- Measure what the KV cache saves, and work out its memory with a formula.
- Decide when hidden thinking is worth the extra time.
- Compare two models on your own 20 questions, and defend your choice.

## Why it matters

New models appear every few months, and each one arrives with good-looking charts. Those charts rarely test your task, in your language, on your laptop. A small, fair test of your own answers a better question: which model should *I* use for *this*? You will reuse this skill in Week 11 and in your capstone.

## Before you start

- **What you need to know:** tokens from [Week 1](./WEEK-01.md), and softmax and logits from [Week 2](./WEEK-02.md). If a line of Python looks strange, check the short forms box in Week 1, Day 3.
- **What to install:** Ollama and two models (about 4 GB together), and one small lab model (about 1 GB). Use Wi-Fi.
- **Cost:** 0. No account.
- **Hardware:** Path A, laptop only. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| Inference | Using a trained model. |
| Open-weight model | A model whose weights you can download. |
| Temperature | A setting for how adventurous the word choice is. |
| Chat template | The exact text layout a chat model expects. |
| Streaming | Showing the answer piece by piece. |
| Context window | How many tokens a model can read and write at once. |
| KV cache | Saved work on earlier tokens, so the model does not repeat it. |
| Reasoning model | A model that writes hidden working before it answers. |
| Reasoning effort | A setting for how much hidden working to do. |
| Latency | How long you wait. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: Talk to a model from Python (1 h 45 min)

**Goal:** Run a model on your laptop, and show its answer while it is being written.

**Must do:** [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=1561s), Andrej Karpathy, only 26:01 to 31:09 (5 min). It shows what "using a trained model" means: predict one token, add it, repeat.

**Do this:**

1. If you do not have Ollama yet, follow [step 4 of the setup](../TOOLS.md#set-up-your-computer). Ollama is the program that runs models on your computer.
2. First go up to your `ai-course` folder with `cd ..`, and check with `pwd` that the path ends in `ai-course`. If you stay inside the last project, the two get mixed up: see [how to start a project](../TOOLS.md#5-start-a-project). Then make the new project.

   ```bash
   uv init --no-package --python 3.12 local-llm-bench
   cd local-llm-bench
   ```

   Then open the new `local-llm-bench` folder in VS Code, so that your files and your terminal are in the right place.

3. Download both models. Start this now. Open a second terminal, and do the next steps there while it runs.

   ```bash
   ollama pull qwen3.5:2b
   ollama pull qwen3.5:0.8b
   ```

4. **Linux only:** copy the two `[tool.uv...]` parts from the end of last week's `pyproject.toml` into the new one, as before.
5. Install the libraries.

   ```bash
   uv add openai torch transformers pytest
   ```

6. Save this file. Every later project uses it, and you can copy it each time. If you did Phase 0, you have it already.

   **`llm.py`**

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

7. Test it with `uv run python llm.py`. Then read it again with this table.

   | Line | What it does |
   |---|---|
   | `os.getenv("LLM_MODEL", "qwen3.5:2b")` | Uses the setting `LLM_MODEL` if there is one. If not, uses `qwen3.5:2b`. |
   | `base_url` | The address of the model server. `localhost` means your own computer. |
   | `api_key` | A password. Ollama accepts any text here. |
   | `**options` | Collects extra settings, such as `temperature=0`, and passes them on. |
   | `setdefault` | Fills in a setting only if you did not give one. |
   | `max_completion_tokens` | Stops the model after this many tokens. |
   | `if __name__ == "__main__":` | The hello test runs only when you start `llm.py` itself, not when another file imports it. |

8. Now build a chatbot that streams. With `stream=True` the server sends small pieces, and you print each one as it arrives.

   **`chatbot.py`**

   ```python
   """chatbot.py: talk to a local model. The answer appears piece by piece."""
   from llm import chat

   messages = []                                             # the whole conversation so far
   while True:
       question = input("You: ")
       if question == "quit":
           break
       messages.append({"role": "user", "content": question})

       answer = ""
       print("Model: ", end="")
       for piece in chat(messages, stream=True):             # send pieces as they are ready
           text = piece.choices[0].delta.content if piece.choices else None
           if text:
               print(text, end="", flush=True)               # flush=True: show it now
               answer += text
       print()
       messages.append({"role": "assistant", "content": answer})
   ```

**Check it worked:** Tell it your name, then ask "What is my name?". The words should appear one after another, and it should know your name.

**Check yourself:** The model does not get faster when you stream. Why do almost all chat apps do it?

<details><summary>Answer</summary>

You start reading after one second, not after twenty. The total time is the same, but the waiting time before the first word is much shorter.

</details>

**If you are stuck:** `Connection error` means that Ollama is not running. `model not found` means that the download is not finished, or the name has a typing mistake. See [when something breaks](../TOOLS.md#when-something-breaks).

---

## Day 2: How a model picks the next word (1 h 45 min)

**Goal:** Look at the real scores inside a model, and change its choice with temperature.

**Must do:** [Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M&t=1342s), 3Blue1Brown, only 22:22 to 26:03 (4 min). You saw another part of this video in Week 1. This part shows softmax with temperature.

**The idea.** For each step, the model gives every token in its vocabulary a score. Softmax turns the scores into chances, and one token is picked. Temperature divides the scores first:

chance of token *i* = e^(score *i* / T) / (sum of e^(score *j* / T) over all tokens)

A small T makes the leader stronger. A large T gives the others a better chance. Think of choosing lunch: at low temperature you order your usual dish every day, and at high temperature you try something strange.

**Do this:**

1. By hand: three tokens have the scores 2, 1 and 0. Find the three chances for T = 1, then for T = 0.5.
2. Ollama can show the chances of only a few top tokens, 20 at most. We want the scores of all of them. So today we use the `transformers` library, which lets us look inside. The lab model is [Qwen2.5-Coder-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct). It is from 2024. We use it because its design is plain, it has no hidden thinking, and it runs on a laptop.

   Make a folder called `labs` in your project, and save this file in it.

   **`labs/look_inside.py`**

   ```python
   import torch
   from transformers import AutoModelForCausalLM, AutoTokenizer

   NAME = "Qwen/Qwen2.5-Coder-0.5B-Instruct"
   tokenizer = AutoTokenizer.from_pretrained(NAME)
   model = AutoModelForCausalLM.from_pretrained(NAME, dtype="auto")

   for text in ["The capital of France is", "My favourite food is"]:
       inputs = tokenizer(text, return_tensors="pt")     # "pt": give me PyTorch tensors
       with torch.no_grad():                             # we are not training
           logits = model(**inputs).logits[0, -1]        # the scores for the next token only

       for temperature in [0.2, 0.7, 1.5]:
           probs = torch.softmax(logits / temperature, dim=-1)
           top = torch.topk(probs, 5)
           print(f"\n{text} ...   temperature {temperature}")
           for p, i in zip(top.values, top.indices):
               print(f"  {p.item():.3f}  {tokenizer.decode([i])!r}")
   ```

3. Run it with `uv run python labs/look_inside.py`. The first run downloads about 1 GB. The `!r` in the last line prints the token inside quotes, so you can see its spaces.
4. Change the second text to a sentence of your own.
5. Now see the same setting in Ollama. Write a short file that prints this three times with `temperature=0`, then three times with `temperature=1.5`. Save it next to `llm.py`, not in `labs`. Python looks for `llm.py` in the folder of the file that you run.

   ```python
   from llm import ask
   print(ask("Invent a name for a new sweet. Reply with only the name.", temperature=0))
   ```

**Check it worked:** By hand you should get 0.67, 0.24 and 0.09 for T = 1, and 0.87, 0.12 and 0.02 for T = 0.5. From the lab model we got this:

| Text | T | First choice | Second choice |
|---|---|---|---|
| The capital of France is | 0.2 | ` Paris` 1.000 | ` London` 0.000 |
| The capital of France is | 1.5 | ` Paris` 0.354 | ` London` 0.015 |
| My favourite food is | 0.2 | ` sushi` 0.879 | ` pizza` 0.119 |
| My favourite food is | 1.5 | ` sushi` 0.123 | ` pizza` 0.090 |

Look at the first two rows. The model is nearly certain about Paris. At T = 1.5 it would still say something else about two times in three.

**Check yourself:** You want a model to pull dates out of letters. Should the temperature be high or low?

<details><summary>Answer</summary>

Low. There is one right answer, and you want the same result each time. A high temperature helps when you want many different ideas.

</details>

**If you are stuck:** Inside `transformers`, `temperature=0` gives an error, because we cannot divide by zero. There you write `do_sample=False`, which means "always take the top token". Servers such as Ollama accept `temperature=0` and do the same.

**Go further (optional):** [How to generate text](https://huggingface.co/blog/how-to-generate), Hugging Face blog, 25 min. It explains two more settings, top-k and top-p, with pictures. Some newer hosted models no longer let you change any of these settings, so check the provider's page.

---

## Day 3: Chat templates (1 h 45 min)

**Goal:** See the exact text a chat model receives, and what happens when the layout is wrong.

**Must do:** [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=3563s), only 59:23 to 1:20:32 (21 min). It shows how a text predictor is turned into an assistant by training on example conversations.

**The idea.** A chat model still only continues text. In training, its conversations had one fixed layout, with special marks for "the user speaks" and "the assistant speaks". This layout is the chat template. It is like a form at a bank: write the same words in the wrong boxes, and the clerk gets confused.

**Do this:**

1. Make this file and run it.

   **`labs/templates.py`**

   ```python
   from transformers import AutoModelForCausalLM, AutoTokenizer

   NAME = "Qwen/Qwen2.5-Coder-0.5B-Instruct"
   tokenizer = AutoTokenizer.from_pretrained(NAME)
   model = AutoModelForCausalLM.from_pretrained(NAME, dtype="auto")
   text = "I have a maths exam tomorrow."


   def reply(inputs):
       """Give the model tokens. Return only the new text."""
       out = model.generate(**inputs, max_new_tokens=60, do_sample=False)
       return tokenizer.decode(out[0][inputs["input_ids"].shape[1]:])


   # Wrong: plain text, with no template
   print("WITHOUT TEMPLATE:\n", reply(tokenizer(text, return_tensors="pt")))

   # Right: the layout this model was trained on
   messages = [{"role": "user", "content": text}]
   print("\nTHE TEMPLATE:\n",
         tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True))
   inputs = tokenizer.apply_chat_template(
       messages, add_generation_prompt=True, return_tensors="pt", return_dict=True)
   print("WITH TEMPLATE:\n", reply(inputs))
   ```

2. Find these three things in the printed template: a standing instruction that you did not write, your own message, and the place where the assistant should begin.
3. Change `add_generation_prompt=True` to `False` in both places. What changes in the template, and in the answer?

**Check it worked:** We got this. The first answer continues your sentence like a story and repeats itself. The second one replies to you, and ends with a stop mark.

```text
WITHOUT TEMPLATE:
  I will be taking the exam in the morning and will be taking the exam in the afternoon.
  I will be taking the exam in the morning and will be ...

WITH TEMPLATE:
 Sure! I'm here to help you with your maths exam tomorrow. What specific questions or
 topics do you need help with?<|im_end|>
```

**Check yourself:** On Day 1 you never used a template, and the chatbot worked. Why?

<details><summary>Answer</summary>

Ollama added it for you. You sent a list of messages, and the server turned it into the right layout for that model. You need to think about templates when you load a model yourself, for example when you fine-tune one in Week 9.

</details>

**If you are stuck:** A memory error means that other programs use too much memory. Close your browser and try again.

**Go further (optional):** [Chat templates](https://huggingface.co/docs/transformers/main/en/chat_templating), Hugging Face docs, 10 min. It compares the layouts of two models made from the same base, so you can see that there is no single standard.

---

## Day 4: The KV cache (1 h 45 min)

**Goal:** Measure how much time saved work can save, then work out what it costs in memory.

**Must do:** [The KV Cache: Memory Usage in Transformers](https://www.youtube.com/watch?v=80bIUggRJf4), Efficient NLP, 9 min. It explains what is saved, and gives the memory formula that you use below.

**The idea.** To write token 101, the model needs the keys and values of tokens 1 to 100 (Week 2, Day 2). Those do not change. Without a cache, it works them all out again for every new token. It is like reading a whole book from page 1 each time you want to add one line at the end. The KV cache keeps the finished work, so only the newest token is new.

**Do this:**

1. Make this file. **Start it, then do step 2 while it runs.** It can take ten minutes or more on a slow laptop.

   **`labs/cache.py`**

   ```python
   import time

   from transformers import AutoModelForCausalLM, AutoTokenizer

   NAME = "Qwen/Qwen2.5-Coder-0.5B-Instruct"
   tokenizer = AutoTokenizer.from_pretrained(NAME)
   model = AutoModelForCausalLM.from_pretrained(NAME, dtype="auto")
   inputs = tokenizer("Once upon a time there was a small robot who", return_tensors="pt")


   def seconds(new_tokens, use_cache):
       began = time.time()
       model.generate(**inputs, min_new_tokens=new_tokens, max_new_tokens=new_tokens,
                      do_sample=False, use_cache=use_cache)
       return time.time() - began


   seconds(5, True)                       # one warm-up run that we do not count
   for new_tokens in [25, 50, 100]:
       on, off = seconds(new_tokens, True), seconds(new_tokens, False)
       print(f"{new_tokens:4d} tokens   cache on {on:6.1f} s   cache off {off:6.1f} s", flush=True)
   ```

2. Now the memory. The cache keeps one key and one value for each layer. For **one token** it needs:

   2 (key and value) × layers × KV heads × numbers per head × bytes per number

   Work this out for our lab model: 24 layers, 2 KV heads, 64 numbers per head, 2 bytes per number.
3. Do it again for a larger model with 32 layers, 32 KV heads, 128 numbers per head and 2 bytes. Then multiply by 8,192 tokens.

| New tokens | Cache on (s) | Cache off (s) | How many times slower? |
|---|---|---|---|
| 25 | `__` | `__` | `__` |
| 50 | `__` | `__` | `__` |
| 100 | `__` | `__` | `__` |

**Check it worked:** "Cache off" is clearly slower, and the gap grows with the number of tokens. In an earlier test on a busy laptop, 100 tokens took 12 seconds with the cache and 326 seconds without it. Your numbers will differ. The shape should not.

<details><summary>Answer to the memory sums</summary>

- Lab model: 2 × 24 × 2 × 64 × 2 = 12,288 bytes, about 12 KB for each token. For 8,192 tokens that is about 100 MB.
- Larger model: 2 × 32 × 32 × 128 × 2 = 524,288 bytes, about 0.5 MB for each token. For 8,192 tokens that is about 4 GB, on top of the model itself.

</details>

**Check yourself:** The lab model has 14 query heads but only 2 KV heads. What does that do to its cache?

<details><summary>Answer</summary>

It makes it 7 times smaller than with 14 KV heads. This is GQA, from the table at the end of Week 2. Now you can see why it is popular.

</details>

**If you are stuck:** If the first line does not appear after five minutes, stop it with `Ctrl+C` and use `[10, 20, 40]`.

**Go further (optional):**
- [Understanding and Coding the KV Cache in LLMs from Scratch](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms), Sebastian Raschka, article. Add a cache to a small GPT, much like your `mini-gpt`.
- Hosted models use the same idea across requests, and charge less for the start of a prompt that they have seen before. Read the price rules for [Claude](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) or [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching). Week 12 does the arithmetic.

---

## Day 5: Models that think first (1 h 45 min)

**Goal:** Find out what hidden thinking costs, and when it helps.

**Must do:** [A Visual Guide to Reasoning LLMs](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-reasoning-llms), Maarten Grootendorst, article with pictures. Read only to the end of "What is test-time Compute?", about 10 min. It shows the difference between answering at once and working on scratch paper first.

**The idea.** In a maths exam you use rough paper before you write the answer. A reasoning model does this too. It writes extra tokens that you normally do not see, and then it answers. The setting is called reasoning effort. Thinking can help with hard questions. It always costs tokens and time.

**Do this:**

1. Make the question file. Each line is one JSON object. The answers are short, so that a program can check them.

   **`questions.jsonl`**

   ```json
   {"id": "q01", "input": "What is 17 * 6? Reply with only the number.", "expected": "102"}
   {"id": "q02", "input": "A pen costs 7 rupees. I buy 13 pens and pay 100 rupees. How much change do I get? Reply with only the number.", "expected": "9"}
   {"id": "q03", "input": "A train covers 180 km in 2.5 hours. What is its average speed in km/h? Reply with only the number.", "expected": "72"}
   {"id": "q04", "input": "What is the derivative of x^3 at x = 2? Reply with only the number.", "expected": "12"}
   {"id": "q05", "input": "What is the chemical symbol for sodium? Reply with only the symbol.", "expected": "Na"}
   {"id": "q06", "input": "How many planets are in the Solar System? Reply with only the number.", "expected": "8"}
   {"id": "q07", "input": "What does this Python code print? print(len([1, 2, 3, 4]) * 2) Reply with only the output.", "expected": "8"}
   {"id": "q08", "input": "What does this Python code print? print('abcd'[1:3]) Reply with only the output.", "expected": "bc"}
   {"id": "q09", "input": "How many times does the letter r appear in the word strawberry? Reply with only the number.", "expected": "3"}
   {"id": "q10", "input": "Asha is taller than Ravi. Ravi is taller than Meena. Who is the shortest? Reply with only the name.", "expected": "Meena"}
   ```

2. Make the checker. Write `is_right` yourself.

   **`check.py`**

   ```python
   """check.py: load the questions, and decide if an answer is right."""
   import json
   from pathlib import Path


   def load_questions(path="questions.jsonl"):
       """Read one question from each line of the file."""
       lines = Path(path).read_text(encoding="utf-8").splitlines()
       return [json.loads(line) for line in lines if line.strip()]


   def words_in(text):
       """'The answer is **1,200**.' becomes ['the', 'answer', 'is', '1200']."""
       text = text.lower().replace(",", "")
       text = "".join(c if c.isalnum() or c == "." else " " for c in text)
       return [word.strip(".") for word in text.split()]


   def is_right(answer, expected):
       """True if the expected word or number is in the answer, as a whole word."""
       # TODO: one line. Use words_in(answer), and remember small and capital letters.
   ```

   <details><summary>Answer to the TODO</summary>

   ```python
   return expected.lower() in words_in(answer)
   ```

   </details>

3. Make the experiment. **Start it, then read the article while it runs.** It may take 10 to 20 minutes.

   **`thinking.py`**

   ```python
   """thinking.py: the same 10 questions, without and with hidden thinking."""
   import time

   from check import is_right, load_questions
   from llm import chat

   for effort in ["none", "medium"]:
       right = tokens = 0                                     # both start at 0
       began = time.time()
       for q in load_questions()[:10]:
           reply = chat([{"role": "user", "content": q["input"]}],
                        reasoning_effort=effort, max_completion_tokens=3000)
           answer = reply.choices[0].message.content or ""
           ok = is_right(answer, q["expected"])
           right += ok                                        # True counts as 1
           tokens += reply.usage.completion_tokens
           print(f"{effort:<7}{q['id']}  {'right' if ok else 'WRONG'}  {answer.strip()[:40]!r}")
       print(f"--> {effort}: {right}/10 right, {tokens} tokens, {time.time() - began:.0f} seconds\n")
   ```

4. Now see a trap. Ask one question with `medium` effort, but allow only 100 tokens:

   ```python
   from llm import chat

   question = [{"role": "user", "content": "I buy 13 pens at 7 rupees each and pay 100 rupees. How much change do I get?"}]
   reply = chat(question, reasoning_effort="medium", max_completion_tokens=100)
   print("answer:     ", repr(reply.choices[0].message.content))
   print("tokens used:", reply.usage.completion_tokens)
   print("stopped by: ", reply.choices[0].finish_reason)
   ```

| Effort | Right (of 10) | Tokens | Seconds |
|---|---|---|---|
| none | `__` | `__` | `__` |
| medium | `__` | `__` | `__` |

**Check it worked:** Your table is full, and step 4 prints something like this:

```text
answer:      ''
tokens used: 100
stopped by:  length
```

The answer is empty, and there is no error message. The model spent all its tokens on hidden thinking. (In our test of this trap, `qwen3.5:0.8b` used up a limit of 1,500 tokens this way. We have not run the exact lines above. If you get an answer, try a smaller limit.) If you see an empty answer in a later week, think of this first.

**Check yourself:** You build an app that sorts 5,000 short messages into 3 groups. Would you turn thinking on?

<details><summary>Answer</summary>

Probably not at first. The task is short and you do it 5,000 times, so the extra tokens add up. Test 30 messages both ways. Turn thinking on only if it gives clearly better answers.

</details>

**If you are stuck:** An error with `NoneType` in it means that `is_right` does not return anything yet. If `medium` takes too long, use only the first 5 questions, `[:5]`.

---

## Day 6: Build the comparison (1 h 45 min)

**Goal:** One command that tests two models and prints a table.

**Must do:** The model page for [`qwen3.5`](https://ollama.com/library/qwen3.5), 10 min. Practise reading it like a food label. Find the download size, the context window, and what kinds of input the model accepts. Then find the licence on [its Hugging Face page](https://huggingface.co/Qwen/Qwen3.5-2B). The licence says what you are allowed to do with the model.

**How to read a model name:** in `Qwen2.5-Coder-0.5B-Instruct`, `0.5B` means half a billion weights, `Coder` says what it was trained for, and `Instruct` means it was trained to follow instructions and chat.

**Will it fit?** Multiply the number of weights by the bytes for each weight. 2 billion weights × 1 byte is about 2 GB. Add some room for the KV cache and for your other programs.

**Do this:**

1. Add 10 questions of your own to `questions.jsonl`, `q11` to `q20`. Take them from your school books, or from a task that you care about. Include two in your own language. Each one needs one short, certain answer.
2. Make the file below, and complete the two TODOs.

   **`bench.py`**

   ```python
   """bench.py: ask two models the same questions.
   Usage: uv run python bench.py qwen3.5:2b qwen3.5:0.8b"""
   import json
   import sys
   import time

   import llm
   from check import is_right, load_questions


   def ask_all(model, questions):
       """Ask one model every question. Return one result for each question."""
       llm.MODEL = model
       llm.ask("Say hi.")                          # warm-up: loads the model, and is not counted
       results = []
       for q in questions:
           began = time.time()
           reply = llm.chat([{"role": "user", "content": q["input"]}], temperature=0)
           answer = reply.choices[0].message.content or ""
           results.append({
               "model": model,
               "id": q["id"],
               "output": answer,
               "passed": is_right(answer, q["expected"]),
               "seconds": round(time.time() - began, 2),
               "tokens_in": reply.usage.prompt_tokens,
               "tokens_out": reply.usage.completion_tokens,
           })
       return results


   def tokens_per_second(model):
       """Time one long answer. Short answers are too short to measure speed."""
       llm.MODEL = model
       began = time.time()
       reply = llm.chat([{"role": "user", "content": "Explain in about 150 words why the sky is blue."}])
       # TODO 1: return the tokens written, divided by the seconds passed.


   def summary(results):
       """Return (how many right, how many asked, average seconds)."""
       # TODO 2


   if __name__ == "__main__":
       everything = []
       print("| Model | Right | Seconds per question | Tokens a second |")
       print("|---|---|---|---|")
       for model in sys.argv[1:]:
           results = ask_all(model, load_questions())
           right, asked, average = summary(results)
           print(f"| {model} | {right}/{asked} | {average:.1f} | {tokens_per_second(model):.1f} |")
           everything += results
       with open("results.jsonl", "w", encoding="utf-8") as file:
           for row in everything:
               file.write(json.dumps(row, ensure_ascii=False) + "\n")
   ```

3. Run `uv run python bench.py qwen3.5:2b qwen3.5:0.8b`.
4. Open `results.jsonl` and read every wrong answer. Is the model wrong, or is your checker too strict?

**Check it worked:** You get a table with two rows, and `results.jsonl` has 40 lines.

<details><summary>Answer to the two TODOs</summary>

```python
# TODO 1
return reply.usage.completion_tokens / (time.time() - began)

# TODO 2
right = sum(r["passed"] for r in results)
average = sum(r["seconds"] for r in results) / len(results)
return right, len(results), average
```

</details>

**Check yourself:** Model A gets 15 of 20 right and model B gets 14 of 20. Is A better?

<details><summary>Answer</summary>

You cannot say. One question is 5 points, and with other questions the order could change. A gap of one or two questions can be luck. Week 7 shows how to work out how large a gap must be.

</details>

**If you are stuck:** An error with `NoneType` in it means that one of your TODOs does not return anything yet. If a right answer is marked wrong, print `words_in(answer)` and look at it. If the program stops with a timeout, the model is too slow for your laptop, so compare `qwen3.5:0.8b` with thinking on and off.

---

## Day 7: Choose, test and write (1 h 30 min)

**Goal:** A clear choice, with reasons that someone else can check.

**Do this:**

1. Make the test file, write the third test, and run `uv run pytest`.

   **`test_check.py`**

   ```python
   from bench import summary
   from check import is_right


   def test_finds_the_answer_inside_a_sentence():
       assert is_right("You get **9** rupees back.", "9")


   def test_does_not_accept_part_of_a_number():
       assert not is_right("The answer is 19.", "9")


   # Test 3 (yours): summary() of two results, one passed and one not, must say 1 right out of 2.
   ```

2. In `README.md`, put your table, your computer (memory and processor), the date, and three wrong answers copied from `results.jsonl`.
3. Add a part called "Which one I would choose, and why". Name one task for which you would choose the *other* model. Use these questions:

   | Question | Why it matters |
   |---|---|
   | Is it right often enough **for this task**? | A joke writer may be wrong. A medicine reminder may not. |
   | Is it fast enough? | A chat needs seconds. A job that runs at night can wait. |
   | Does it fit on the computer that will run it? | A model that does not fit is not a choice. |
   | Does the licence allow your use? | Some models do not allow every use. |
   | May the data leave the computer? | If not, a local model may be the only option. |

4. Push to a GitHub repo called `local-llm-bench`.
5. Close everything, and write five sentences from memory about temperature, templates, the KV cache, thinking and your choice.

**Check it worked:** `pytest` ends with `3 passed`. A friend can read your README and say which model you chose and why.

---

## The build: `local-llm-bench`

**Basic version** (Core)

- Chats with a local model, with streaming.
- Compares two models on 20 questions with known answers.
- Reports right answers, seconds per question and tokens a second.
- Has 3 passing tests, and a README with a choice and its reasons.

```text
local-llm-bench/
  llm.py
  chatbot.py
  check.py
  thinking.py
  bench.py
  questions.jsonl
  test_check.py
  README.md
  labs/
```

Example output. Yours will differ.

```text
| Model | Right | Seconds per question | Tokens a second |
|---|---|---|---|
| qwen3.5:2b | __/20 | __ | __ |
| qwen3.5:0.8b | __/20 | __ | __ |
```

**Stretch version** (Go further)

- **Repeat each run three times** with `temperature=0.7`. Report the lowest and highest score, not only the average.
- **Add a hosted model.** Change the settings, not the code: see [the helper](../TOOLS.md#the-llmpy-helper), and read [age and money](../TOOLS.md#accounts-age-and-money) first. Add a column for the price of one run. We have not run this step.
- **Compare attention code.** Load the lab model with `attn_implementation="eager"`, then with `"sdpa"`. They do the same maths with different code. Time both. [This page](https://huggingface.co/docs/transformers/main/en/attention_interface) explains the names. A third one, FlashAttention, needs newer graphics cards than the free Colab one.
- **Fill in the middle.** Code editors ask a model to complete the gap between two pieces of code. The Qwen team shows [how to write such a prompt](https://github.com/QwenLM/Qwen3-Coder#fill-in-the-middle-with-qwen3-coder). Their marks were also in the older Coder models, so try them on the lab model, without a chat template. Check five results by hand.
- **Do not run code that a model wrote** on your own computer to score it. Public coding tests need this, and it is not safe without a closed box. You build one in Week 13.

## You are done when

- [ ] `chatbot.py` shows its answer piece by piece and remembers your name.
- [ ] Your notes have the three chances for T = 1 and T = 0.5, worked out by hand.
- [ ] You can point to three parts of a printed chat template.
- [ ] Your cache table is full, and you know what 8,192 tokens cost in memory for both models.
- [ ] Your thinking table is full, and you have seen the empty answer.
- [ ] `results.jsonl` has 40 lines, and 10 of the questions are yours.
- [ ] `local-llm-bench` is on GitHub with 3 passing tests and a choice you can defend.

## Common mistakes

1. **Counting the loading time.** The first question after a change of model is slow, because the model must load. Do one warm-up run that you do not count.
2. **Trusting one lucky answer.** Ask several questions before you call a model good or bad.
3. **Writing questions with long answers.** "Explain photosynthesis" cannot be checked by a simple program. Ask for one word or one number.
4. **Changing two things at once.** Compare two models with the same effort, the same temperature and the same questions.
5. **Forgetting other programs.** A video call in the background can make a model look slow.

---

Checked: December 2026. Next check due: June 2027.

← [Week 2: Inside the Transformer](./WEEK-02.md) · [All weeks](../README.md) · [Week 4: Prompts, Structured Output and Tools](./WEEK-04.md) →
