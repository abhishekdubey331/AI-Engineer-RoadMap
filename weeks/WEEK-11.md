# Week 11: Make It Small and Serve It

> Month 3: Your Own Model, Run Well · about 12 hours · Build: `model-serving-bench`

## In plain words

You can write 3.14159 as 3.14 and still build a good wheel. Models are full of long numbers, and we can round them too. The file gets much smaller, and it often still works. This week you round your own model in three ways and measure what was lost. Then you put it behind a small server, let eight users ask at once, and find out how long they wait.

## What you will learn

- Round weights by hand, undo it, and measure the error.
- Turn your fine-tuned model into three smaller files.
- Compare file size, speed and score in one table.
- Serve a model on your laptop, and point any earlier project at it.
- Measure waiting time for many users with p50 and p95.
- Do the sum that tells you if your own server is cheaper than an API.

## Why it matters

A model that needs a costly machine cannot be used by everyone. Rounding is why a language model can run on a laptop at all. Serving is the other half: a model that is quick for you alone can be painfully slow for ten people. You can only make good choices here with your own measurements.

## Before you start

- **What you need to know:** the memory sums from [Week 10](./WEEK-10.md), Day 3, the KV cache from [Week 3](./WEEK-03.md), and margins from [Week 7](./WEEK-07.md).
- **What to install:** llama.cpp, a free program that runs models. See Day 2. Keep about 3 GB of disk space free for the model files.
- **Cost:** 0. No account and no API key.
- **Hardware:** Path A, laptop only. The optional vLLM part needs Path B or C. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

**Did you not finish Week 10?** Use the [ready files from the Qwen team](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct-GGUF) instead: `fp16` (1,266 MB, use it in place of `f16`), `q8_0` (676 MB), `q4_k_m` (491 MB) and `q2_k` (415 MB). The steps from Day 3 stay the same. Expect lower scores, because that model was not trained on your task.

## New words

| Word | Meaning |
|---|---|
| Quantization | Store weights with fewer bits, like rounding 3.14159 to 3.14. |
| GGUF | A file format for running models on ordinary computers. |
| VRAM | The memory on a graphics card. |
| TTFT (time to first token) | How long until the first piece appears. |
| Throughput | Total tokens a second for all users together. |
| Continuous batching | A new request joins as soon as another finishes. |
| p50 and p95 | Half of requests are faster than p50; 95 in 100 are faster than p95. |
| vLLM | A program that serves models to many users on a GPU. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: Rounding by hand (1 h 45 min)

**Goal:** Squeeze four weights into 16 levels, undo it, and measure the damage.

