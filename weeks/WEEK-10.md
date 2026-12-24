# Week 10: Fine-Tuning 2: Improve and Publish

> Month 3: Your Own Model, Run Well · about 12 hours · Build: `small-finetune` v0.2

## In plain words

After a test, a good student does not only look at the mark. They look at each wrong answer and ask why. Then they practise that one thing and take another test. This week you do the same with your model. You read its mistakes, repair the data, train again, and see if the score moved. At the end you open the sealed test once, and publish the model with an honest description.

## What you will learn

- Sort a model's mistakes into named groups.
- Improve a model by improving its data, and change one thing at a time.
- Work out how much memory a model needs, and what QLoRA saves.
- Merge an adapter into one normal model, and check what it forgot.
- Write a model card that tells the truth.
- Explain DPO and GRPO with a picture and a small sum.

## Why it matters

The first training run is rarely the best one. The skill is knowing what to change next, and being able to show that it helped. A published model with a clear page of limits also says more about you than a high number with no explanation.

## Before you start

- **What you need to know:** everything from [Week 9](./WEEK-09.md): `score.py`, `train.py`, `compare.py`, the three data files, and a trained `adapters/v1`.
- **What to install:** nothing new. Keep 2 GB of disk space free for the merged model.
- **Cost:** 0. A free Hugging Face account is useful on Day 5, but there is another way.
- **Hardware:** Path A, laptop only. Path B, a free Colab GPU, is optional. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| QLoRA | LoRA on a model stored in 4-bit form to save memory. |
| Merge | Add the adapter into the model to get one normal model. |
| Model card | A page that says what a model does, how it was tested and where it fails. |
| DPO | Train from pairs of a better and a worse answer. |
| GRPO | Train by rewarding answers that pass a check. |
| Catastrophic forgetting | The model gets good at the new task and worse at everything else. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: Read every mistake (1 h 45 min)

**Goal:** Turn a list of failed rows into a short table of causes.

**Must do:** No outside reading. Your own failures are today's text.

**Do this:**

1. Save this as `failures.py`.

   ```python
   """failures.py: print every row that failed, beside the right answer."""
   import sys

   from task import read_rows

   rows, results = read_rows(sys.argv[1]), read_rows(sys.argv[2])
   for row, result in zip(rows, results):
       if not result["passed"]:
           print(f"\n{result['id']}  wrong: {result['reason']}")
           print("  message:", row["message"])
           print("  wanted: ", row["answer"])
           print("  got:    ", result["output"])
   ```

   `zip` walks through two lists side by side.

2. Run it on last week's result.

   ```bash
   uv run python failures.py data/val.jsonl evals/v1.val.jsonl
   ```

3. For each failure, write one line in your notebook: what is wrong, in your own words. Do not choose the groups first. Read ten, and then name the groups you see.
4. Fill in the table. The groups below are only examples.

   | Group | How many | One example | Whose fault: model, label or marking? |
   |---|---|---|---|
   | due time is cut short | `__` | `__` | `__` |
   | subject invented | `__` | `__` | `__` |
   | task has extra words | `__` | `__` | `__` |
   | `__` | `__` | `__` | `__` |

   We have no finished v1 run to show you. These are real failures of the **untrained** model with the good prompt, from Week 9, Day 1. Yours may look like them.

   | Message | The model said | A name for it |
   |---|---|---|
   | `hey sir said finish exercise 4 by Monday for maths ok??` | task: `finish exercise 4 by Monday` | task has extra words |
   | `bio: label the heart diagram, 12 January` | subject: `Bio` | subject not written in full |
   | `everyone pls bring the graph paper on Wednesday` | subject: `Computer Science` | subject invented |
   | `... complete the titration table tonight or he will not sign the file` | due: `today` | time changed |

5. Look hard at the last column. Sometimes the model is right and the label is wrong. Correct such labels in `data/val.jsonl`, write down which ones, and score **every** version again. A changed ruler must measure everything again.

**Check it worked:** Every failure has a group, and you can name the biggest group.

**Check yourself:** The model answers `"due": "by Friday"` and the label says `"Friday"`. Is that a model mistake?

<details><summary>Answer</summary>

It depends on your rule, and you must have one. If "copy the time without *by*" is the rule, then the model is wrong. If your training rows mix both styles, the data is wrong. Decide, write the rule down, and make all the labels follow it.

