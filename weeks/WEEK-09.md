# Week 9: Fine-Tuning 1: Data and a First LoRA

> Month 3: Your Own Model, Run Well · about 12 hours · Build: `small-finetune` v0.1

## In plain words

A new shop assistant can read and write, but does not know how *your* shop fills in its forms. You do not send them back to school. You show them two hundred filled forms. Fine-tuning does this to a model: a little more training, on your own examples, for one narrow job. The job this week is to turn a messy class message into three clean fields. Most of the work is not training. It is making good examples.

## What you will learn

- Decide whether a problem needs fine-tuning at all.
- Explain LoRA with two small matrices.
- Write training examples by hand, and grow them with a local model.
- Split data so that the test is fair.
- Train a small model on your own laptop.
- Compare before and after without fooling yourself.

## Why it matters

Many people fine-tune too early, on data they never read, and then believe a score that was never fair. This week gives you the habits that prevent it: try a prompt first, read your data, and keep the test away from the training. These habits matter with every model, whatever its size.

## Before you start

- **What you need to know:** the training loop and matrices from [Week 2](./WEEK-02.md), prompts and JSON from [Week 4](./WEEK-04.md), and scores with a margin from [Week 7](./WEEK-07.md).
- **What to install:** see Day 1. PyTorch is a few hundred MB, and the model is about 1 GB. Keep 5 GB of disk space free.
- **Cost:** 0. No account and no API key.
- **Hardware:** Path A, laptop only. Keep about 4 GB of memory free while you train (our estimate, not a measurement). Path B, a free Colab GPU, is optional. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| Fine-tuning | More training on your own examples. |
| LoRA | Train two small matrices beside the frozen model instead of all its weights. |
| Adapter | The small file LoRA training produces. |
| Epoch | One pass through all training examples. |
| Learning rate | How big each training step is. |
| Validation set | Examples used to choose between versions. |
| Data leakage | Test answers, or near copies, hiding in the training data. |
| Synthetic data | Examples written by a model. |
| Dataset card | A page that says where data came from and its limits. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: Should you fine-tune at all? (1 h 45 min)

**Goal:** Try a good prompt first, and write down its score.

