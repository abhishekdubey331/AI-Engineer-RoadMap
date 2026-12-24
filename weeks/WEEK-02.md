# Week 2: Inside the Transformer

> Month 1: Foundations · about 12 hours · Build: `mini-gpt`

## In plain words

Last week you turned text into numbers. This week you see what a model does with them. A transformer reads a sentence a bit like a group discussion: each word looks at the earlier words, decides which ones matter, and updates its own meaning. Training is practice with instant marking: guess the next piece of text, see how wrong the guess was, adjust a little, repeat thousands of times. By Day 5 you will have trained a very small one on your own laptop.

## What you will learn

- Write a training loop in PyTorch, and say what each line does.
- Work out attention by hand for three words, then check it with NumPy.
- Point to the main parts of a GPT in 200 lines of plain Python.
- Follow the shape of the data through one transformer block.
- Train a tiny GPT on a public-domain book and let it write.
- Change one setting, and measure what it did.

## Why it matters

Almost every language model you will use is built from the block you study this week. You do not need to build one at work very often. You do need the ideas: they explain why long prompts cost more, why models run out of memory, and why training can fail.

This is the hardest week of the month. It is fine to take two weeks for it.

## Before you start

- **What you need to know:** tokens and vectors from [Week 1](./WEEK-01.md), and its Day 3 box "Short forms you will see all year". The code this week uses most of them. From Class 12 maths: matrix multiplication, the dot product, and the idea that a derivative is a slope.
- **What to install:** see Day 1. The largest part is PyTorch (a few hundred MB). If you installed it in Week 1, `uv` reuses that copy.
- **Cost:** 0. No account.
- **Hardware:** Path A, laptop only. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| Parameter (weight) | One number inside the model that training changes. |
| Tensor | A grid of numbers with any number of dimensions. |
| Transformer | The design used by most LLMs: attention plus small networks, stacked in blocks. |
| Attention | A step where each token decides which earlier tokens to look at. |
| Softmax | Turns any list of scores into probabilities that add to 1. |
| Logit | A raw score before softmax. |
| Training step | Show some examples, measure the loss, adjust the weights a little. |
| MoE (mixture of experts) | A model that uses only some of its parts for each token. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: One small training loop (1 h 45 min)

**Goal:** Train a "model" with only two weights, and understand every line.

**Must do:** [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk), 3Blue1Brown, 19 min. It shows what a network is made of: many small numbers that can be adjusted.

**The idea.** You see five students' study hours and marks, and you want the rule that connects them. You start with a bad guess, look at how wrong it is, and nudge the guess. PyTorch is a library that works out which way to nudge.

**Do this:**