</details>

**If you are stuck:** If there are fewer than five failures, your validation set is small or too simple. Read the rows that passed, and write five harder ones for next time.

---

## Day 2: Repair the data, train again (1 h 45 min)

**Goal:** Make version 2 by changing the data only.

**Must do:** No outside reading. Training takes most of the machine's time today, so write while it runs.

**The rule of one change.** If you change the data, the learning rate and the epochs together, and the score rises, you do not know why. Today only the data changes.

**We bend the rule a little.** To save time, we make two changes to the data together: we drop weak rows, and we add new ones. So if the score rises, you can say that the new data set was better, but not which of the two changes did it. The optional run at the end of this day separates them.

**Do this:**

1. Save this as `clean.py`. It looks for the weak rows that you met in Week 9, Day 4.

   ```python
   """clean.py: throw away weak training rows, and add new hand-written ones."""
   import re

   from seeds import read_seeds
   from task import read_rows, write_rows

   MONTHS = "january|february|march|april|may|june|july|august|september|october|november|december"
   TIME = (r"\b(?:mon|tues|wednes|thurs|fri|satur|sun)day|\b(?:today|tonight|tomorrow|next week|this week)\b"
           r"|\d+ ?[ap]m\b|\d+ (?:" + MONTHS + ")")
   LEAKS = ("sentence pattern", "the words", "school subject", "new message")

   rows = read_rows("data/train.jsonl")
   tasks = {row["answer"]["task"].lower() for row in rows}

   def reasons(row):
       message, answer = row["message"].lower(), row["answer"]
       others = [t for t in tasks if t in message and t not in answer["task"].lower() and answer["task"].lower() not in t]
       times = set(re.findall(TIME, message))
       found = []
       if others:
           found.append("two tasks")
       if not answer["due"] and times:
           found.append("names a time, but due is null")
       if answer["due"] and any(t not in answer["due"].lower() for t in times):
           found.append("a second time")
       if "\n" in message or len(message) > 160:
           found.append("too long")
       if any(words in message for words in LEAKS):
           found.append("copied our instructions")
       return found

   good, count = [], {}
   for row in rows:
       why = reasons(row)
       for reason in why:
           count[reason] = count.get(reason, 0) + 1
       if why:
           print("drop:", repr(row["message"]), why)
       else:
           good.append(row)
   print("dropped", len(rows) - len(good), "of", len(rows), count)
   extra = read_seeds("data/extra.txt", "x")
   write_rows("data/train_v2.jsonl", good + extra)
   print(len(good), "+", len(extra), "new =", len(good) + len(extra), "rows in data/train_v2.jsonl")
   ```

2. Run `uv run python clean.py` once. (It needs a file called `data/extra.txt`. An empty one is fine for now.) On our 209 training rows, it dropped 63 and kept 146. The largest groups were "a second time" (31 rows), "two tasks" (19) and "too long" (18). One row can be in several groups.

   The program prints each row that it drops. Read ten of them. Do you agree? A rule in code can be too strict. Change it if it throws away good rows.

   A rule can also miss weak rows. This one knows `12 March`, but not `12 Mar` or `March 12`. So open `data/train_v2.jsonl` and read ten rows that it kept, too. If your messages write times in another way, add that way to `TIME`.
3. Create `data/extra.txt`, in the same form as `seeds.txt`. Write 20 to 30 new messages for your **biggest group of failures**. Do not copy or rephrase validation rows. That would be leakage.

   For example, if the biggest group is "task has extra words", write messages where the task stands close to a time or a name:

   ```text
   Physics|solve the lens sums|Tuesday|phy: solve the lens sums by Tuesday, roll numbers 1 to 20
   |collect the trip forms|tomorrow|pls collect the trip forms by tomorrow, sir told the class monitor
   Biology|draw the leaf section|the next lab|draw the leaf section before the next lab (bio, Mrs Rao)
   ```

4. Run it again, and then train version 2.

   ```bash
   uv run python clean.py
   uv run python train.py --rows data/train_v2.jsonl --out adapters/v2
   uv run python score.py data/val.jsonl --name v2.val --adapter adapters/v2
   ```

5. Compare the two versions row by row, not only by total. Use `compare.py` from Week 9. Which rows were fixed? Which broke? In how many of the 5 groups is v2 better?

   ```bash
   uv run python compare.py evals/v1.val.jsonl evals/v2.val.jsonl
   ```

   If you corrected labels on Day 1, score v1 again first. Both files must use the same rows and the same labels.