**Must do:** [LLM Quantization Explained](https://www.youtube.com/watch?v=jUIjgp4puvw), video by KodeKloud, 4 min. It gives the whole idea before you do the sums.

**The idea.** With 4 bits you can write only 16 different patterns, because 2⁴ = 16. So each weight must become one of at most 16 levels. We use 15 of them, the whole numbers from −7 to 7, because then zero stays exactly zero. We also store one extra number, the **scale**, which says how big one level is.

**Do this:**

1. **On paper.** The weights are −1.0, 0.3, 0.72 and 1.0.
   - The largest size is 1.0, and the top level is 7. So `scale = 1.0 / 7 = 0.1429`.
   - Divide each weight by the scale and round to a whole number.
   - Multiply back. How far is each result from the start?

   <details><summary>Answer</summary>

   | Weight | Divided | Stored | Back | Error |
   |---|---|---|---|---|
   | −1.0 | −7 | −7 | −1.000 | 0 |
   | 0.3 | 2.1 | 2 | 0.286 | 0.014 |
   | 0.72 | 5.04 | 5 | 0.714 | 0.006 |
   | 1.0 | 7 | 7 | 1.000 | 0 |

   </details>

2. Make the project. First go up to your `ai-course` folder with `cd ..`, and check with `pwd` that the path ends in `ai-course`. Then run:

   ```bash
   uv init --no-package --python 3.12 model-serving-bench
   cd model-serving-bench
   uv add openai numpy
   mkdir models
   ```

3. Save this as `rounding.py`. **Before you run it**, guess the biggest error with 2 bits.

   ```python
   """rounding.py: squeeze four numbers into 16 levels, undo it, and measure the damage."""
   import numpy as np

   weights = np.array([-1.0, 0.3, 0.72, 1.0])
   for bits in (8, 4, 2):
       top = 2 ** (bits - 1) - 1                    # 4 bits: levels -7 to 7
       scale = np.abs(weights).max() / top          # the size of one step
       levels = np.round(weights / scale)           # what we store: small whole numbers
       back = levels * scale                        # what the model uses
       print(f"{bits} bits, step {scale:.4f}, stored {levels.astype(int)}, "
             f"back {np.round(back, 3)}, biggest error {np.abs(back - weights).max():.3f}")

   big = np.random.default_rng(0).normal(0, 0.02, 32_000).astype(np.float32)     # like real weights: many near 0
   big[0] = 1.0                                     # one unusually large weight
   for name, group in (("one scale for all", 32_000), ("one scale for every 32", 32)):
       parts = big.reshape(-1, group)
       scale = np.abs(parts).max(axis=1, keepdims=True) / 7
       error = np.abs(np.round(parts / scale) * scale - parts).mean()
       print(f"4 bits, {name}: average error {error:.5f}")
   ```

4. Compare. This output should be the same on your computer.

   ```text
   8 bits, step 0.0079, stored [-127   38   91  127], back [-1.     0.299  0.717  1.   ], biggest error 0.003
   4 bits, step 0.1429, stored [-7  2  5  7], back [-1.     0.286  0.714  1.   ], biggest error 0.014
   2 bits, step 1.0000, stored [-1  0  1  1], back [-1.  0.  1.  1.], biggest error 0.300
   4 bits, one scale for all: average error 0.01592
   4 bits, one scale for every 32: average error 0.00165
   ```

**Read the last two lines.** One unusually large weight makes the steps too big for all the others, and small weights are rounded to zero. If each group of 32 weights has its own scale, only one group suffers. In our test the average error was about ten times smaller. Real methods work in small groups for this reason.

**Check it worked:** Your paper answers match the 4-bit line.

**Check yourself:** 32 weights at 4 bits, plus one 16-bit scale for the group. How many bits does each weight really cost?

<details><summary>Answer</summary>

(32 × 4 + 16) / 32 = 4.5 bits. This is why real 4-bit files are bigger than "a quarter of 16 bits".

</details>

**If you are stuck:** If your paper answers differ, check the order: divide by the scale, round, then multiply by the scale. Rounding comes in the middle.

**Go further (optional):** [A Visual Guide to Quantization](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization) by Maarten Grootendorst, 40 min. Many clear drawings. The first half is enough.

---

## Day 2: Make three small files (1 h 45 min)

**Goal:** Turn your merged model into Q8_0, Q4_K_M and Q2_K files.

**Must do:** [Quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) in llama.cpp, 5 min. Look only at the tables of sizes. Keep it as a reference.

**What the names mean.** GGUF is a **file format**, like PDF. It is not a rounding method. The method is in the second part of the name. `Q4_K_M` means: about 4 bits, the "K" family that works in small groups, and the medium mix, where some sensitive parts get more bits.

**Do this:**

1. Install llama.cpp. Close the terminal and open it again afterwards.

   | System | Command |
   |---|---|
   | Linux | `curl -LsSf https://llama.app/install.sh \| sh` |
   | Mac | `brew install llama.cpp` |
   | Windows | `winget install llama.cpp` |

   We ran only the Linux line. The other two come from the [install page](https://github.com/ggml-org/llama.cpp/blob/master/docs/install.md). Check with `llama version`. If your system has `llama-server` and `llama-quantize` but no `llama`, use those names: `llama serve` is `llama-server`, and `llama quantize` is `llama-quantize`.

2. Get the converter, which is a Python program in the llama.cpp repo (about 250 MB). Put it **beside** your projects, not inside one. So go to your `ai-course` folder first. If your new terminal opened in `model-serving-bench`, `cd ..` takes you there. If it opened somewhere else, use `cd` to go there. Check with `pwd` that the path ends in `ai-course`. Then run:

   ```bash
   git clone --depth 1 https://github.com/ggml-org/llama.cpp
   ```

3. Convert the merged model to GGUF. Run this in `small-finetune`, because that project already has the libraries.

   ```bash
   cd small-finetune
   uv run python ../llama.cpp/convert_hf_to_gguf.py merged --outtype f16 --outfile ../model-serving-bench/models/f16.gguf
   ```

4. Go to `model-serving-bench` and make the three files.

   ```bash
   cd ../model-serving-bench
   llama quantize models/f16.gguf models/Q8_0.gguf Q8_0
   llama quantize models/f16.gguf models/Q4_K_M.gguf Q4_K_M
   llama quantize models/f16.gguf models/Q2_K.gguf Q2_K
   ```

5. Look at the sizes in your file manager, or with `ls -lh models`. Work out each one as a percentage of `f16`.

   We have not converted our own model. For comparison, these are the ready files from the Qwen team, made from the same base model:

   | File | MB | Share of the 16-bit file |
   |---|---|---|
   | 16-bit | 1266 | 100% |
   | Q8_0 | 676 | 53% |
   | Q4_K_M | 491 | 39% |
   | Q2_K | 415 | 33% |

   Yours may be smaller. The 16-bit file above is about 270 MB bigger than this model needs, because it stores one large table twice.

6. Add `models/` to `.gitignore`.

**If you cannot install anything:** [GGUF-my-repo](https://huggingface.co/spaces/ggml-org/gguf-my-repo) makes these files in the browser. It needs a Hugging Face login and the model that you published in Week 10. We opened the page but did not run it.

**Check it worked:** Four files, and `Q2_K` is the smallest.

**Check yourself:** Half of 16 bits is 8, and Q8_0 is about half the size. But Q4_K_M is not a quarter. Why?

<details><summary>Answer</summary>

It stores scales for its groups, and it keeps some parts in more bits. In a very small model those parts are a large share of the file.

</details>

**If you are stuck:** "Model architecture not supported" means that your copy of llama.cpp is old. "File not found: tokenizer" means that the tokenizer was not saved in `merged`.

---

## Day 3: Size, speed and score (1 h 45 min)

**Goal:** Fill in one table that shows what each file costs and what it can do.

**Must do:** No outside reading. The table is the work.

**Do this:**

1. Copy `llm.py`, `task.py`, `scores.py`, `compare.py` and `failures.py` from `small-finetune`. Then make one file of questions from your validation and test rows.

   ```bash
   uv run python -c "from task import *; write_rows('rows.jsonl', read_rows('../small-finetune/data/val.jsonl') + read_rows('../small-finetune/data/test.jsonl'))"
   ```

   You finished choosing the model last week, so the test rows may be used again here. We only compare copies of the same model. Do not call this a fresh test.

2. Save this as `bench.py`.

   ```python
   """bench.py: score and time the model that is being served right now."""
   import argparse
   import json
   import time
   from pathlib import Path
   from statistics import median

   from llm import chat, client
   from task import SHORT, read_answer, read_rows, write_rows, wrong_fields

   p = argparse.ArgumentParser()
   p.add_argument("file", type=Path)                 # the GGUF file that the server is using
   p.add_argument("--rows", default="rows.jsonl")
   a = p.parse_args()

   def timed(prompt):
       """Return the text, the wait for the first piece, and tokens a second after that."""
       start, first, text, tokens = time.time(), None, "", 0
       for piece in chat([{"role": "user", "content": prompt}], stream=True, temperature=0,
                         max_completion_tokens=100, stream_options={"include_usage": True}):
           if piece.choices and piece.choices[0].delta.content:
               first = first or time.time()
               text += piece.choices[0].delta.content
           if piece.usage:
               tokens = piece.usage.completion_tokens
       end = time.time()
       first = first or end
       return text, first - start, (tokens - 1) / max(end - first, 0.001)

   print("server:", client.base_url)                 # 8080 is llama.cpp, 11434 is Ollama
   timed("Say hi.")                                  # warm up: the first call is always slower
   answers, waits, speeds = [], [], []
   rows = read_rows(a.rows)
   for i, row in enumerate(rows):
       text, wait, speed = timed(f"{SHORT}\n\nMessage: {row['message']}")
       wrong = wrong_fields(read_answer(text), row["answer"])
       answers.append({"id": f"{row['group']}-{i}", "output": text, "passed": not wrong, "reason": ", ".join(wrong)})
       waits.append(wait)
       speeds.append(speed)
   write_rows(f"answers-{a.file.stem}.jsonl", answers)      # one line for each question

   passed = sum(r["passed"] for r in answers)
   line = {"name": a.file.stem, "mb": round(a.file.stat().st_size / 1e6), "passed": passed, "of": len(rows),
           "ttft_ms": round(1000 * median(waits)), "tokens_per_second": round(median(speeds), 1)}
   print(line)
   with open("results.jsonl", "a", encoding="utf-8") as f:
       f.write(json.dumps(line) + "\n")
   ```

   `stream=True` asks for the answer piece by piece, so we can time the first piece.

3. Write down your guess: which file will be the first to lose marks? We have not filled in this table ourselves, so we cannot give you the answer. Then start the server with the first file, in its own terminal.

   ```bash
   llama serve -m models/f16.gguf --port 8080 -c 4096 -np 1
   ```

   `-c` is the context length. `-np 1` means one request at a time. Always write `--port 8080`, because newer versions use another port when you leave it out.

4. Leave the server running. Open a second terminal in `model-serving-bench`, and point `llm.py` at the server.

   Mac or Linux:

   ```bash
   export LLM_BASE_URL="http://localhost:8080/v1"
   ```

   Windows (PowerShell):

   ```powershell
   $env:LLM_BASE_URL = "http://localhost:8080/v1"
   ```

   Then run the test in that same terminal.

   ```bash
   uv run python bench.py models/f16.gguf
   ```

   The first line it prints must be `server: http://localhost:8080/v1/`. The setting lasts only until you close the terminal. In every new terminal, set it again. Without it, `llm.py` talks to Ollama, and you get numbers for the wrong model with no error.

5. Stop the server with `Ctrl+C` in its own terminal. Repeat for `Q8_0`, `Q4_K_M` and `Q2_K`. Close other programs, and do not use the laptop during a test.
6. Fill in the table from `results.jsonl`.

   | File | MB | Right, of `__` | Margin | First token, ms | Tokens a second |
   |---|---|---|---|---|---|
   | f16 | `__` | `__` | `__` | `__` | `__` |
   | Q8_0 | `__` | `__` | `__` | `__` | `__` |
   | Q4_K_M | `__` | `__` | `__` | `__` | `__` |
   | Q2_K | `__` | `__` | `__` | `__` | `__` |

7. Compare each small file with `f16`, row by row. The margins in the table describe one score at a time. To compare two files on the same questions, count what was fixed and what broke, as in [Week 7](./WEEK-07.md).

   ```bash
   uv run python compare.py answers-f16.jsonl answers-Q2_K.jsonl
   ```

**Check it worked:** Four lines in `results.jsonl` and four `answers-...jsonl` files, all from the same questions on the same day.

**Check yourself:** Q4_K_M got one row fewer than Q8_0. Is it worse?

<details><summary>Answer</summary>

You cannot tell. One broken row can be chance. Run `compare.py` on the two files and look closer than the total. If 5 rows were fixed and 6 broke, the rounding did change the model, even though the totals are almost equal.

</details>

**If you are stuck:** If the first line shows port 11434, you are measuring Ollama, not your server. Set `LLM_BASE_URL` as in step 4, delete the wrong line from `results.jsonl`, and run it again. If all scores are 0, print one answer. If the server gives an error about `reasoning_effort`, set `LLM_EFFORT` to empty, as [TOOLS.md](../TOOLS.md#the-llmpy-helper) shows.

---

## Day 4: What the user feels (1 h 45 min)

**Goal:** Use your own server from an old project, and learn which part of the wait is which.

**Must do:** [How KV Cache Speeds Up LLMs](https://www.youtube.com/watch?v=o0gkdZBtwEg), video by IBM Technology, 11 min. It repeats the KV cache from Week 3, and you need it tomorrow.

**Two kinds of waiting.** In a restaurant, you wait for the first plate, and then for the rest of the food.

- **TTFT:** the server reads your whole prompt before the first word. A longer prompt means a longer wait.
- **Tokens a second:** how fast the words come after that. The length of the prompt matters much less here.

**Do this:**

1. Start the server in its own terminal, in the `model-serving-bench` folder, and leave it running.

   ```bash
   llama serve -m models/Q4_K_M.gguf --port 8080 -c 4096 -np 1
   ```

   Open `http://localhost:8080` in a browser. It has a small chat page. Send it one class message with the short prompt from `task.py`.
2. Open a second terminal and go to an old project, for example `answer-checker` from Week 4. Set the address, and then run the project.

   Mac or Linux:

   ```bash
   export LLM_BASE_URL="http://localhost:8080/v1"
   ```

   Windows (PowerShell):

   ```powershell
   $env:LLM_BASE_URL = "http://localhost:8080/v1"
   ```

   It now uses your model. Is the answer good? (Probably not. Your model knows one job.)
3. **An experiment.** Which part of the wait grows with the length of the prompt? Write a guess. Then save this as `length.py` in `model-serving-bench`.

   ```python
   """length.py: what grows when the prompt gets longer?"""
   import random
   import time

   from llm import chat, client

   print("server:", client.base_url)
   print("prompt tokens   first token, ms   tokens a second after that")
   for size in (50, 200, 400, 800):
       numbers = " ".join(str(random.randrange(100)) for _ in range(size))
       start, first, reply = time.time(), None, None
       for piece in chat([{"role": "user", "content": f"{numbers}\nWrite ten sentences about rain."}], stream=True,
                         max_completion_tokens=80, stream_options={"include_usage": True}):
           if piece.choices and piece.choices[0].delta.content:
               first = first or time.time()
           if piece.usage:
               reply = piece.usage
       speed = (reply.completion_tokens - 1) / (time.time() - first)
       print(f"{reply.prompt_tokens:13} {1000 * (first - start):17.0f} {speed:20.1f}")
   ```

   In the second terminal, go back to `model-serving-bench` and run it. If you opened a new terminal, set `LLM_BASE_URL` again first, as in step 2.

   ```bash
   uv run python length.py
   ```

   It prints the server's address, and then one line for each of four prompt lengths:

   | Prompt tokens | First token, ms | Tokens a second after that |
   |---|---|---|
   | `__` | `__` | `__` |
   | `__` | `__` | `__` |
   | `__` | `__` | `__` |
   | `__` | `__` | `__` |

4. Draw the first-token time against the prompt length. Is it close to a straight line? What is its slope, in milliseconds for each token?
5. **Use the slope.** Say that your `docs-rag` sends 1,500 tokens in each prompt. (Look at `tokens_in` in its `calls.db` for the real number.) How long would this server need before the first word?

**Check it worked:** You have a slope with a unit, and a prediction for 1,500 tokens.

**Check yourself:** A chat feels slow, but the words come quickly once they start. What do you change first?

<details><summary>Answer</summary>

Make the prompt shorter, or reuse a saved start of the prompt. A faster rounding method would mostly help the second part, which is fine already.

</details>

**If you are stuck:** If the address shows port 11434, you are measuring Ollama, not your server. Set `LLM_BASE_URL` again. If the times jump up and down, something else is using the processor. Close the browser, and run it again.

---

## Day 5: Eight users at once (1 h 45 min)

**Goal:** Measure what happens to waiting time when several people ask together.

**Must do:** [Continuous Batching](https://www.youtube.com/watch?v=X8CwAqYxH1E), video by DataMListic, 4 min. It shows why a server does not wait for a full group.

**The idea.** A slow canteen serves a table of eight, and waits until all eight have finished before the next group sits down. A better canteen gives a chair to the next person as soon as one is free. That is **continuous batching**. More people are fed in an hour, although each one may wait a little longer.

**p50 and p95.** Put all the waiting times in order. p50 is the middle one. p95 is a bad case that one user in twenty meets. An average can hide it.

**Do this:**

1. **On paper.** Ten waits in seconds: 2, 2, 3, 3, 3, 4, 4, 5, 6 and 20. Find the average, p50 and p95. The rule: with `n` sorted numbers, take number `0.95 × n`, rounded up.

   <details><summary>Answer</summary>

   The average is 5.2. p50 is the 5th number, 3. p95 is the 10th number, 20. The average describes nobody well.

   </details>

2. **Memory for many users.** Every user needs their own KV cache. For our small model, one token takes

   `24 layers × 2 heads × 64 numbers × 2 (key and value) × 2 bytes = 12,288 bytes`, or 12 KiB.

   - How much for one user with 4,096 tokens? For eight users?
   - A common 8B design (Llama 3 8B) needs 128 KiB for each token. How much for one user with 8,192 tokens?

   <details><summary>Answer</summary>

   About 50 MB, and about 400 MB. For the 8B design: about 1 GB for one user. So ten users with long chats can need more memory than the model itself.

   </details>

3. Save this as `load.py`.

   ```python
   """load.py: what happens when 1, 2, 4 and 8 people use the server at the same time?"""
   import random
   import time
   from concurrent.futures import ThreadPoolExecutor
   from math import ceil

   from llm import chat, client
   from task import SHORT, read_rows

   REQUESTS = 24
   rows = read_rows("rows.jsonl")

   def percentile(numbers, p):
       """Sort them, then take the value that p percent of them do not pass."""
       return sorted(numbers)[ceil(p / 100 * len(numbers)) - 1]

   def one_request(number):
       # A random number at the START makes each prompt new, so saved work cannot help.
       prompt = f"Ticket {random.randrange(10**9)}. {SHORT}\n\nMessage: {rows[number % len(rows)]['message']}"
       start = time.time()
       reply = chat([{"role": "user", "content": prompt}], temperature=0, max_completion_tokens=60)
       return time.time() - start, reply.usage.completion_tokens

   print("server:", client.base_url)
   print("users   p50 s   p95 s   tokens a second, all users together")
   for users in (1, 2, 4, 8):
       start = time.time()
       with ThreadPoolExecutor(users) as pool:       # `users` requests are in the air at any moment
           done = list(pool.map(one_request, range(REQUESTS)))
       total = time.time() - start
       times = [seconds for seconds, _ in done]
       print(f"{users:5} {percentile(times, 50):7.2f} {percentile(times, 95):7.2f} {sum(t for _, t in done) / total:10.0f}")
   ```

4. Stop any server that is still running. Then start it again, with room for eight.

   ```bash
   llama serve -m models/Q4_K_M.gguf --port 8080 -c 8192 -np 8
   ```

   Leave it running. Open a second terminal in `model-serving-bench`, and set the address again.

   Mac or Linux:

   ```bash
   export LLM_BASE_URL="http://localhost:8080/v1"
   ```

   Windows (PowerShell):

   ```powershell
   $env:LLM_BASE_URL = "http://localhost:8080/v1"
   ```

   Then run the test in that same terminal.

   ```bash
   uv run python load.py
   ```

   It prints the server's address, and then this table. Fill it in:

   | Users | p50, s | p95, s | Tokens a second, all users |
   |---|---|---|---|
   | 1 | `__` | `__` | `__` |
   | 2 | `__` | `__` | `__` |
   | 4 | `__` | `__` | `__` |
   | 8 | `__` | `__` | `__` |

5. Draw two lines against the number of users: p95, and total tokens a second. Mark the point after which more users only make everybody slower.

**A trap in speed tests.** Servers remember the start of earlier prompts (the prefix cache). If you send the same prompt twice, the second one looks wonderfully fast. That is why `load.py` puts a random number at the start of each prompt.

**Check it worked:** You can say, "with 8 users, one in twenty waits longer than __ seconds".

**Check yourself:** With 24 requests, how many waits lie above p95?

<details><summary>Answer</summary>

One. `0.95 × 24 = 22.8`, so p95 is the 23rd of 24. One slow request can move it. For a serious number, use hundreds of requests.

</details>

**If you are stuck:** If the address shows port 11434, you are measuring Ollama, not your server. Set `LLM_BASE_URL` as in step 4. If a request fails with a message about context size, each user has too little space. Raise `-c`, or lower `-np`.

---

## Day 6: Your own server or an API? (1 h 45 min)

**Goal:** Do the cost sum, and learn two safety rules for servers.

**Must do:** No outside reading. It is a day of sums.

**Do this:**

1. **A server that is always on.** Say that a rented GPU costs $0.50 an hour. (An example. Look up today's price on the pages in [TOOLS.md](../TOOLS.md#which-hardware-path-am-i-on).) What does it cost for 30 days?
2. **An API.** One question uses 1,000 tokens in and 300 out. The price is $0.10 for a million tokens in, and $0.50 for a million out. (See [Models](../TOOLS.md#models).) What does one question cost?
3. **Where do they meet?** How many questions a day make the two equal?

   <details><summary>Answer</summary>

   Server: 0.50 × 24 × 30 = $360. One question: $0.0001 + $0.00015 = $0.00025. So $360 pays for 1,440,000 questions a month, or 48,000 a day. Below that, the API costs less, if its cheap model is good enough for your task.

   </details>

4. **What the sum leaves out.** Write one line about each: your time to look after the server, a second machine for when the first one breaks, whether 48,000 questions a day even fit on that GPU, and data that may not leave your building.
5. Fill in this table for your `small-finetune` task.

   | | Laptop with llama.cpp | Rented GPU | Hosted API |
   |---|---|---|---|
   | Cost at 100 questions a day | `__` | `__` | `__` |
   | Cost at 100,000 a day | `__` | `__` | `__` |
   | Who can see the data? | `__` | `__` | `__` |
   | Who repairs it at night? | `__` | `__` | `__` |

**Two safety rules**

1. **Do not open the port to the internet.** `llama serve` has no password by default. `localhost` means that only your computer can reach it. Never start it with `--host 0.0.0.0` on a rented machine without protection. Strangers scan for open model servers.
2. **If others must reach it,** use a private connection (such as an SSH tunnel), set `--api-key`, and set limits. In Week 12 you build the door that does the limiting.

**Check it worked:** You have a number of questions a day where you would change your choice, and the prices you used, with a date.

**Check yourself:** Your app has 20 users a day, and a friend says, "Rent a GPU, it is professional." What do you answer?

<details><summary>Answer</summary>

With 20 users the GPU sits idle nearly all day and you still pay for it. A laptop or a cheap API is enough. Move when a measurement tells you to.

</details>

**If you are stuck:** Work out the price of 1,000 questions first. Small numbers with many zeros lead to mistakes.

---

## Day 7: The report (1 h 30 min)

**Goal:** Recommend one file for one laptop, with evidence.

**Must do:** No new reading. Finish and write.

**Do this:**

1. Write `README.md` with these headings: the question · the machine (processor, memory, system) · the model · the table from Day 3 · the load test from Day 5 · my recommendation · when I would choose differently · what I did not test.
2. Your recommendation needs a reason in one sentence. For example: "On my laptop I would use __, because it is __% of the size and I could not measure a difference in score with __ questions."
3. Look at five rows where `Q2_K` failed and `f16` passed. `compare.py answers-f16.jsonl answers-Q2_K.jsonl` lists them as "broken rows". Then `failures.py rows.jsonl answers-Q2_K.jsonl` shows what the model said in each one. What kind of mistakes are they?
4. Commit, and push to a new GitHub repo called `model-serving-bench`. Check that no `.gguf` file is in it.
5. Close this page and write five sentences from memory: how rounding works, what a scale is, what TTFT is, why p95 matters, and what is still unclear.

**Check it worked:** A friend with the same laptop could repeat your test from the README.

---

## The build: `model-serving-bench`

**Basic version** (Core)

- Four GGUF files of one model, made by you (or downloaded).
- One table: size, score with margin, first-token time, tokens a second.
- One load test with 1, 2, 4 and 8 users, with p50 and p95.
- One cost sum with dated prices.
- One recommendation.

```text
model-serving-bench/
  rounding.py
  bench.py
  length.py
  load.py
  llm.py
  task.py
  rows.jsonl
  README.md
```

There are also `scores.py`, `compare.py` and `failures.py`, copied from `small-finetune`, and the result files.

**What we ran, and what we did not.** `rounding.py` ran as shown. The Linux install ran. We tested `bench.py`, `length.py` and `load.py` only against a small pretend server, to see that the code works. We have **not** converted a model, made the three files, or measured real speed. That is why the tables are empty. If a step fails, [open an issue](../CONTRIBUTING.md).

**Stretch version** (Go further)

- **Serve it with vLLM on a GPU.** vLLM is made for many users at once. It needs Linux, so use Path C, or Colab on Path B. We have not run this part. Follow the [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/).

  ```bash
  uv pip install vllm --torch-backend=auto
  vllm serve your-name/class-message-to-json --port 8000 --dtype half
  ```

  `--dtype half` means 16-bit numbers, which an older GPU such as the T4 can handle. On Colab, versions matter: [this post from July 2026](https://datawookie.dev/blog/2026-07-31-running-llms-google-colab/) had to use `vllm==0.19.0` to avoid an error. Set `LLM_BASE_URL` to `http://localhost:8000/v1`, and set `LLM_MODEL` to the name after `vllm serve`, because vLLM refuses a model name that it does not know. Then run `load.py` with 1, 4, 16 and 64 users, and compare the shape of the curves with your laptop.
- **Other rounding methods.** AWQ and GPTQ are methods made for GPUs. Today they are run through [LLM Compressor](https://github.com/vllm-project/llm-compressor). vLLM reads the method from the model's own files, so you do not add a `--quantization` flag.
- **Speculative decoding.** A quick guesser proposes several tokens, and the big model checks them together. Watch [this explanation](https://www.youtube.com/watch?v=VkWlLSTdHs8) (IBM Technology, 10 min). Then try the [n-gram version in vLLM](https://docs.vllm.ai/en/latest/features/speculative_decoding/), which guesses by looking for repeated text in the prompt. Our JSON copies words from the message. Do you expect it to help?
- **A second GPU server.** Run the same `load.py` against [SGLang](https://docs.sglang.io/). Compare only on the same machine, model and prompts.
- **Read one paper.** [PagedAttention](https://arxiv.org/abs/2309.06180), the paper behind vLLM (2023), sections 1 to 4. The authors measured older servers and found that only 20% to 38% of the KV cache memory held useful data. How does cutting memory into pages help?

## You are done when

- [ ] You can round four weights to 4 bits on paper and undo it.
- [ ] You have four files of the same model, and know the size of each.
- [ ] The table shows size, speed and score on the same questions.
- [ ] An older project worked with your server after changing one setting.
- [ ] You have p50 and p95 for 1, 2, 4 and 8 users.
- [ ] Your cost sum shows where an API stops being cheaper.
- [ ] The README recommends one file, and says what was not tested.

## Common mistakes

1. **Comparing files on different questions or days.** Change one thing: the file.
2. **Testing speed with the same prompt again and again.** The prefix cache makes the server look faster than it is.
3. **Reporting only the average wait.** Show p95 as well.
4. **Rounding a file that is rounded already.** Always start from `f16`. Two roundings add two errors.
5. **Trusting a speed number from a blog.** It was measured on another machine, with other prompts. Measure yours.

---

Checked: December 2026. Next check due: June 2027.

← [Week 10: Fine-Tuning 2: Improve and Publish](./WEEK-10.md) · [All weeks](../README.md) · [Week 12: Reliability, Cost and Safety](./WEEK-12.md) →