1. First go up to your `ai-course` folder with `cd ..`, and check with `pwd` that the path ends in `ai-course`. If you stay inside the last project, the two get mixed up: see [how to start a project](../TOOLS.md#5-start-a-project). Then make the new project.

   ```bash
   uv init --no-package --python 3.12 mini-gpt
   cd mini-gpt
   ```

   Then open the new `mini-gpt` folder in VS Code, so that your files and your terminal are in the right place.

2. **Linux only:** copy the two `[tool.uv...]` parts from the end of last week's `token-budget/pyproject.toml` into the new `pyproject.toml`. This keeps the download small.
3. Install, and watch the video while it runs.

   ```bash
   uv add torch numpy matplotlib pytest
   ```

4. Type this file and run it with `uv run python line.py`.

   **`line.py`**

   ```python
   import torch

   hours = torch.tensor([1.0, 2.0, 3.0, 4.0, 5.0])
   marks = torch.tensor([13.0, 23.0, 33.0, 43.0, 53.0])   # the hidden rule: 10 * hours + 3

   w = torch.tensor(0.0, requires_grad=True)   # start with a bad guess
   b = torch.tensor(0.0, requires_grad=True)
   optimizer = torch.optim.SGD([w, b], lr=0.05)

   for step in range(1, 1001):
       guess = w * hours + b                     # 1. predict
       loss = ((guess - marks) ** 2).mean()      # 2. measure how wrong we are
       optimizer.zero_grad()                     # 3. forget the old slopes
       loss.backward()                           # 4. find the slope for w and b
       optimizer.step()                          # 5. take one small step downhill
       if step in (1, 10, 100, 1000):
           print(f"step {step:4d}  loss {loss.item():9.4f}  w {w.item():.2f}  b {b.item():.2f}")
   ```

5. Change `lr=0.05` to `lr=0.2` and run it again.

**Check it worked:** Step 4 prints this. The model found the hidden rule, 10 × hours + 3.

```text
step    1  loss 1289.0000  w 11.90  b 3.30
step   10  loss    0.0061  w 10.05  b 2.82
step  100  loss    0.0003  w 10.01  b 2.96
step 1000  loss    0.0000  w 10.00  b 3.00
```

After step 5 the loss grows until it becomes `nan`, which means "not a number". The steps were too big, so the model jumped over the answer again and again, further each time.

**What the words mean here**

| Code | In plain words |
|---|---|
| `torch.tensor(...)` | A grid of numbers that PyTorch can work with. |
| `requires_grad=True` | "Keep track of this number. I want to adjust it." |
| `loss` | How wrong we are: the average squared gap between guess and truth. |
| `loss.backward()` | Finds the slope of the loss for each weight. This is the derivative from your maths class. |
| `optimizer.step()` | Moves each weight a little, against its slope. |

**Check yourself:** Is the slope of the loss for `w` positive or negative at the very start, when `w` is 0 and the right answer is 10?

<details><summary>Answer</summary>

Negative. If `w` goes up, the loss goes down. The optimizer moves against the slope, so `w` goes up.

</details>

**If you are stuck:** `No module named 'torch'` means you ran `python` without `uv run`, or you are in another folder.

**Go further (optional):** [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w), 3Blue1Brown, 21 min. The same loop, for a network with thousands of weights.

---

## Day 2: Attention by hand (1 h 45 min)

**Goal:** Work out attention for three words on paper, then get the same numbers from code.

**Must do:** The paper exercise below. Do it before you run the code.

**The idea.** Read "the cat slept". To understand "slept", you look back and ask who slept. "cat" matters more than "the". Attention gives each earlier word a share, and the shares add to 1.

Suppose each word is a vector with 2 numbers (these are invented to keep the sums short):

| Word | Vector |
|---|---|
| the | (1, 0) |
| cat | (0, 2) |
| slept | (1, 2) |

**Do this:** Take "slept" and work through these steps with a calculator.

1. **Score.** Find the dot product of "slept" with each word, including itself: 1, 4 and 5.
2. **Shrink.** Divide each by √2, because the vectors have 2 numbers. You get 0.71, 2.83 and 3.54. This stops the scores from growing too large when vectors are long.
3. **Softmax.** Find e to the power of each score: about 2.0, 16.9 and 34.3. Divide each by their total, 53.2.
4. **Mix.** Multiply each word's vector by its share, and add the three results.
5. Now check yourself with NumPy.

   **`attention.py`**

   ```python
   import numpy as np

   words = ["the", "cat", "slept"]
   x = np.array([[1.0, 0.0],      # the
                 [0.0, 2.0],      # cat
                 [1.0, 2.0]])     # slept

   scores = x @ x.T / np.sqrt(2)                            # every word against every word
   scores[np.triu_indices(3, k=1)] = -np.inf                # hide the future
   weights = np.exp(scores)
   weights = weights / weights.sum(axis=1, keepdims=True)   # softmax, row by row
   output = weights @ x                                     # mix the vectors

   print(weights.round(2))
   print(output.round(2))
   ```

**Check it worked:** The last row of each grid should match your paper, give or take 0.01.

```text
[[1.   0.   0.  ]
 [0.06 0.94 0.  ]
 [0.04 0.32 0.64]]
[[1.   0.  ]
 [0.06 1.89]
 [0.68 1.92]]
```

Look at the zeros in the top right. "the" may not look at "cat", because "cat" comes later. The model must guess the next word, so it must not see it. This is called the causal mask.

**What a real model adds.** A real model first multiplies each word's vector by three learned matrices. This gives three new vectors, a bit like using a library:

- **Query:** what I am searching for.
- **Key:** the label on the back of each book.
- **Value:** what is written inside the book.

Scores come from query · key. The mix uses the values. Real models also run several of these searches side by side, called heads, so that one head can follow grammar while another follows names.

**Check yourself:** Why do we use softmax, and not divide each score by the total of the scores?

<details><summary>Answer</summary>

Scores can be negative or zero, so plain division could give negative shares, or divide by zero. e to any power is always positive, so softmax always gives proper shares.

</details>

**If you are stuck:** If your row is wrong, check step 2. Many people forget to divide by √2.

---

## Day 3: Read a whole GPT in 200 lines (1 h 45 min)

**Goal:** Run a complete GPT with no libraries, and find each part in the code.

**Must do:** [microgpt](https://karpathy.github.io/2026/02/12/microgpt/), article by Andrej Karpathy, 30 min. It is the full algorithm in 200 lines of plain Python. Read "Dataset", "Tokenizer", "Training loop" and "Inference" carefully. Skim "Autograd" and "Architecture". You do not need to follow every line.

**Do this:**

1. Copy the code from [karpathy.ai/microgpt.html](https://karpathy.ai/microgpt.html) into a file called `microgpt.py`.
2. Start it with `uv run python microgpt.py`, and read the article while it runs. Karpathy reports about 1 minute on his MacBook. It took 7 minutes on our laptop, which was busy with other work.
3. Open the code beside this map, and write one comment of your own next to each part.

| Lines (about) | Part | Where you have seen it |
|---|---|---|
| 14 to 27 | Load 32,000 names, and give each letter a number | Week 1 |
| 29 to 72 | `Value`: does what `loss.backward()` does | Day 1 |
| 74 to 90 | 4,192 weights, all random at first | Day 1, with 2 weights |
| 92 to 144 | The model: attention, then a small network | Day 2 |
| 146 to 184 | The training loop | Day 1 |
| 186 to 199 | Write new names, one letter at a time | Day 5 |

4. When it finishes, put your own data in. Replace the contents of `input.txt` with at least 100 names of places, films or people, one name on each line, each up to 15 letters. Set `num_steps = 300` and run it again.

**Check it worked:** The first run ends with 20 invented names, such as `kamon`, `karai` and `anna`. The loss jumps about, but it starts near 3.3 and ends lower.

**Check yourself:** There are 27 possible next symbols: 26 letters and one "end" sign. A model that knows nothing gives each one a chance of 1/27. The loss is −ln(chance). What is the loss at the start?

<details><summary>Answer</summary>

−ln(1/27) = ln 27 ≈ 3.3. This is why the first loss printed is close to 3.3. You can use this check on any model: at the start, the loss should be near ln(vocabulary size).

</details>

**If you are stuck:** If your own list gives an error, look for empty lines or names longer than 15 letters.

---

## Day 4: One block, and its shapes (1 h 45 min)

**Goal:** Build one transformer block in PyTorch, and follow the shape of the data through it.

**Must do:** [Attention in transformers, step-by-step](https://www.youtube.com/watch?v=eMlx5fFNoYc), 3Blue1Brown, 26 min. It shows queries, keys and values as moving pictures. Pause at each new matrix, and say what goes in and what comes out.

**A block does two things.**

1. **Attention:** the words look at each other.
2. **A small network:** each word then "thinks" alone.

After each part, the result is **added** to what was there before. Nothing is thrown away, so the block only has to learn a correction. There is also a "norm" step, which keeps the numbers at a sensible size.

**A new Python word: class.** A class is a plan for making objects, as a house plan is for making houses. `__init__` runs once, when the object is made, and creates its parts. `forward` says what happens when data goes in. `self` means "this object".

**Four more short forms.** The first ones are in the [Week 1](./WEEK-01.md) box, Day 3.

| Code | In plain words |
|---|---|
| `for _ in range(4)` | Do this 4 times. The name `_` says "I do not need the counter". |
| `f(*[1, 2])` | The star opens a list and hands over its items one by one. Same as `f(1, 2)`. |
| `f(**{"width": 128})` | Two stars open a dictionary into named values. Same as `f(width=128)`. |
| `@torch.no_grad()` above a function | A **decorator**: a label on the line above a function that changes how it runs. This one says "do not keep track of slopes in here". We need slopes for training, not for writing. |

**Do this:**

1. Make `model.py`. **Type the `Block` part yourself.** Say each shape aloud as you go.

   **`model.py`**

   ```python
   """model.py: a tiny GPT. Shapes: B = batch, T = tokens, C = numbers per token."""
   import torch
   import torch.nn as nn
   import torch.nn.functional as F


   class Block(nn.Module):
       """One transformer block: attention, then a small network."""

       def __init__(self, width, heads):
           super().__init__()
           self.heads = heads
           self.norm1 = nn.LayerNorm(width)
           self.qkv = nn.Linear(width, 3 * width)       # makes queries, keys and values
           self.mix = nn.Linear(width, width)
           self.norm2 = nn.LayerNorm(width)
           self.think = nn.Sequential(
               nn.Linear(width, 4 * width), nn.GELU(), nn.Linear(4 * width, width)
           )

       def attention(self, x):
           B, T, C = x.shape
           q, k, v = self.qkv(x).chunk(3, dim=-1)       # three tensors, each (B, T, C)
           # split C into several heads: (B, T, C) -> (B, heads, T, C / heads)
           q, k, v = [t.view(B, T, self.heads, C // self.heads).transpose(1, 2) for t in (q, k, v)]
           scores = q @ k.transpose(-2, -1) / (C // self.heads) ** 0.5       # (B, heads, T, T)
           future = torch.triu(torch.ones(T, T, dtype=torch.bool), diagonal=1)
           scores = scores.masked_fill(future, float("-inf"))                # hide the future
           weights = F.softmax(scores, dim=-1)
           out = (weights @ v).transpose(1, 2).reshape(B, T, C)              # join the heads
           return self.mix(out)

       def forward(self, x):
           x = x + self.attention(self.norm1(x))        # words look at each other
           x = x + self.think(self.norm2(x))            # each word thinks alone
           return x
   ```

2. Below it, add the rest. You may paste this part, but read it. `nn.Embedding` is a table: give it a token number, and it returns that row.

   **`model.py`**, continued

   ```python
   class MiniGPT(nn.Module):
       def __init__(self, vocab_size, context=64, width=128, heads=4, layers=4):
           super().__init__()
           self.context = context
           self.token_table = nn.Embedding(vocab_size, width)
           self.place_table = nn.Embedding(context, width)
           self.blocks = nn.Sequential(*[Block(width, heads) for _ in range(layers)])
           self.norm = nn.LayerNorm(width)
           self.to_scores = nn.Linear(width, vocab_size)

       def forward(self, ids):                          # ids: (B, T)
           places = torch.arange(ids.shape[1])
           x = self.token_table(ids) + self.place_table(places)              # (B, T, C)
           x = self.blocks(x)
           return self.to_scores(self.norm(x))          # logits: (B, T, vocab_size)

       @torch.no_grad()
       def write(self, ids, how_many, temperature=0.8):
           for _ in range(how_many):
               logits = self(ids[:, -self.context:])[:, -1, :]               # scores for the next one
               probs = F.softmax(logits / temperature, dim=-1)
               next_id = torch.multinomial(probs, num_samples=1)             # pick one at random
               ids = torch.cat([ids, next_id], dim=1)
           return ids
   ```

3. Make this file and run it.

   **`shapes.py`**

   ```python
   import torch

   from model import Block, MiniGPT

   x = torch.randn(2, 5, 128)                 # 2 texts, 5 tokens each, 128 numbers per token
   block = Block(width=128, heads=4)
   print("in: ", tuple(x.shape))
   print("out:", tuple(block(x).shape))

   model = MiniGPT(vocab_size=75)
   ids = torch.randint(75, (2, 5))            # 2 texts of 5 token numbers
   print("ids:   ", tuple(ids.shape))
   print("logits:", tuple(model(ids).shape))
   ```

**Check it worked:**

```text
in:  (2, 5, 128)
out: (2, 5, 128)
ids:    (2, 5)
logits: (2, 5, 75)
```

A block gives back the same shape that it received. This is why blocks can be stacked, 4 in our model and dozens in large ones.

| Inside `attention` | Shape | In words |
|---|---|---|
| `x` | (2, 5, 128) | 2 texts, 5 tokens, 128 numbers each |
| `q`, `k`, `v` after the split | (2, 4, 5, 32) | 4 heads, each with 32 of the 128 numbers |
| `scores` | (2, 4, 5, 5) | every token against every token, for each head |
| `out` | (2, 5, 128) | the heads joined again |

**Check yourself:** You double the number of tokens in the prompt. How many times bigger does `scores` become?

<details><summary>Answer</summary>

Four times. It has one score for each pair of tokens, so it grows with the square of the length. This is one reason why long prompts are slow and costly.

</details>

**If you are stuck:** Most errors here are shape errors. Add `print(q.shape)` before the line that fails, and compare it with the table.

**Go further (optional):**
- [Transformer Explainer](https://poloclub.github.io/transformer-explainer/), interactive page. Type a sentence and watch a real GPT-2 work in your browser.
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/), Jay Alammar, article. A second explanation in pictures. It covers the 2017 design, which has two halves. GPT uses only the second half.

---

## Day 5: Train `mini-gpt` (1 h 45 min)

**Goal:** Train your model on a book, and let it write.

**Must do:** The build below. Your model learns one character at a time, so its vocabulary is small and it can learn quickly on a laptop.

**Do this:**

1. Get a book. This one is [Alice's Adventures in Wonderland](https://www.gutenberg.org/ebooks/11) from Project Gutenberg, which offers old books free of charge. The code removes Gutenberg's own header and footer.

   **`prepare.py`**

   ```python
   """prepare.py: download one public-domain book and keep only the story."""
   import urllib.request
   from pathlib import Path

   URL = "https://www.gutenberg.org/cache/epub/11/pg11.txt"   # Alice's Adventures in Wonderland

   request = urllib.request.Request(URL, headers={"User-Agent": "mini-gpt student project"})
   text = urllib.request.urlopen(request).read().decode("utf-8-sig").replace("\r\n", "\n")

   start = text.index("\n", text.index("*** START OF")) + 1   # the line after the START marker
   end = text.index("*** END OF")
   story = text[start:end].strip()

   Path("data").mkdir(exist_ok=True)
   Path("data/book.txt").write_text(story, encoding="utf-8")
   print(len(story), "characters,", len(set(story)), "different ones")
   ```

2. Make the training file.

   **`train.py`**

   ```python
   """train.py: train the tiny GPT on data/book.txt and save it."""
   import time
   from pathlib import Path

   import matplotlib.pyplot as plt
   import torch
   import torch.nn.functional as F

   from model import MiniGPT

   SETTINGS = {"context": 64, "width": 128, "heads": 4, "layers": 4}
   STEPS = 2000
   BATCH = 12
   LEARNING_RATE = 1e-3
   NAME = "base"

   torch.manual_seed(1)
   text = Path("data/book.txt").read_text(encoding="utf-8")
   chars = sorted(set(text))                                  # the vocabulary
   to_id = {c: i for i, c in enumerate(chars)}
   ids = torch.tensor([to_id[c] for c in text])
   cut = int(0.9 * len(ids))
   parts = {"train": ids[:cut], "val": ids[cut:]}             # the last 10% is never trained on


   def get_batch(part):
       data = parts[part]
       size = SETTINGS["context"]
       starts = torch.randint(len(data) - size - 1, (BATCH,))
       x = torch.stack([data[s : s + size] for s in starts])
       y = torch.stack([data[s + 1 : s + size + 1] for s in starts])   # the same text, one step ahead
       return x, y


   def loss_on(x, y):
       logits = model(x)
       return F.cross_entropy(logits.flatten(0, 1), y.flatten())


   @torch.no_grad()
   def average_loss(part, tries=50):
       return sum(loss_on(*get_batch(part)).item() for _ in range(tries)) / tries


   model = MiniGPT(len(chars), **SETTINGS)
   print("parameters:", sum(p.numel() for p in model.parameters()))
   optimizer = torch.optim.AdamW(model.parameters(), lr=LEARNING_RATE)

   history = []
   began = time.time()
   for step in range(STEPS + 1):
       if step % 200 == 0:
           train_loss, val_loss = average_loss("train"), average_loss("val")
           history.append((step, train_loss, val_loss))
           print(f"step {step:5d}  train {train_loss:.2f}  val {val_loss:.2f}  {time.time() - began:.0f} s")
       loss = loss_on(*get_batch("train"))
       optimizer.zero_grad()
       loss.backward()
       optimizer.step()

   steps, train_losses, val_losses = zip(*history)
   plt.plot(steps, train_losses, label="train")
   plt.plot(steps, val_losses, label="val")
   plt.xlabel("step")
   plt.ylabel("loss")
   plt.legend()
   plt.savefig(f"loss_{NAME}.png")

   torch.save({"weights": model.state_dict(), "chars": chars, "settings": SETTINGS}, f"model_{NAME}.pt")
   ```

3. Start it with `uv run python train.py`. While it runs, find the five numbered steps from Day 1 in this file. Then read these lines again:

   | Code | In plain words |
   |---|---|
   | `{c: i for i, c in enumerate(chars)}` | Give each character a number: the first gets 0, the next gets 1, and so on. |
   | `loss_on(*get_batch("train"))` | `get_batch` returns two things, `x` and `y`. The star hands over both. |
   | `MiniGPT(len(chars), **SETTINGS)` | Hands over all four settings by name. |
   | `zip(*history)` | `history` has one row for each check: step, train loss, val loss. This turns the rows into columns, which the chart needs. |

4. Make the file that lets the model write. `A if test else B` means: use `A` if the test is true, and `B` if not. So `name` is the first word that you type after `sample.py`, or `"base"` if you type none.

   **`sample.py`**

   ```python
   """sample.py: let the trained model write. Usage: uv run python sample.py base 0.8"""
   import sys

   import torch

   from model import MiniGPT

   name = sys.argv[1] if len(sys.argv) > 1 else "base"
   temperature = float(sys.argv[2]) if len(sys.argv) > 2 else 0.8

   saved = torch.load(f"model_{name}.pt")
   chars = saved["chars"]
   model = MiniGPT(len(chars), **saved["settings"])
   model.load_state_dict(saved["weights"])

   start = torch.tensor([[chars.index("\n")]])
   ids = model.write(start, how_many=300, temperature=temperature)[0].tolist()
   print("".join(chars[i] for i in ids))
   ```

5. Run it three times: `uv run python sample.py base 0.3`, then with `0.8`, then with `1.5`. This last number is the temperature. Low is careful and repeats itself; high is adventurous and makes more mistakes.

**Check it worked:** The training loss falls, and a file called `loss_base.png` appears. On our busy laptop, with no graphics card, it took about 3 and a half minutes.

Example output. Yours will differ.

```text
parameters: 820811
step     0  train 4.50  val 4.51  3 s
step  1000  train 1.58  val 1.69  104 s
step  2000  train 1.32  val 1.54  199 s
```

```text
“What she don’t know whether twish out the door drink in who her looked
eyes her hand she hought into a pool old stalking at that in dispok, and she
```

This is nonsense, but look at what it learned from nothing: spaces, line length, quotation marks and many real words.

**Check yourself:** `val` is measured on the last 10% of the book, which the model never trains on. Why do we need it?

<details><summary>Answer</summary>

A model can lower the training loss by memorising. The held-back part shows whether it learned something general. When `train` keeps falling and `val` stops falling, the model has begun to overfit.

</details>

**If you are stuck:** If the first 200 steps take more than two minutes, set `STEPS = 1000` and `"context": 32`. If you see `size mismatch` when sampling, you changed `model.py` after training, so train again.

---

## Day 6: Change one thing (1 h 45 min)

**Goal:** Run a fair experiment: one change, one comparison.

**Must do:** The lab below.

**Do this:**

1. Pick **one** row and write your guess before you run it.

| Change in `train.py` | Question |
|---|---|
| `"context": 8` | What happens when the model sees only 8 characters? |
| `"width": 32` | Is a much smaller model much worse? |
| `LEARNING_RATE = 1e-1` | What do steps that are 100 times bigger do? |
| `STEPS = 5000` | When does the `val` loss stop getting better? |
| Another [Gutenberg](https://www.gutenberg.org/) book in `prepare.py` | Does it copy the new style? |

2. Change `NAME` as well, for example to `"context8"`, so that you keep your first model.
3. Train, then sample with `uv run python sample.py context8`.
4. Fill in the table. Use the losses from the same step number for both runs.

| Run | What I changed | Steps | Train loss | Val loss | Seconds |
|---|---|---|---|---|---|
| base | nothing | `__` | `__` | `__` | `__` |
| `__` | `__` | `__` | `__` | `__` | `__` |

5. Save two samples from each model in `samples.md`.

**Check it worked:** Your table has two full rows, and you can say in one sentence whether your guess was right.

**Check yourself:** Your friend changes the width, the learning rate and the book together, and the loss goes down. What has your friend learned?

<details><summary>Answer</summary>

Very little. Any of the three could be the reason. Losses on different books cannot be compared at all, because some books are easier to predict.

</details>

**A rule about data:** use books, or text that you wrote yourself. Do not train on private messages or on posts copied from a website. A model can repeat its training text, and you are going to publish this repo.

---

## Day 7: Test, finish and write (1 h 30 min)

**Goal:** A tidy repo, and proof that your model does not cheat.

**Do this:**

1. Add this test, and run `uv run pytest`. The second test changes only the last token, then checks that the earlier answers stay the same.

   **`test_model.py`**

   ```python
   import torch

   from model import MiniGPT


   def test_one_score_for_every_possible_next_token():
       model = MiniGPT(vocab_size=75)
       ids = torch.randint(75, (2, 5))
       assert model(ids).shape == (2, 5, 75)


   def test_the_model_cannot_see_the_future():
       model = MiniGPT(vocab_size=75)
       a = torch.tensor([[1, 2, 3, 4]])
       b = torch.tensor([[1, 2, 3, 9]])                    # only the last token is different
       assert torch.allclose(model(a)[:, :3], model(b)[:, :3], atol=1e-5)
       assert not torch.allclose(model(a)[:, 3], model(b)[:, 3], atol=1e-5)
   ```

2. Add a line with `*.pt` to `.gitignore`, so that model files stay on your computer.
3. Write the README: which book, the settings, the number of parameters, the training time, your loss chart, your Day 6 table, and one honest sentence about the quality of the writing.
4. Push to a GitHub repo called `mini-gpt`.
5. Close everything and draw one transformer block from memory. Then write five sentences about this week.

**Check it worked:** `pytest` ends with `2 passed`, and your drawing has attention, the small network, and two "add" arrows.

### What newer models change

The block you built is close to GPT-2, from 2019. Newer models keep the plan and swap some parts:

| Name | In one line |
|---|---|
| RoPE | Shows position by rotating the query and key vectors, in place of a table of places. |
| GQA | Several query heads share one set of keys and values, which saves memory. |
| RMSNorm | A simpler and cheaper version of the norm step. |
| SwiGLU | The small network gets a "gate" that controls how much passes through. |
| MoE | Many small networks sit side by side, and each token uses only a few. |

For example, [Raschka's comparison](https://magazine.sebastianraschka.com/p/the-big-llm-architecture-comparison) says that DeepSeek V3 has 671 billion weights, but uses about 37 billion of them for each token. Not every model makes the same choices, and companies with closed models often do not publish theirs.

---

## The build: `mini-gpt`

**Basic version** (Core)

- Trains on one public-domain book, on a laptop.
- Saves a loss chart and at least four samples.
- Compares two runs that differ in one setting.
- Has 2 passing tests and a README.

```text
mini-gpt/
  prepare.py
  model.py
  train.py
  sample.py
  test_model.py
  samples.md
  loss_base.png
  README.md
```

**Stretch version** (Go further)

- **Build it again with a teacher.** [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY), Andrej Karpathy, 1 h 56 min. Type along with him. If you watch only one long video this month, choose this one.
- **Swap in GQA.** Read [this guide](https://sebastianraschka.com/llms-from-scratch/ch04/04_gqa/) by Sebastian Raschka. Then change your 4 key and value heads to 2. Compare the number of parameters and the loss.
- **Swap in RMSNorm or RoPE.** Change one at a time, and measure each one.
- **A longer run on a free GPU.** Use Path B, with `"width": 384`, 6 layers, 6 heads, `"context": 256` and 5,000 steps. You must move the model, the batches, `places` and `future` to the GPU with `.to("cuda")`. We have not tested this step on Colab. If it fails, open an issue.
- **Read cleaner code.** [nanoGPT](https://github.com/karpathy/nanoGPT) has one short `model.py`. Its author now calls the repo old and deprecated, but the file is still good to read. Its successor, [nanochat](https://github.com/karpathy/nanochat), goes from a tokenizer to a chat model. Its main run needs a rented machine with 8 large GPUs, so read it and do not run it.
- **Read the paper.** [Attention Is All You Need](https://arxiv.org/abs/1706.03762), from 2017. Section 3 will now look familiar.

## You are done when

- [ ] `attention.py` gives the numbers that you worked out on paper.
- [ ] Your copy of `microgpt.py` has your own comment beside each of the six parts.
- [ ] `loss_base.png` shows a loss that goes down.
- [ ] Your README has a table with two runs that differ in one setting.
- [ ] `uv run pytest` shows 2 passing tests.
- [ ] You can draw one block without looking.
- [ ] `mini-gpt` is on GitHub, without private text in it.

## Common mistakes

1. **Only watching.** The videos feel clear while you watch. You find the gaps when you type the code.
2. **Trying to make a good chatbot.** This model has under 1 million weights. It is for learning how things work, not for answering questions.
3. **Getting lost in the calculus.** You do not need to work out `backward()` by hand. You do need the shape of every tensor.
4. **Changing several things together.** Change one, measure, then change the next.

---

Checked: December 2026. Next check due: June 2027.

← [Week 1: Tokens and Embeddings](./WEEK-01.md) · [All weeks](../README.md) · [Week 3: Run Open Models and Choose One](./WEEK-03.md) →