**Check it worked:** You have scores for v1 and v2 on the same validation file, and a list of rows that changed.

**Check yourself:** v2 got 2 more rows right out of 35. Is it better?

<details><summary>Answer</summary>

You cannot tell. Look at which rows changed. In the best case, 2 rows were fixed and none broke. Two heads in two coin tosses happen 1 time in 4, so this can be luck. If 8 were fixed and 6 broke, it is even weaker. Say "no clear difference", and look for a bigger improvement or a bigger test.

</details>

**If you are stuck:** If v2 is worse, that is a result. Write it down. The optional run below can show you whether dropping rows did the harm.

**Go further (optional): which of the two changes did it?** Do this whether v2 is better or worse. Version 3 keeps **all** the old rows and only adds the new ones.

```bash
uv run python -c "from seeds import read_seeds; from task import read_rows, write_rows; write_rows('data/train_v3.jsonl', read_rows('data/train.jsonl') + read_seeds('data/extra.txt', 'x'))"
uv run python train.py --rows data/train_v3.jsonl --out adapters/v3
uv run python score.py data/val.jsonl --name v3.val --adapter adapters/v3
uv run python compare.py evals/v1.val.jsonl evals/v3.val.jsonl
uv run python compare.py evals/v3.val.jsonl evals/v2.val.jsonl
```

From v1 to v3, only the new rows were added. From v3 to v2, only the weak rows were dropped. If v3 is your best version on validation, use `adapters/v3` wherever the rest of this week says `adapters/v2`.

---

## Day 3: Memory sums and QLoRA (1 h 45 min)

**Goal:** Work out which models fit on which machine.