**Must do:** [RAG vs Fine-Tuning vs Prompt Engineering](https://www.youtube.com/watch?v=zYGDpG-pTho), video by IBM Technology, 13 min. It compares the three ways to improve a model's answers.

**Ask these questions in order.** Stop at the first "yes".

| What is wrong? | Do this |
|---|---|
| My instructions are vague, or have no examples | Write a better prompt ([Week 4](./WEEK-04.md)) |
| The model does not know my facts, or they change | Give it the documents: RAG ([Week 5](./WEEK-05.md)) |
| The answer has the wrong shape | Use a schema with `parse()` ([Week 4](./WEEK-04.md)) |
| A stronger model with the same prompt does it well, and I can use that model | Use the stronger model |
| The model must be small, and it still gets one narrow, stable job wrong | **Fine-tuning may help** |

A short way to remember it: fine-tuning teaches *how* to answer. It is a poor way to teach *facts*.

**Our job.** Message in, JSON out. A missing value is `null`.

```text
dont forget!! submit the lab report, its for physics, Friday is the last day
{"subject": "Physics", "task": "submit the lab report", "due": "Friday"}
```

**Do this:**

1. Make the project. First go up to your `ai-course` folder with `cd ..`, and check with `pwd` that the path ends in `ai-course`. Then run:

   ```bash
   uv init --no-package --python 3.12 small-finetune
   cd small-finetune
   mkdir data
   mkdir evals
   ```

2. **Linux only:** add the `pytorch-cpu` lines to `pyproject.toml`, as on [Week 1](./WEEK-01.md), Day 1.
3. Install the libraries.

   ```bash
   uv add torch transformers trl peft datasets openai
   ```

4. Copy `llm.py` from your last project. Then save this as `task.py`. It holds the job in one place: two prompts, how to read an answer, and how to mark it.

   ```python
   """task.py: the task in one place. Every other file imports from here."""
   import json
   import re

   SUBJECTS = {   # the name we want -> how the words that people type begin
       "Maths": ["math"], "Physics": ["phy"], "Chemistry": ["chem"], "Biology": ["bio"],
       "English": ["english"], "Computer Science": ["computer", "cs"],
   }
   SHORT = "Turn the message into JSON with the keys subject, task and due. Use null for a missing value."
   GOOD = """Turn the message into JSON with the keys subject, task and due.
   Rules:
   - subject is one of: Maths, Physics, Chemistry, Biology, English, Computer Science. If no subject is named, use null.
   - task is what the student must do. Copy the words from the message.
   - due is the day or time. Copy the words from the message. If there is none, use null.
   - Reply with the JSON only.

   Message: yo finish the map work for Monday
   {"subject": null, "task": "finish the map work", "due": "Monday"}
   Message: chem people, clean the beakers
   {"subject": "Chemistry", "task": "clean the beakers", "due": null}"""

   def read_rows(path):
       with open(path, encoding="utf-8") as f:
           return [json.loads(line) for line in f if line.strip()]

   def write_rows(path, rows):
       with open(path, "w", encoding="utf-8") as f:
           for row in rows:
               f.write(json.dumps(row, ensure_ascii=False) + "\n")

   def read_answer(text):
       """Take the JSON out of the model's reply, with or without a code fence around it."""
       found = re.search(r"\{.*?\}", text, re.DOTALL)
       try:
           return json.loads(found.group()) if found else None
       except json.JSONDecodeError:
           return None

   def tidy(value):
       return str(value).strip(" .!?").lower() if value else None

   def wrong_fields(got, want):
       """List the fields that do not match. An empty list means the row passed."""
       if got is None:
           return ["not JSON"]
       return [key for key in want if tidy(got.get(key)) != tidy(want[key])]

   def split_of(group):
       """s01 to s08 train, s09 validation, s10 test, and so on in every ten."""
       last_digit = int(group[-1])
       return {9: "val", 0: "test"}.get(last_digit, "train")

   def problems(row):
       """The label must be true for the message. Check it with code, not by trust."""
       message, answer = row["message"].lower(), row["answer"]
       named = [name for name, words in SUBJECTS.items() if any(re.search(r"\b" + w, message) for w in words)]
       found = []
       if answer["task"].lower() not in message:
           found.append("task is not in the message")
       if answer["due"] and answer["due"].lower() not in message:
           found.append("due is not in the message")
       if named != ([answer["subject"]] if answer["subject"] else []):
           found.append(f"subject does not match, the message names {named}")
       return found
   ```

   `re` is Python's tool for text patterns. `\{.*?\}` means "from the first `{` to the next `}`". `\b` means "at the start of a word".

5. Save these ten lines as `data/seeds.txt`. The order is subject, task, due, message. Nothing between two bars means `null`.

   ```text
   Maths|finish exercise 4|Monday|hey sir said finish exercise 4 by Monday for maths ok??
   Physics|submit the lab report|Friday|dont forget!! submit the lab report, its for physics, Friday is the last day
   Chemistry|draw the periodic table||can someone share notes, we have to draw the periodic table for chem
   English|learn the poem|tomorrow|omg english maam wants us to learn the poem by tomorrow
   Biology|label the heart diagram|12 January|bio: label the heart diagram, 12 January
   |bring the graph paper|Wednesday|everyone pls bring the graph paper on Wednesday
   Computer Science|write the login program|next Friday|CS practical = write the login program, due next Friday, no extension she said
   Maths|solve last year's paper||has anyone started? maths sir told to solve last year's paper
   Physics|revise chapter 7|Thursday|test on Thursday so revise chapter 7 (phy)
   Chemistry|complete the titration table|tonight|guys chemistry titration table... complete the titration table tonight or he will not sign the file
   ```

6. Save this as `seeds.py`, and run `uv run python seeds.py`. It turns the lines into JSON, and checks that each label is really in its message.

   ```python
   """seeds.py: turn data/seeds.txt into JSON rows, and check every one."""
   from task import problems, write_rows

   def read_seeds(path, letter="s"):
       """Read lines of the form subject|task|due|message."""
       rows = []
       with open(path, encoding="utf-8") as f:
           for number, line in enumerate(f, start=1):
               subject, task, due, message = line.strip().split("|")
               rows.append({"group": f"{letter}{number:02}", "message": message,
                            "answer": {"subject": subject or None, "task": task, "due": due or None}})
       for row in rows:
           for problem in problems(row):
               print(row["group"], problem)
       return rows

   if __name__ == "__main__":                       # runs only when you start this file yourself
       seeds = read_seeds("data/seeds.txt")
       write_rows("data/seeds.jsonl", seeds)
       print(len(seeds), "rows in data/seeds.jsonl")
   ```

7. Save this as `score.py`. `argparse` reads the options you type after the file name. `torch.no_grad()` tells PyTorch that we are not training, which saves memory.

   ```python
   """score.py: let a model do the task on a file of rows, and count the exact matches."""
   import argparse
   import time

   import torch
   from transformers import AutoModelForCausalLM, AutoTokenizer

   from task import GOOD, SHORT, read_answer, read_rows, write_rows, wrong_fields

   p = argparse.ArgumentParser()
   p.add_argument("rows")                                   # for example data/val.jsonl
   p.add_argument("--name", required=True)                  # name of the results file
   p.add_argument("--model", default="Qwen/Qwen2.5-Coder-0.5B-Instruct")
   p.add_argument("--adapter")                              # folder made by train.py
   p.add_argument("--prompt", choices=["short", "good"], default="short")
   a = p.parse_args()

   device = "cuda" if torch.cuda.is_available() else "cpu"
   tok = AutoTokenizer.from_pretrained(a.model)
   model = AutoModelForCausalLM.from_pretrained(a.model, dtype=torch.float16 if device == "cuda" else torch.float32)
   if a.adapter:
       from peft import PeftModel
       model = PeftModel.from_pretrained(model, a.adapter)
   model.to(device).eval()
   system = GOOD if a.prompt == "good" else SHORT

   results = []
   for i, row in enumerate(read_rows(a.rows)):
       messages = [{"role": "user", "content": f"{system}\n\nMessage: {row['message']}"}]
       x = tok.apply_chat_template(messages, add_generation_prompt=True, return_tensors="pt", return_dict=True).to(device)
       start, n_in = time.time(), x["input_ids"].shape[1]
       with torch.no_grad():
           out = model.generate(**x, max_new_tokens=100, do_sample=False)[0][n_in:]
       text = tok.decode(out, skip_special_tokens=True)
       wrong = wrong_fields(read_answer(text), row["answer"])
       results.append({"id": f"{row['group']}-{i}", "output": text, "passed": not wrong, "reason": ", ".join(wrong),
                       "seconds": round(time.time() - start, 2), "tokens_in": n_in, "tokens_out": len(out)})

   write_rows(f"evals/{a.name}.jsonl", results)
   passed = sum(r["passed"] for r in results)
   print(f"{a.name}: {passed} of {len(results)} rows fully right")
   for field in ["not JSON", "subject", "task", "due"]:
       print(f"  wrong {field}: {sum(field in r['reason'] for r in results)}")
   ```

8. Run it twice: with a short prompt, and with a careful prompt that has rules and two examples.

   ```bash
   uv run python score.py data/seeds.jsonl --name first10-short --prompt short
   uv run python score.py data/seeds.jsonl --name first10-good --prompt good
   ```

   The model is `Qwen/Qwen2.5-Coder-0.5B-Instruct`. It is from 2024 and very small. We use it because its design is plain and it can be trained on a laptop.

**Check it worked:** You have two scores. Ours were 1 of 10 with the short prompt and 4 of 10 with the good one. Yours should be close.

**Check yourself:** The careful prompt was better. What does it cost you on every call?

<details><summary>Answer</summary>

Tokens and time. In our run the careful prompt used about 195 tokens for each message, and the short one about 65. A fine-tuned model can use the short prompt.

</details>

**If you are stuck:** The first run downloads about 1 GB and looks frozen for a while. If the program is "Killed", close your browser and try again.

---

## Day 2: LoRA with two small matrices (1 h 45 min)

**Goal:** Understand why LoRA makes training small enough for a laptop.

**Must do:** [LoRA & QLoRA Fine-tuning Explained In-Depth](https://www.youtube.com/watch?v=t1caDsMzWBk), video by Mark Hennings, 15 min. It draws the small matrices beside the big one. You need the QLoRA part next week.

**The idea.** You have a printed textbook and want to correct it. You do not print a new book. You write on thin transparent sheets and lay them over the pages. The book stays the same. The sheets are the adapter.

**The maths.** Call one weight matrix in the model `W`. Training wants to change it by some matrix `ΔW`. LoRA says: do not store `ΔW`. Store two thin matrices, and multiply them when needed: `ΔW = B × A`.

**Do this:**

1. **On paper.** `W` is 1000 × 1000. `B` is 1000 × 16, and `A` is 16 × 1000.
   - How many numbers are in `ΔW`?
   - How many are in `B` and `A` together?
   - What percentage is that?

   <details><summary>Answer</summary>

   1,000,000 and 32,000. That is 3.2%. The size of `B × A` is (1000 × 16)(16 × 1000) = 1000 × 1000, so it fits on top of `W`.

   </details>

   The number 16 is called the **rank**, written `r`. A bigger rank can hold a more complex change, and costs more memory.

2. **In code.** Save this as `lora_idea.py`, and run it.

   ```python
   """lora_idea.py: a big matrix, two thin ones, and what they add up to."""
   import numpy as np

   rng = np.random.default_rng(0)
   W = rng.normal(size=(1000, 1000))         # the frozen weights
   A = rng.normal(size=(16, 1000))           # starts random
   B = np.zeros((1000, 16))                  # starts as zeros

   print("numbers in W:      ", W.size)
   print("numbers in B and A:", B.size + A.size, f"= {100 * (B.size + A.size) / W.size:.1f}%")

   x = rng.normal(size=1000)                 # some input
   print("same answer before training:", np.allclose(W @ x, (W + B @ A) @ x))

   B += 0.01                                 # pretend that training changed B
   print("same answer after training: ", np.allclose(W @ x, (W + B @ A) @ x))
   print("two ways to add the change: ", np.allclose((W + B @ A) @ x, W @ x + B @ (A @ x)))
   ```

3. Read the output beside the code.

   ```text
   numbers in W:       1000000
   numbers in B and A: 32000 = 3.2%
   same answer before training: True
   same answer after training:  False
   two ways to add the change:  True
   ```

   `B` starts as zeros. So on day one the adapter changes nothing, and training begins from the model exactly as it was.

4. **Four settings you will use.** Copy this table into your notes, and add one more everyday comparison to each row.

   | Setting | Meaning | Like |
   |---|---|---|
   | loss | how wrong the model is | marks lost in a test |
   | epoch | one pass through all examples | reading your notes once |
   | learning rate | the size of each correction | turning a tap a little or a lot |
   | batch size | examples read before one correction | questions marked before feedback |

5. Sketch two curves on one pair of axes: training loss that keeps falling, and validation loss that falls and then rises. Mark where overfitting begins.

**Check it worked:** Without looking, you can write the sizes of `B` and `A` for a 500 × 800 matrix with rank 8, and say how many numbers they hold. (500 × 8 and 8 × 800: 10,400, against 400,000.)

**Check yourself:** Why is the rank much smaller than 1000?

<details><summary>Answer</summary>

With rank 1000, `B` and `A` would hold 2,000,000 numbers, more than `W` itself. LoRA helps only if a small change is enough. For one narrow job, it often is.

</details>

**If you are stuck:** If the sizes confuse you, multiply a 3 × 1 matrix by a 1 × 3 matrix on paper. Six numbers make a grid of nine. LoRA uses this at a larger size.

**Go further (optional):** [LoRA](https://arxiv.org/abs/2106.09685), the 2021 paper. Read the first four pages, up to "Our Method".

---

## Day 3: Write 50 examples by hand (1 h 45 min)

**Goal:** Write 40 more messages, each with a correct answer.

**Must do:** [Datasets Guide](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/datasets-guide) by Unsloth, 10 min. Read the sections on what a dataset is and how much data you need. It gives 100 rows as the smallest useful size, and says that more than 1,000 is better.

**Why by hand?** You find out what your job really is. Is "chem" a subject? Is "after school" a due time? If you cannot decide, a model cannot learn it. Write each decision down as a rule.

**Privacy rule:** invent every message. Do not copy a real class group. Your classmates did not agree to be training data, and you will publish this.

**Do this:**

1. Open `data/seeds.txt` and add 40 lines, for 50 in total. Copy the task and the due time **letter for letter** from the message. The checker needs this.
2. Make them really different. The pattern of the sentence matters more than its words. Use this list, about four of each:

   | Pattern | Example |
   |---|---|
   | plain order | `library notice - return the library books this week` |
   | question | `Can your parents sign the consent letter? ...` |
   | no due time | `can someone share notes, we have to draw the periodic table for chem` |
   | no subject | `everyone pls bring the graph paper on Wednesday` |
   | due time first | `Monday english period we are doing Macbeth so read act two` |
   | answer to somebody | `q: which sums? a: do questions 1 to 12. maths. wednesday. bye` |
   | extra talk around it | `sir is angry, submit the graph sheet by 3 pm, maths, room 12` |
   | formal notice | `Parents and students: please pay the bus fee on or before 10 January.` |
   | spelling mistakes, short forms | your own |
   | how your friends write | your own |

3. Run `uv run python seeds.py` after every ten lines. Fix each problem it prints.
4. Write three rules in `README.md`. Ours: "The due time is copied from the message. The subject gets its full name. If two tasks are in one message, do not use it."

**Check it worked:** `seeds.py` prints `50 rows in data/seeds.jsonl` and no problems.

**Check yourself:** Forty of your fifty messages begin with "Hey, sir said". What will the model learn?

<details><summary>Answer</summary>

That a message begins with "Hey, sir said". It will do well on those and badly on others. Variety teaches more than quantity.

</details>

**If you are stuck:** "not enough values to unpack" means that a line does not have exactly three bars.

**Go further (optional):** [Curating LLM data](https://hamel.dev/notes/llm/finetuning/data_cleaning.html) by Hamel Husain, 10 min. An engineer explains why he builds small tools to look at his data.

---

## Day 4: Grow the data with a local teacher (1 h 45 min)

**Goal:** Turn 50 examples into about 300, and find out how many of the new ones are bad.

**Must do:** No outside reading. Read the box below, and then thirty rows.

**The idea.** We choose the answer first, and then ask a bigger model, the *teacher*, to write a message that fits it. So we already know the label. Then code checks that the label is really in the message.

> **Before you generate data with any model, check three things**
>
> 1. **Its rules on training.** OpenAI's terms say that you may not use its output to [develop models that compete with OpenAI](https://openai.com/policies/row-terms-of-use/). The [Claude API terms](https://www.anthropic.com/legal/commercial-terms) also forbid using the service to train competing models. We cannot tell you whether a small hobby model counts. An open model avoids the question: `qwen3.5:2b` has the Apache 2.0 licence.
> 2. **Its age rule.** See [accounts and age](../TOOLS.md#accounts-age-and-money).
> 3. **What you send.** Never send real people's messages.

**Do this:**

1. Save this as `make_data.py`.

   ```python
   """make_data.py: grow the hand-written seeds with a local teacher model."""
   import random

   from llm import ask
   from task import problems, read_rows, split_of, write_rows

   COPIES = {"train": 5, "val": 10, "test": 10}      # new messages for each seed
   random.seed(1)
   seeds = read_rows("data/seeds.jsonl")

   def pick(key, split):
       """Take a value from a random seed that is in the same split."""
       return random.choice([s["answer"][key] for s in seeds if split_of(s["group"]) == split])

   rows, seen = list(seeds), {s["message"].lower() for s in seeds}
   for seed in seeds:
       made, split = 0, split_of(seed["group"])
       for attempt in range(COPIES[split] * 3):
           if made == COPIES[split]:
               break
           answer = {key: pick(key, split) for key in ("subject", "task", "due")}
           subject = f'- the school subject {answer["subject"]}' if answer["subject"] else "- no school subject"
           due = f'- the words "{answer["due"]}"' if answer["due"] else "- no day, date or time"
           message = ask(
               f'Here is a chat message from a student:\n{seed["message"]}\n\n'
               f'Write one new message in the same style and the same sentence pattern. It must have:\n'
               f'- the words "{answer["task"]}"\n{due}\n{subject}\nReply with the new message only.',
               temperature=1.0, max_completion_tokens=120).strip().strip('"')
           row = {"group": seed["group"], "message": message, "answer": answer}
           if message.lower() in seen or problems(row):
               continue                        # a repeat, or the label is not true: throw it away
           seen.add(message.lower())
           rows.append(row)
           made += 1
       print(seed["group"], made, "new rows", flush=True)
   write_rows("data/all.jsonl", rows)
   print(len(rows), "rows in data/all.jsonl")
   ```

   Look at `pick`. It takes a task only from seeds in the same part of the data. Day 5 explains why.

2. Check that Ollama is running: `http://localhost:11434` in a browser should say so. If it does not, open the Ollama app, or on Linux run `sudo systemctl start ollama`. Then run `uv run python make_data.py`. Ours took about 12 minutes, with the same model in llama.cpp instead of Ollama. Yours may be slower. Do step 3 while it runs.
3. The last digit of a group decides where it goes: `s09`, `s19` and so on are for validation, `s10`, `s20` and so on are for the test, and the rest are for training. Write in your README how many groups each part has. (40, 5 and 5.)
4. When it has finished, print 30 random rows and read each one aloud.

   ```bash
   uv run python -c "import random; from task import read_rows; [print(r['message'], '\n   ', r['answer']) for r in random.sample(read_rows('data/all.jsonl'), 30)]"
   ```

5. Count the rows that you would not accept, and write the reason beside each. Do **not** fix the training rows yet. You will meet these mistakes again in Week 10.

**Our result.** We got 307 rows: our 50 by hand, and 257 from the teacher in two runs. Many passed the check in the code and were still bad. Real examples from our run:

| Message from the teacher | Label | What is wrong |
|---|---|---|
| `Wednesday we have a discussion, so come read the salt analysis chapter` | due: `null` | it names a day |
| `physics is super fun today, upload the project file and catch up on 5 pm homework.` | due: `5 pm` | the time belongs to something else |
| `Write one new message in the same style and the same sentence pattern. It must have: ...` | a normal label | the teacher copied our instructions |

**Check it worked:** `data/all.jsonl` has between 250 and 350 rows, and you have a number: "__ of 30 were bad".

**Check yourself:** Code said that every row was fine. Why were some still bad?

<details><summary>Answer</summary>

The code checks that the words are *there*. It cannot check that they *mean* the right thing. This is "valid is not the same as true" from Week 4 again.

</details>

**If you are stuck:** "Connection refused" means that Ollama is not running. If many groups make 0 new rows, print `message` and `problems(row)` for one seed, and look.

---

## Day 5: Split fairly, then take the first score (1 h 45 min)

**Goal:** Make three separate files, clean the two that measure you, and score the model before training.

**Must do:** No outside reading. Read the true story below.

**A true story about a perfect score.** While we planned this week, we made 280 rows from six sentence templates and split them by chance. Before training, the model scored 0 of 40. After five minutes of training it scored 40 of 40. **Both numbers were false.**

- **The 0 was too low.** The model's JSON was inside a code fence (three backticks), and our marking program failed every one.
- **The 40 was too high.** The test used the same six templates as the training. The model had seen every sentence pattern before. That is data leakage.

It is like an exam made of last week's homework with new numbers. So we split by **sentence pattern**, not by row: all messages that grew from one seed stay together. We also let validation and test tasks come only from their own seeds.

**Do this:**

1. Save this as `split.py`, and run it.

   ```python
   """split.py: put each group of rows in one file only."""
   from task import read_rows, split_of, write_rows

   rows = read_rows("data/all.jsonl")
   for name in ("train", "val", "test"):
       part = [r for r in rows if split_of(r["group"]) == name]
       write_rows(f"data/{name}.jsonl", part)
       print(name, len(part), "rows from", len({r["group"] for r in part}), "groups")

   train, val = read_rows("data/train.jsonl"), read_rows("data/val.jsonl")
   assert not {r["group"] for r in train} & {r["group"] for r in val}, "A group is in two files"
   tasks = {r["answer"]["task"] for r in train}
   print("validation rows whose task text is also in train:", sum(r["answer"]["task"] in tasks for r in val))
   ```

2. **Read every row in `data/val.jsonl` and `data/test.jsonl`.** These are your ruler, so they must be right. Correct a wrong label. Delete a row with two tasks or two times. Do not change the training file.

   This is slow, and it is the best hour of the week. In our run, 98 of these rows had passed the code check. We corrected 8 and deleted 30. Our final files have 209 rows for training, 35 for validation and 33 for the test.

3. Check your edits. No output except the count means that the labels are still in the messages.

   ```bash
   uv run python -c "from task import *; [print(r, problems(r)) for f in ('val', 'test') for r in read_rows(f'data/{f}.jsonl') if problems(r)]"
   ```

4. Score the untrained model on validation, with both prompts. The short prompt took about 9 minutes on our laptop, and got **1 of 35** rows right. We did not finish the run with the good prompt. Write your README while the two runs work.

   ```bash
   uv run python score.py data/val.jsonl --name base-short.val --prompt short
   uv run python score.py data/val.jsonl --name base-good.val --prompt good
   ```

5. **Close the test file.** Do not open it, and do not score on it, until the last day of Week 10.

**Check it worked:** Three files, no group in two files, and two scores with their margins. Use the formula from Week 7: `2 * sqrt(p * (1 - p) / n)`.

**This margin is probably too small here.** The formula expects rows that have nothing to do with each other. Your 35 or so rows grew from only 5 seeds, and rows from one seed are alike. Think of a survey that asks 7 people in each of 5 families. That is less than asking 35 strangers, because a family often agrees. So on Day 7 you will also count in how many of the 5 groups the new version did better.

**Check yourself:** You train three versions and keep the one with the best validation score. Why do you still need a test set?

<details><summary>Answer</summary>

You chose the winner *because* it did well on validation, so part of that score is luck. The test set was not used for any choice, so it gives a fairer number.

</details>

**If you are stuck:** `split.py` writes the files again each time, and your corrections are lost. Copy `data/val.jsonl` and `data/test.jsonl` before you run it a second time.

---

## Day 6: Train it (1 h 45 min)

**Goal:** Train a LoRA adapter on your own examples.

**Must do:** [SFT Trainer](https://huggingface.co/docs/trl/sft_trainer) in the TRL documentation, 10 min. Read only the overview and the quick start. SFT means "supervised fine-tuning": training on questions with their right answers.

**Do this:**

1. Save this as `train.py`.

   ```python
   """train.py: train a small LoRA adapter on our rows."""
   import argparse
   import json

   import torch
   from datasets import Dataset
   from peft import LoraConfig
   from trl import SFTConfig, SFTTrainer

   from task import SHORT, read_rows

   p = argparse.ArgumentParser()
   p.add_argument("--out", required=True)                  # for example adapters/v1
   p.add_argument("--rows", default="data/train.jsonl")
   p.add_argument("--model", default="Qwen/Qwen2.5-Coder-0.5B-Instruct")
   p.add_argument("--epochs", type=float, default=2)
   p.add_argument("--lr", type=float, default=2e-4)
   a = p.parse_args()

   def load(path):
       """Turn our rows into the prompt and completion shape that TRL reads."""
       return Dataset.from_list([{
           "prompt": [{"role": "user", "content": f"{SHORT}\n\nMessage: {row['message']}"}],
           "completion": [{"role": "assistant", "content": json.dumps(row["answer"], ensure_ascii=False)}],
       } for row in read_rows(path)])

   gpu = torch.cuda.is_available()
   trainer = SFTTrainer(
       model=a.model,
       train_dataset=load(a.rows),
       eval_dataset=load("data/val.jsonl"),
       peft_config=LoraConfig(r=16, lora_alpha=32, target_modules="all-linear", task_type="CAUSAL_LM"),
       args=SFTConfig(
           output_dir="out", num_train_epochs=a.epochs, learning_rate=a.lr,
           per_device_train_batch_size=4, max_length=512,
           logging_steps=10, eval_strategy="epoch", save_strategy="no",
           fp16=gpu, bf16=False, use_cpu=not gpu, report_to="none",
       ),
   )
   trainer.model.print_trainable_parameters()
   trainer.train()
   trainer.save_model(a.out)
   print("saved", a.out)
   ```

   Each row becomes a prompt and a completion. TRL measures the loss only on the completion, so the model is not trained to write messages.

2. **Path A:** close your browser and run it.

   ```bash
   uv run python train.py --out adapters/v1
   ```

   **How long?** An earlier version of this script, with the same settings, trained on 200 rows for one epoch. That took 5 min 16 s on a laptop with 12 processor threads and no GPU. The script above goes through the data twice and also measures validation, so plan for about 15 minutes, or more on a slower laptop. We have not run this exact version from start to end. If it fails, [open an issue](../CONTRIBUTING.md).

3. While it trains, find these four things in the file: the rank, the learning rate, the number of epochs, and the setting that says "keep the model frozen, train a small adapter". (It is `peft_config`.)
4. When it ends, write down the training loss at the start and at the end, and the validation loss (`eval_loss`) after each epoch.
5. Look in `adapters/v1`. The file `adapter_model.safetensors` is your whole result. Compare its size with the model: about 1 GB.

**Path B (optional): a bigger model on a free GPU.** Open Colab, choose a T4 GPU, and upload `task.py`, `train.py`, `score.py` and the `data` folder. Then run:

```text
!pip install trl peft
!mkdir -p evals
!python train.py --model Qwen/Qwen2.5-Coder-1.5B-Instruct --out adapters/v1-big
!python score.py data/val.jsonl --name v1-big.val --model Qwen/Qwen2.5-Coder-1.5B-Instruct --adapter adapters/v1-big
```

Download `adapters/v1-big` and `evals` before you close the tab. We have not tested this step on Colab. Path A gives you everything you need for the rest of the course.

**Check it worked:** The program ends with `saved adapters/v1`, and the loss at the end is lower than at the start.

**Check yourself:** Training loss is 0.01 and still falling. Validation loss went from 0.10 up to 0.25. Do you train longer?

<details><summary>Answer</summary>

No. The model is memorising. Use fewer epochs, or better and more varied data.

</details>

**If you are stuck:** If memory runs out, change `per_device_train_batch_size` from 4 to 1. It will be slower. If the loss is `nan` on a GPU, check that `bf16` is `False`.

**Go further (optional):** [LoRA fine-tuning Hyperparameters Guide](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/lora-hyperparameters-guide) by Unsloth. What to change, and in which direction, when a run goes wrong.

---

## Day 7: Compare, write it down, publish (1 h 30 min)

**Goal:** Compare before and after on validation, and describe your data honestly.

**Must do:** [Dataset Cards](https://huggingface.co/docs/hub/datasets-cards) by Hugging Face, 5 min. It shows what readers expect to find.

**Do this:**

1. Write down your guess: how many rows will v1 get right? We have no result for v1 to show you. This is a real experiment, and the answer may be "training did not help". Then score it, with the **short** prompt.

   ```bash
   uv run python score.py data/val.jsonl --name v1.val --adapter adapters/v1
   ```

2. Fill in this table. The margin is `2 * sqrt(p * (1 - p) / n)`. The real margin is probably larger, as Day 5 explained.

   | Version | Prompt | Right | Margin | Average seconds |
   |---|---|---|---|---|
   | untrained | short | `__` of `__` | `__` | `__` |
   | untrained | good | `__` of `__` | `__` | `__` |
   | v1 | short | `__` of `__` | `__` | `__` |

3. **Is v1 really better than the good prompt?** Both versions answered the same rows, so use the method from Week 7: count the rows that were fixed and the rows that broke. Copy `evals/scores.py` from `docs-rag` into this folder, beside `task.py`. Then save this as `compare.py`.

   ```python
   """compare.py: which rows did the new version fix, and which did it break?"""
   import sys

   from scores import compare, luck                 # your file from Week 7
   from task import read_rows

   old, new = read_rows(sys.argv[1]), read_rows(sys.argv[2])
   fixed, broken = compare(old, new)
   print(f"fixed {len(fixed)}, broken {len(broken)}, chance by luck alone {luck(len(fixed), len(broken)):.2f}")
   print("broken rows:", *broken)
   for group in sorted({r["id"].split("-")[0] for r in new}):        # "s09-3" is in group "s09"
       up, down = (sum(i.startswith(group + "-") for i in ids) for ids in (fixed, broken))
       print(f"  {group}: fixed {up}, broken {down}")
   ```

   ```bash
   uv run python compare.py evals/base-good.val.jsonl evals/v1.val.jsonl
   ```

   The luck sum also treats alike rows as separate, so it can look too sure. Check the groups before you believe it. If all 5 groups got better, a fair coin would do that 1 time in 32. If only one or two groups got better, v1 may have learned those sentence patterns and little else.
4. Write `data/README.md`, your dataset card, with these headings: what the job is · where the rows came from (how many by hand, how many from which model) · how you checked them · how you split them · what is wrong with them · licence.
5. Put `adapters/` and `out/` in `.gitignore`. Run `git add .`, then read the list from `git status`. No file in it may come from those two folders. Commit the code, the data and `evals/`. Push to a new GitHub repo called `small-finetune`, and tag it. Run `git tag v0.1`, and then `git push --tags`.
6. Close this page and write five sentences from memory: when to fine-tune, what LoRA stores, what leakage is, what surprised you in the data, and what is still unclear.

**Check it worked:** The table and the output of `compare.py` are in your README, and the card says how many rows you rejected.

---

## The build: `small-finetune`

**Basic version** (Core)

- 50 examples by hand and about 250 more from a local model.
- Three files, split by sentence pattern.
- One trained adapter, on a laptop CPU.
- A table of before and after on validation, with margins, and the rows that were fixed and broken.
- A dataset card.

```text
small-finetune/
  task.py
  seeds.py
  make_data.py
  split.py
  score.py
  train.py
  compare.py
  README.md
```

There are also `llm.py` and `scores.py`, which you copied from earlier projects, and two folders, `data/` and `evals/`.

Example output of `score.py`: our untrained model with the short prompt. Yours will differ.

```text
base-short.val: 1 of 35 rows fully right
  wrong not JSON: 0
  wrong subject: 22
  wrong task: 25
  wrong due: 29
```

**Stretch version** (Go further)

- **Near copies.** Exact copies are removed already. Find messages that share most of their words, across the training and validation files. [MinHash LSH](https://ekzhu.com/datasketch/lsh.html) in the `datasketch` library does this quickly for large data. Report the most similar pair.
- **1,000 rows.** Write 100 seeds, and grow them. Train on 100, 200, 400 and 800 rows, and plot the validation score. Does the line still rise?
- **Publish the data.** With a Hugging Face account, use `hf upload your-name/class-messages data --type dataset`. We have not run this upload.
- **Compare with people's data.** Look at 20 rows of [Dolly](https://huggingface.co/datasets/databricks/databricks-dolly-15k), about 15,000 examples that Databricks employees wrote by hand. How is it different from yours?
- **A faster trainer.** Run one of the free [Unsloth notebooks](https://unsloth.ai/docs/get-started/unsloth-notebooks). Use the install cell of the notebook itself, because library versions must match.

## You are done when

- [ ] You have a score for a good prompt, from before any training.
- [ ] `data/seeds.txt` has 50 messages that you or this page invented, with no real people.
- [ ] You read every validation and test row, and wrote down how many you changed.
- [ ] `split.py` shows that no group is in two files.
- [ ] `adapters/v1` exists on your laptop.
- [ ] The README compares before and after on validation, with margins and the number of rows fixed and broken.
- [ ] The test set has not been used.

## Common mistakes

1. **Training before trying a good prompt.** Then you cannot say what the training gave you.
2. **Splitting by row.** Rows that grew from one seed are near copies. Keep them in the same file.
3. **Believing a perfect score.** 100% usually means leakage, or a job with no hard cases. Look for the reason.
4. **Marking the wrapper and not the answer.** Remove code fences before you compare.
5. **Watching only the loss.** The loss can fall while the answers get worse. Always run `score.py`.

---

Checked: December 2026. Next check due: June 2027.

← [Week 8: Ship It](./WEEK-08.md) · [All weeks](../README.md) · [Week 10: Fine-Tuning 2: Improve and Publish](./WEEK-10.md) →