**Must do:** [LoRA & QLoRA Fine-tuning Explained In-Depth](https://www.youtube.com/watch?v=t1caDsMzWBk), video by Mark Hennings, 15 min. You saw it last week. Watch only the QLoRA part again, and write down which weights are stored in 4 bits.

**The idea.** A model is a long list of numbers. Its size is the count multiplied by the bytes for each number. A byte is 8 bits.

| Form | Bits | Bytes for each number |
|---|---|---|
| float32 (full) | 32 | 4 |
| float16 (half) | 16 | 2 |
| 4-bit | 4 | 0.5 |

**Do this:**

1. **On paper.** Fill in the empty cells. One billion numbers of 1 byte are 1 GB.

   | Model | float32 | float16 | 4-bit |
   |---|---|---|---|
   | 0.5 billion numbers | 2 GB | `__` | `__` |
   | 1.5 billion | `__` | `__` | `__` |
   | 7 billion | `__` | `__` | `__` |

   <details><summary>Answer</summary>

   0.5B: 1 GB and 0.25 GB. 1.5B: 6, 3 and 0.75 GB. 7B: 28, 14 and 3.5 GB. Real 4-bit files are a little bigger, because they also store the scales that you will meet in Week 11.

   </details>

2. **Why does training need more?** For each number that you train, the computer also keeps its slope (the gradient) and two running averages for the optimizer. That is about 4 numbers instead of 1. Work out the memory for training all of a 7B model in float32: `7 × 4 × 4 = __` GB.

   <details><summary>Answer</summary>

   112 GB. This is why most people do not train all the weights. With LoRA, the big matrix stays frozen, and only the small ones need the extra memory.

   </details>

3. **QLoRA goes one step further.** The frozen weights are stored in 4 bits. The small LoRA matrices stay in 16 or 32 bits. A 7B model then needs 3.5 GB for its frozen part instead of 14 GB, so it can fit on a free 16 GB GPU with room for the rest of the work.
4. **The price.** 4-bit weights must be turned back into 16-bit numbers for every sum, so training is slower. In [one engineer's test](https://magazine.sebastianraschka.com/p/practical-tips-for-finetuning-llms) from 2023, on one 7B model, QLoRA used about a third less memory, and training took about 40% longer.
5. Write a rule for yourself: "I use QLoRA when `__`, and plain LoRA when `__`."

**Path B (optional): run it.** On a Colab T4, change two places in a copy of `train.py`. We have **not** run this. The setting comes from the [TRL documentation](https://huggingface.co/docs/trl/sft_trainer).

```python
from transformers import BitsAndBytesConfig          # at the top; also: !pip install bitsandbytes

trainer = SFTTrainer(
    quantization_config=BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4",
                                           bnb_4bit_compute_dtype=torch.float16),
    # ... all the other lines stay the same
)
```

Print `torch.cuda.max_memory_allocated() / 1e9` at the end, with and without it.

**Check it worked:** You can say, without a calculator, how big a 3-billion-number model is in 4 bits. (1.5 GB.)

**Check yourself:** Our 0.5B model trains on a laptop with plain LoRA. Is there a reason to use QLoRA here?

<details><summary>Answer</summary>

No. Memory is not our problem, and QLoRA would add a library and make training slower. Use a tool when you have the problem it solves.

</details>

**If you are stuck:** Billions cancel out. "7 billion numbers × 2 bytes" is 14 billion bytes, and a billion bytes is 1 GB. So you only need 7 × 2.

---

## Day 4: Merge, and check what it forgot (1 h 45 min)

**Goal:** Make one normal model, and find out if it can still do other things.

**Must do:** No outside reading. Today is two programs and careful looking.

**The idea.** Until now the transparent sheet lay on top of the book. Merging prints a new book with the corrections in it: `W_new = W + B × A` (with a fixed scale). Programs that know nothing about LoRA can then use it.

**Do this:**

1. **First keep the big file out of Git.** Add a line with `merged/` to `.gitignore`. The merged model is about 1 GB, and GitHub refuses files over 100 MB. Then run this check:

   ```bash
   git check-ignore merged/
   ```

   It must print `merged/`. If it prints nothing, the line is missing.
2. Save this as `merge.py`, and run it.

   ```python
   """merge.py: add the adapter into the model, and save one normal model."""
   import sys

   import torch
   from peft import PeftModel
   from transformers import AutoModelForCausalLM, AutoTokenizer

   BASE = "Qwen/Qwen2.5-Coder-0.5B-Instruct"        # the same base that you trained on
   adapter, out = sys.argv[1], sys.argv[2]          # for example: adapters/v2 merged

   model = AutoModelForCausalLM.from_pretrained(BASE, dtype=torch.float16)
   model = PeftModel.from_pretrained(model, adapter)
   model.merge_and_unload().save_pretrained(out)
   AutoTokenizer.from_pretrained(BASE).save_pretrained(out)      # a model without its tokenizer is useless
   print("saved", out)
   ```

   ```bash
   uv run python merge.py adapters/v2 merged
   ```

3. Look in the `merged` folder. You should see `model.safetensors` (about 1 GB), `config.json` and `tokenizer.json`. If you forget the tokenizer, nobody can use the model.
4. Check that nothing changed. The score must be the same as for the adapter, or within a row of it, because rounding to 16 bits can change a close decision.

   ```bash
   uv run python score.py data/val.jsonl --name merged.val --model merged
   ```

5. **What did it forget?** Save this as `offtask.py`, and run it on both models.

   ```python
   """offtask.py: ask 10 things that have nothing to do with the task."""
   import sys

   import torch
   from transformers import AutoModelForCausalLM, AutoTokenizer

   QUESTIONS = [
       "What is the capital of Japan?", "What is 12 times 8?", "Write a haiku about rain.",
       "Translate 'good morning' into French.", "Write a Python function that reverses a string.",
       "Name three planets.", "Why is the sky blue? One sentence.", "What is the opposite of hot?",
       "Give me two tips for sleeping well.", "Finish this sentence: The old man opened the door and",
   ]
   for name in sys.argv[1:]:                        # one or more model names or folders
       tok = AutoTokenizer.from_pretrained(name)
       model = AutoModelForCausalLM.from_pretrained(name, dtype=torch.float32).eval()
       print("\n#", name)
       for question in QUESTIONS:
           x = tok.apply_chat_template([{"role": "user", "content": question}],
                                       add_generation_prompt=True, return_tensors="pt", return_dict=True)
           out = model.generate(**x, max_new_tokens=60, do_sample=False)
           print("-", question, "=>", repr(tok.decode(out[0][x["input_ids"].shape[1]:], skip_special_tokens=True)))
   ```

   ```bash
   uv run python offtask.py Qwen/Qwen2.5-Coder-0.5B-Instruct merged
   ```

6. Mark each answer: fine, worse, or broken. Count them for both models.

   There is no right count here. The untrained model is small, and it will get some of these wrong too. What matters is the difference between the two.

**Check it worked:** `merged` scores about the same as `adapters/v2`, and you have two counts out of 10.

**Check yourself:** Your model answers "What is the capital of Japan?" with JSON. Is the model useless?

<details><summary>Answer</summary>

Not for its one job. But it must not be used as a general chatbot, and the model card has to say so. For the app, keep the original model beside it and send only class messages to the new one.

</details>

**If you are stuck:** If the merged model gives nonsense, check that `BASE` in `merge.py` is the same model that you trained on.

---

## Day 5: Publish it honestly (1 h 45 min)

**Goal:** Write a model card, and put the model where others can use it.

**Must do:** [Model Cards](https://huggingface.co/docs/hub/model-cards) by Hugging Face, 5 min. It shows what the block at the top of the card is for.

**Do this:**

1. Save this as `MODEL_CARD.md` in the `small-finetune` folder, beside your code. There it goes into Git with the rest. Do not put your only copy in `merged/`, because Git ignores that folder. Replace each `__`. Leave the test row empty until Day 7.

   ```markdown
   ---
   base_model: Qwen/Qwen2.5-Coder-0.5B-Instruct
   license: apache-2.0
   language: en
   pipeline_tag: text-generation
   ---
   # Class message to JSON

   Turns one short school message into {"subject", "task", "due"}.

   ## Use it for
   One message with one task, in English, about the six subjects in `task.py`.

   ## Do not use it for
   General chat. Messages with two tasks. Anything where a missed date does real harm.

   ## Training data
   __ rows: __ written by hand, __ made by qwen3.5:2b and checked by code.
   All messages are invented. I rejected __ rows, because __.

   ## Results
   | Version | Validation (n = __) | Test, opened once (n = __) |
   |---|---|---|
   | untrained, good prompt | __ | __ |
   | v1 | __ | __ |
   | v2 (this model) | __ | __ |

   ## Known failures
   Three real examples, with the message and the wrong answer.

   ## Not tested
   Other languages. Longer messages. Real messages from real people.
   ```

2. Read your card as a stranger. Could they repeat your work? Could they be harmed by something you left out?
3. **With a Hugging Face account.** Make a token with "write" permission on the website. Then:

   ```bash
   uv run hf auth login
   uv run hf upload your-name/class-message-to-json merged
   uv run hf upload your-name/class-message-to-json MODEL_CARD.md README.md
   ```

   The first upload sends about 1 GB. The second one sends your card and names it `README.md`, because Hugging Face shows the file with that name as the model's page. The model becomes public, so check first that no private data is in the folder. We checked these commands against the tool's own help, but did not upload anything.

4. **Without an account.** The card in your GitHub repo is enough. Add the commands that rebuild the model. This counts as done.
5. **Licence check.** Our base model has the Apache 2.0 licence, which lets you share a changed version if you keep the notice. Other sizes in the same model family can have other rules. Always open the licence of the exact model you use.

**Check it worked:** A friend can say, from the card alone, what the model is for and when it fails.

**Check yourself:** A friend publishes a model with the line "96% accurate". What four things do you ask?

<details><summary>Answer</summary>

On which examples? How many? Were any like the training data? And what does a good prompt on the untrained model score?

</details>

**If you are stuck:** "403 Forbidden" means that the token has no write permission. Make a new one.

---

## Day 6: Learning from preferences and rewards (1 h 45 min)

**Goal:** Explain two newer kinds of training with a picture, and do the small sum inside one of them.

**Must do:** [GRPO: Reinforcement Learning Without a Critic](https://www.youtube.com/watch?v=8zGpdN5HI2g), video by DataMListic, 5 min. It is quick and uses some hard words. Watch it **after** you read the text below.

**Three ways to teach**

| Way | The teacher gives | Like |
|---|---|---|
| SFT (what you did) | the right answer | copying a worked example |
| DPO | two answers, and "this one is better" | an eye test: "clearer with lens 1 or lens 2?" |
| GRPO | a point if the answer passes a check | a video game score |

**DPO** means Direct Preference Optimization. It helps when nobody can write the perfect answer, but people can choose between two. Which reply is more polite? Which summary is clearer?

**GRPO** means Group Relative Policy Optimization. It helps when a program can check the answer: a sum is right, a test passes, JSON has the right fields. Nobody has to write the solution.

**Do this:**

1. **Write DPO data by hand.** Take 5 failures from Day 1. For each one, write a line in `data/pairs.jsonl`. The model's wrong answer is already there, so this is quick.

   ```text
   {"prompt": "<the message>", "chosen": "<the right JSON>", "rejected": "<what the model said>"}
   ```

2. **Do the GRPO sum.** The model answers the same message four times. A check gives 1 point for a right answer. The points are 1, 0, 0 and 1.
   - Find the average.
   - Take the average away from each score.
   - Which answers become more likely, and which less?

   <details><summary>Answer</summary>

   The average is 0.5. The differences are +0.5, −0.5, −0.5 and +0.5. Answers 1 and 4 become more likely, and answers 2 and 3 less likely. "Group relative" means exactly this: each answer is compared with its own group.

   (The original method also divides by the spread of the scores. The idea is the same.)

   </details>

3. **Now the points are 1, 1, 1 and 1.** What does the model learn?

   <details><summary>Answer</summary>

   Nothing. Every difference is 0. If a task is too simple, or too hard, there is nothing to learn from. Good tasks are the ones that the model gets right some of the time.

   </details>

4. **Cheat your own check.** Suppose that the reward is 1 point if the answer contains `{` and `}`. Write an answer that gets the point and is useless. This is called **reward hacking**: the model learns what you measure, and not what you want.
5. Choose for each case: SFT, DPO, GRPO or no training? (a) JSON from class messages. (b) A friendlier tone. (c) Solving equations, with known answers. (d) Questions about this year's timetable.

   <details><summary>Answer</summary>

   (a) SFT, if a good prompt is not enough. (b) DPO, or first a better prompt. (c) GRPO is possible. (d) No training. The facts change, so use RAG.

   </details>

**Check it worked:** You have 5 pairs, and you can explain step 3 to a friend.

**Check yourself:** Why does GRPO need no person to write the right answer?

<details><summary>Answer</summary>

A program gives the point. The model tries several answers, and the check says which ones passed. This works only where a program *can* check, such as sums, code and fixed formats.

</details>

**If you are stuck:** If a pair is hard to write, look at `failures.py` again. "wanted" is your `chosen`, and "got" is your `rejected`.

**Go further (optional):**

- [Reinforcement Learning with GRPO, Clearly Explained](https://www.youtube.com/watch?v=4XqexiQSx_Y), video by StatQuest, 27 min. Slower, with every step of the formula.
- [Direct Preference Optimization explained](https://www.youtube.com/watch?v=XZLc09hkMwA), video by AI Coffee Break, 9 min. How the DPO paper replaced a longer method.

---

## Day 7: Open the test, once (1 h 30 min)

**Goal:** Get the fair numbers, and finish the model.

**Must do:** No new reading. Finish and write.

**Do this:**

1. Before you run anything, write a guess for each version. Then write this sentence: "I will not change the model after I see these numbers."
2. Run the test. Read each command before you press Enter.

   ```bash
   uv run python score.py data/test.jsonl --name base-good.test --prompt good
   uv run python score.py data/test.jsonl --name v1.test --adapter adapters/v1
   uv run python score.py data/test.jsonl --name v2.test --adapter adapters/v2
   ```

3. Fill in the table, with the margin `2 * sqrt(p * (1 - p) / n)`. It tells you about each score alone. The real margin is probably larger, because the test rows also come from only 5 seeds. ([Week 9](./WEEK-09.md), Day 5, explains this.)

   | Version | Validation | Test | Margin on the test |
   |---|---|---|---|
   | untrained, good prompt | `__` | `__` | `__` |
   | v1 | `__` | `__` | `__` |
   | v2 | `__` | `__` | `__` |

4. Compare v2 with the good prompt. Do not do it by looking at whether the two margins overlap. Both versions answered the same messages, so count what changed.

   ```bash
   uv run python compare.py evals/base-good.test.jsonl evals/v2.test.jsonl
   ```

5. Write the result in two honest sentences. For example: "On the same 33 messages, v2 fixed __ rows and broke __ compared with the good prompt, and it was better in __ of 5 groups. By the luck sum from Week 7, this could / could not easily be chance."
6. Add the numbers to `MODEL_CARD.md`. If your model is on Hugging Face, send the card again with the second upload command from Day 5.
7. Run `git add .`, and then `git status`. Read the list **before** you commit. It must not contain `merged/` or any file that ends in `.safetensors`. Then commit and push. When the push has worked, run `git tag v0.2`, and then `git push --tags`.
8. Close this page and write five sentences from memory: what the biggest failure group was, what you changed, what QLoRA saves, what your model forgot, and what is still unclear.

**Check it worked:** Every number in your README is also in a file in `evals/`.

**If you are stuck:** If GitHub refuses the push because a file is too large, the model is inside a commit. Adding `merged/` to `.gitignore` now is not enough, because the commit keeps the file. Check that the line is in `.gitignore`, and then run:

```bash
git reset --soft "@{u}"
git rm -r --cached merged
git add .
git status
```

The first line undoes the commits that GitHub does not have yet. The second takes the model out of the list of files to commit. Your files stay on your computer. If `git status` shows no model file, commit and push again.

**What if training did not beat the prompt?** Then say so. "We tried fine-tuning, and a better prompt was as good" is a useful result, and it saves the next person a week.

---

## The build: `small-finetune` v0.2

**Basic version** (Core)

- A table of failure groups from validation.
- A second version that changed only the data.
- One merged model, with its tokenizer.
- Ten off-task questions, before and after.
- One use of the test set.
- A model card, online or in the repo.

New files this week:

```text
small-finetune/
  failures.py
  clean.py
  merge.py
  offtask.py
  data/extra.txt
  data/pairs.jsonl
  MODEL_CARD.md
```

The folder `merged/` stays on your computer. It is in `.gitignore` since Day 4.

**What we ran, and what we did not.** We ran the data scripts (`seeds.py`, `make_data.py`, `split.py`, `clean.py`, `failures.py`) and scored the untrained model. An earlier version of `train.py` also ran, as Week 9 says. We have **not** run `merge.py`, `offtask.py`, the training of versions 2 and 3, or any upload. We checked that code against the installed libraries and their documentation. If a step fails, [open an issue](../CONTRIBUTING.md).

**Stretch version** (Go further)

- **Does the rank matter?** Train with rank 4, 16 and 64 on the same data. Compare the validation score, the time and the size of the adapter. Read [LoRA Without Regret](https://thinkingmachines.ai/blog/lora/) first. Its authors ask when LoRA does as well as training all the weights.
- **A newer model.** Train [Qwen3.5-2B](https://unsloth.ai/docs/models/qwen3.5/fine-tune) on Path B with one of the free notebooks on that page. Use plain LoRA, not 4-bit QLoRA. Does a better base model beat your better data?
- **One DPO run.** Make 100 pairs from real failures, and use the [DPO Trainer](https://huggingface.co/docs/trl/dpo_trainer). Compare it with v2 on the same validation file.
- **One GRPO run.** `wrong_fields` can be the reward check. Start from the [GRPO Trainer](https://huggingface.co/docs/trl/grpo_trainer) page, on a GPU. Look for reward hacking in the answers, not only in the score.
- **Read one paper.** [QLoRA](https://arxiv.org/abs/2305.14314) (2023), sections 1 to 3. How do they store a number in 4 bits?

## You are done when

- [ ] Every validation failure of v1 has a named cause.
- [ ] v2 changed the data and no training setting.
- [ ] You can work out the memory of a model in 16 and 4 bits on paper.
- [ ] The merged model loads with its own tokenizer.
- [ ] The card names three real failures and what was not tested.
- [ ] The test set was used once. The README shows margins, and how many rows v2 fixed and broke.
- [ ] The repo is tagged `v0.2`.

## Common mistakes

1. **Changing many things at once.** You learn nothing from a better score if you cannot say what caused it.
2. **Copying failed validation rows into training.** The score rises and means nothing. Write new messages of the same kind.
3. **Looking at the test again and again.** Each look turns it into another validation set.
4. **Merging into the wrong base model.** The result loads without an error and talks nonsense.
5. **Hiding a poor result.** Readers trust a card with failures more than a card with one large number.

---

Checked: December 2026. Next check due: June 2027.

← [Week 9: Fine-Tuning 1: Data and a First LoRA](./WEEK-09.md) · [All weeks](../README.md) · [Week 11: Make It Small and Serve It](./WEEK-11.md) →
