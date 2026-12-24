# Week 1: Tokens and Embeddings

> Month 1: Foundations · about 12 hours · Build: `token-budget`

## In plain words

A language model does not read letters or words. It reads small pieces of text called tokens, and each token is a number. Think of a tailor who cuts cloth into pieces before sewing: the way the cloth is cut decides how much work follows. This week you cut text into tokens yourself. Then you turn whole sentences into lists of numbers, so a computer can compare their meaning.

## What you will learn

- Explain what a token is, and count the tokens in any text.
- Show how a computer stores letters from any language as bytes.
- Build a tiny tokenizer that learns its own tokens.
- Measure how many more tokens your own language needs than English.
- Compare the meaning of two sentences with vectors and a dot product.
- Estimate what it would cost to send a file to a paid model.

## Why it matters

Model companies charge by the token. Every model also has a limit on how many tokens it can read at once. Some odd mistakes, such as miscounting letters, begin with the way text is cut. Embeddings, the second half of this week, are the base of the document search you build in Week 5.

## Before you start

- **What you need to know:** functions, lists, dictionaries, loops, files, `pytest` and `uv`. If one of these is new, do [Phase 0](../PHASE-0.md) first. From Class 12 maths you need the dot product of two vectors.
- **Rule for this month:** AI may explain and give hints, but it may not write your project code. See [the rules](../TOOLS.md#rules-for-using-ai-while-you-learn).
- **What to install:** see Day 1. Expect a download of a few hundred MB, and about 1.5 GB of free disk space.
- **Cost:** 0. No account and no API key.
- **Hardware:** Path A, laptop only. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| Token | A small piece of text, often part of a word; models read and write tokens. |
| Tokenizer | The tool that cuts text into tokens. |
| Byte | A number from 0 to 255; computers store all text as bytes. |
| BPE (byte-pair encoding) | Build tokens by joining the most common neighbouring pair, many times. |
| Vocabulary | The full list of tokens a model knows. |
| Embedding | A list of numbers that stands for the meaning of a text. |
| Cosine similarity | How closely two lists of numbers point the same way; 1 means the same direction. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: What a model reads (1 h 45 min)

**Goal:** See text turn into tokens, and compare your language with English.

**Must do:** [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs), video by 3Blue1Brown, 8 min. It shows the whole idea of a language model in pictures, with no code.

**Do this:**

1. Go to your `ai-course` folder. All your projects sit side by side in it, never one inside another. See [how to start a project](../TOOLS.md#5-start-a-project).
   - If your terminal is still inside a Phase 0 project, type `cd ..` to go up.
   - No such folder yet? Open a new terminal. Make the folder with `mkdir ai-course`, then type `cd ai-course`.

   Check with `pwd` that the path ends in `ai-course`.
2. Make the project. `--no-package` keeps the folder simple.

   ```bash
   uv init --no-package --python 3.12 token-budget
   cd token-budget
   ```

   Then open the new `token-budget` folder in VS Code with **File > Open Folder**, so that your files and your terminal are in the right place.

3. **Linux only:** open `pyproject.toml` and paste this at the end. Without it, Linux downloads several GB of graphics card files that you do not need. On Windows and Mac, skip this step.

   ```toml
   [[tool.uv.index]]
   name = "pytorch-cpu"
   url = "https://download.pytorch.org/whl/cpu"
   explicit = true

   [tool.uv.sources]
   torch = { index = "pytorch-cpu" }
   ```

4. Install the libraries. Watch the video while this runs.

   ```bash
   uv add torch tiktoken transformers sentence-transformers pytest
   ```

5. Open [The Tokenizer Playground](https://huggingface.co/spaces/Xenova/the-tokenizer-playground). It runs in your browser and colours each token. Choose the GPT-4 tokenizer.
6. Type each of these, and write down the number of tokens:
   - `Where is the nearest railway station?`
   - the same sentence in your own language
   - `1234567890123`
   - `strawberry`
7. Now choose the Gemma tokenizer and type the first two sentences again.

| Text | GPT-4 tokens | Gemma tokens |
|---|---|---|
| English sentence | `__` | `__` |
| Same sentence, my language | `__` | `__` |

**Check it worked:** The table has four numbers in it.

**Check yourself:** You ask a model how many times the letter "r" appears in "strawberry". Why might it get this wrong?

<details><summary>Answer</summary>

The model never sees the ten letters. It sees one or a few tokens, and each token is only a number to it. It has to remember how a token is spelled.

</details>

**If you are stuck:** If `uv` is "not found", go back to [set up your computer](../TOOLS.md#set-up-your-computer). If the playground stays empty, wait a minute for it to load, or try another browser.

**A small job for today:** Did you skip Phase 0? Then make a free [Hugging Face](https://huggingface.co/join) account now and confirm your email. In Week 8 you can use it to put an app online for free, but [the account must be more than 30 days old](https://huggingface.co/docs/hub/spaces-zerogpu). Read [accounts and age rules](../TOOLS.md#accounts-age-and-money) first. You do not need this account to finish Week 1.

---

## Day 2: Bytes, and joining pairs on paper (1 h 45 min)

**Goal:** Learn how text is stored, then do the main tokenizer idea by hand.

**Must do:** [Byte-Pair Encoding tokenization](https://huggingface.co/learn/llm-course/chapter6/5), Hugging Face LLM Course, 25 min. Stop at the heading "Implementing BPE", where the long code starts. It is a second example of what you do on paper below.

**First idea: a computer stores only numbers.** The rule that turns letters into bytes is called UTF-8. English letters need one byte. Many other letters need more.

| Character | Bytes | How many |
|---|---|---|
| A | 65 | 1 |
| é | 195, 169 | 2 |
| न | 224, 164, 168 | 3 |
| 🙂 | 240, 159, 153, 130 | 4 |

**Second idea: join what is common.** If you write "thank you" fifty times a day, you invent a short sign for it. BPE does the same. It finds the most common neighbouring pair, gives it one new sign, and repeats.

**Do this:**

1. Start Python with `uv run python` and check the table yourself:

   ```python
   >>> list("न".encode("utf-8"))
   [224, 164, 168]
   ```

2. Try three characters from your own language. Then type `exit()`.
3. On paper, write `a a a b d a a a b a c`. That is 11 pieces.
4. Count each neighbouring pair. `aa` appears 4 times (overlaps count), and `ab` appears 2 times.
5. Replace each `aa`, reading from the left, with a new sign `Z`.
6. Count again, and join the most common pair again. If two pairs are equal, take the one that comes first.
7. Do this once more, so you have made three joins.

**Check it worked:** Compare with this.

<details><summary>Answer</summary>

| Step | Join | Result | Pieces |
|---|---|---|---|
| Start | | `a a a b d a a a b a c` | 11 |
| 1 | `aa` becomes `Z` | `Z a b d Z a b a c` | 9 |
| 2 | `Za` becomes `Y` | `Y b d Y b a c` | 7 |
| 3 | `Yb` becomes `X` | `X d X a c` | 5 |

In step 2, `Za` and `ab` both appear twice. If you chose `ab`, you still end with 5 pieces.

</details>

**Check yourself:** A tokenizer learned its joins mostly from English text. Why would a Hindi sentence need more tokens?

<details><summary>Answer</summary>

There are two reasons. Hindi letters start as three bytes each. Also, Hindi pairs were rare in the training text, so few of them were joined.

</details>

**Go further (optional):**
- [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE), Andrej Karpathy, 2 h 14 min. The part from 23:50 to 57:35 covers exactly Days 2 and 3, line by line in code.
- [Language Model Tokenizers Introduce Unfairness Between Languages](https://arxiv.org/abs/2305.15425), paper. Read the first page to see how large the gap was in 2023.

---

## Day 3: Write your own tokenizer (1 h 45 min)

**Goal:** Turn yesterday's paper steps into Python.

**Must do:** No video today. Read the box below, then write the code. Type it; do not paste it.

### Short forms you will see all year

Python has short ways to write common things. Real code is full of them, and so is this course. Read this box now, for about 10 minutes. You do not have to remember it. Come back when a line looks strange.

Each pair does the same job. The short form comes first, and the long form comes after it.

```python
numbers = [3, 5, 8]
names = ["Asha", "Ravi", "Meena"]

# 1. List comprehension: build a list in one line.
doubled = [n * 2 for n in numbers]

doubled = []
for n in numbers:
    doubled.append(n * 2)

# 2. With an if at the end: keep only the items that pass a test.
big = [n for n in numbers if n > 4]

big = []
for n in numbers:
    if n > 4:
        big.append(n)

# 3. Dictionary comprehension: build a dictionary in one line.
squares = {n: n * n for n in numbers}

squares = {}
for n in numbers:
    squares[n] = n * n

# 4. A loop inside any() or sum().
#    any: is the test true for at least one item? sum: add up all the results.
has_big = any(n > 4 for n in numbers)
total = sum(n * 2 for n in numbers)

has_big = False
total = 0
for n in numbers:
    if n > 4:
        has_big = True
    total = total + n * 2

# 5. zip: walk through two lists side by side.
for name, n in zip(names, numbers):
    print(name, n)

for i in range(len(numbers)):
    print(names[i], numbers[i])

# 6. enumerate: get the position and the item together.
for i, name in enumerate(names):
    print(i, name)

i = 0
for name in names:
    print(i, name)
    i = i + 1
```

These have no loop in them:

| Short form | Meaning | Example |
|---|---|---|
| `f"{x:.2f}"` | Text with the value of `x` in it, shown with 2 decimals. The long form is `format(x, ".2f")`. | If `x` is 3.14159, you get `3.14`. |
| `f"{name:<16}"` | Add spaces on the right, up to 16 characters, so that columns line up. `>10` adds them on the left. A comma, as in `{x:,}`, writes `1,000` for 1000. | `"Asha"` becomes `"Asha"` and 12 spaces. |
| `sys.argv` | The list of words that you typed after `python`. Counting starts at 0, and number 0 is the file name. | For `python token_budget.py samples`, `sys.argv[1]` is `"samples"`. |
| `if __name__ == "__main__":` | Run the lines below only when you start this file yourself, not when another file imports it. | A test can import your functions without starting the whole program. |

**Try it (2 min):** Write this line as a normal loop: `lengths = [len(word) for word in ["I", "like", "cricket"]]`. Print `lengths`. You should see `[1, 4, 7]`.

<details><summary>Answer</summary>

```python
lengths = []
for word in ["I", "like", "cricket"]:
    lengths.append(len(word))
print(lengths)
```

</details>

### Now the tokenizer

**Do this:**

1. Make the file below. Three functions are complete. Two are for you.

   **`bpe.py`**

   ```python
   """bpe.py: a tiny tokenizer. It learns by joining the most common pair."""


   def count_pairs(ids):
       """Count how often each neighbouring pair appears."""
       counts = {}
       for pair in zip(ids, ids[1:]):         # ids[1:] is ids without its first item
           counts[pair] = counts.get(pair, 0) + 1
       return counts


   def merge(ids, pair, new_id):
       """Return a new list where every `pair` is replaced by `new_id`."""
       # TODO 1: walk through ids with a while loop.
       # If this item and the next one make the pair, add new_id and move 2 places.
       # If not, add this item and move 1 place.


   def train(text, num_merges):
       """Learn joins from a text. Returns a dictionary: {pair: new_id}."""
       ids = list(text.encode("utf-8"))
       merges = {}
       for step in range(num_merges):
           counts = count_pairs(ids)
           if not counts:
               break
           best = max(counts, key=counts.get)  # the pair with the highest count
           merges[best] = 256 + step           # 0 to 255 are already used by the bytes
           ids = merge(ids, best, 256 + step)
       return merges


   def encode(text, merges):
       """Text to token numbers."""
       # TODO 2: turn the text into a list of bytes, as train() does.
       # Then apply every merge, in the order it was learned.


   def decode(ids, merges):
       """Token numbers back to text."""
       pieces = {i: bytes([i]) for i in range(256)}       # form 3 in the box: number -> its byte
       for (left, right), new_id in merges.items():       # a new piece is two older ones, joined
           pieces[new_id] = pieces[left] + pieces[right]
       return b"".join(pieces[i] for i in ids).decode("utf-8")     # glue the bytes, then read as text
   ```

2. Work on the two TODOs for at least 20 minutes before you open the answer.
3. Make this file and run it with `uv run python try_bpe.py`.

   **`try_bpe.py`**

   ```python
   from bpe import count_pairs, decode, encode, merge, train

   ids = list("aaabdaaabac".encode("utf-8"))
   print(ids)
   print(count_pairs(ids))
   print(merge(ids, (97, 97), 256))

   merges = train("the cat sat on the mat. the cat ran.", 10)
   for text in ["the cat", "नमस्ते 🙂"]:
       tokens = encode(text, merges)
       same = decode(tokens, merges) == text
       print(len(text.encode("utf-8")), "bytes ->", len(tokens), "tokens. Same text back?", same)
   ```

**Check it worked:** You should see exactly this.

```text
[97, 97, 97, 98, 100, 97, 97, 97, 98, 97, 99]
{(97, 97): 4, (97, 98): 2, (98, 100): 1, (100, 97): 1, (98, 97): 1, (97, 99): 1}
[256, 97, 98, 100, 256, 97, 98, 97, 99]
7 bytes -> 2 tokens. Same text back? True
23 bytes -> 23 tokens. Same text back? True
```

<details><summary>Answer to the two TODOs</summary>

```python
def merge(ids, pair, new_id):
    """Return a new list where every `pair` is replaced by `new_id`."""
    result = []
    i = 0
    while i < len(ids):
        if i < len(ids) - 1 and (ids[i], ids[i + 1]) == pair:
            result.append(new_id)
            i += 2
        else:
            result.append(ids[i])
            i += 1
    return result


def encode(text, merges):
    """Text to token numbers."""
    ids = list(text.encode("utf-8"))
    for pair, new_id in merges.items():
        ids = merge(ids, pair, new_id)
    return ids
```

</details>

**Check yourself:** Why did the second text stay at 23 tokens?

<details><summary>Answer</summary>

The training text was English. No pair from it appears in the Hindi word or the emoji, so nothing was joined. The text still comes back perfectly, because every byte is in the vocabulary.

</details>

**If you are stuck:** `IndexError` means your loop looked at `ids[i + 1]` after the last item. Check `i < len(ids) - 1` first. `'NoneType' object is not subscriptable` or `is not iterable` means a TODO does not return anything yet. `None` is what Python gives back when a function has no `return`.

---

## Day 4: Real tokenizers (1 h 45 min)

**Goal:** Measure real tokenizers in code, and see where they help or hurt.

**Must do:** The lab below. `tiktoken` is OpenAI's tokenizer library. `transformers` loads the tokenizer of almost any open model.

**Do this:**

1. Make this file. Put your own language in the second line of `texts`.

   **`compare.py`**

   ```python
   import tiktoken
   from transformers import AutoTokenizer

   texts = {
       "English": "Where is the nearest railway station?",
       "Hindi": "सबसे नज़दीकी रेलवे स्टेशन कहाँ है?",
       "Python": "def add(a, b):\n    return a + b\n",
       "Number": "1234567890123",
   }

   tokenizers = {
       "gpt2 (oldest)": tiktoken.get_encoding("gpt2"),
       "cl100k (GPT-4)": tiktoken.get_encoding("cl100k_base"),
       "o200k (newest)": tiktoken.get_encoding("o200k_base"),
       "Qwen lab model": AutoTokenizer.from_pretrained("Qwen/Qwen2.5-Coder-0.5B-Instruct"),
   }

   for name, tokenizer in tokenizers.items():
       counts = {label: len(tokenizer.encode(text)) for label, text in texts.items()}
       print(f"{name:<16}", counts)

   o200k = tokenizers["o200k (newest)"]
   print([o200k.decode([i]) for i in o200k.encode(texts["Number"])])
   ```

2. Look at the line that begins with `counts =`. It is form 3 in the Day 3 box. Say its long form aloud.
3. Run it with `uv run python compare.py`. The first run downloads small vocabulary files, so it needs the internet.

**Check it worked:** With the four texts above, we got this:

```text
gpt2 (oldest)    {'English': 7, 'Hindi': 56, 'Python': 16, 'Number': 6}
cl100k (GPT-4)   {'English': 7, 'Hindi': 37, 'Python': 12, 'Number': 5}
o200k (newest)   {'English': 7, 'Hindi': 11, 'Python': 12, 'Number': 5}
Qwen lab model   {'English': 7, 'Hindi': 33, 'Python': 12, 'Number': 13}
['123', '456', '789', '012', '3']
```

Read the Hindi column. The oldest tokenizer needs eight times as many tokens as for English. The newest of the three needs far fewer, but still more than English. Newer tokenizers are fairer, and the gap is not zero. This is one sentence, so your numbers will differ.

4. Write two sentences: how many times more tokens does your language need than English, in the oldest and in the newest tokenizer?

**About the Qwen model:** we use this small open model again in Weeks 3, 9, 10 and 11. It is from 2024. We chose it because its design is plain and it runs on an ordinary laptop.

**Check yourself:** Look at how `o200k` cuts the long number. Why could this make adding two long numbers harder for a model?

<details><summary>Answer</summary>

We add from the right, digit by digit. The model sees chunks of three digits counted from the left, so the last chunk is only `3`. In two numbers of different length, the chunks do not line up. Many models have learned to work around this, but it makes the task harder.

</details>

**If you are stuck:** A warning about "unauthenticated requests" is harmless. It means that you are not logged in to Hugging Face.

**Go further (optional):**
- [SolidGoldMagikarp](https://www.lesswrong.com/posts/aPeJE8bSo6rAFoLqg/solidgoldmagikarp-plus-prompt-generation), article. The strange story of a token that broke a model. Try it: `" SolidGoldMagikarp"`, with a space in front, is 1 token in `gpt2` and 5 in `o200k_base`.
- [Fishing for Magikarp](https://arxiv.org/abs/2405.05417), paper by Land and Bartolo. It shows how to search for such broken tokens in any model.

---

## Day 5: From text to meaning (1 h 45 min)

**Goal:** Turn sentences into vectors and measure how close their meanings are.

**Must do:** [Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M), 3Blue1Brown, only 12:27 to 20:22 (8 min). It shows words as arrows in space, which is today's whole idea.

**The idea.** On a map, two numbers tell you where a town is, and close numbers mean close towns. An embedding does this for meaning, with a few hundred numbers in place of two. To compare two embeddings, we use the angle between them. You know the formula from Class 12:

cos θ = (a · b) / (|a| |b|)

**Do this:**

1. By hand, find cos θ for a = (3, 4) and b = (4, 3). Then for (3, 4) and (6, 8). Then for (3, 4) and (−4, 3).
2. Check your work with code.

   **`cosine.py`**

   ```python
   import numpy as np


   def cosine(a, b):
       """1 = same direction, 0 = nothing in common."""
       return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))


   print(round(cosine([3, 4], [4, 3]), 2))
   print(round(cosine([3, 4], [6, 8]), 2))
   print(round(cosine([3, 4], [-4, 3]), 2))
   ```

3. Now use a real embedding model. [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) is a small, free model that turns a sentence into 384 numbers. It downloads about 90 MB the first time.

   **`similarity.py`**

   ```python
   from sentence_transformers import SentenceTransformer

   model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
   sentences = [
       "How do I sort a list in Python?",
       "What is the way to put a Python array in order?",
       "How do I bake bread at home?",
       "The train leaves at six in the evening.",
   ]
   vectors = model.encode(sentences)
   print("shape:", vectors.shape)
   print(model.similarity(vectors, vectors).numpy().round(2))
   ```

4. Change the list to `"The exam was easy."`, `"The exam was not easy."` and `"I found the test simple."`. Guess the numbers before you run it.

**Check it worked:** Step 2 prints `0.96`, `1.0` and `0.0`. Step 3 prints `shape: (4, 384)` and a 4 × 4 table. The two Python questions score about 0.62 with each other and about 0.04 or less with the other two.

**Check yourself:** In step 4, which pair scored highest, and why is that a danger?

<details><summary>Answer</summary>

"The exam was easy" and "The exam was not easy" scored 0.92 for us. "I found the test simple" scored only 0.53 with the first one, although it means the same. Embeddings are good at "same topic". They are weak at "not". Remember this in Week 5: a close match is not always a correct match.

</details>

**If you are stuck:** This model learned mainly from English, so other languages score badly. For many languages, see the options in [Models](../TOOLS.md#models).

**Go further (optional):** [Introducing RTEB](https://huggingface.co/blog/rteb), article, 10 min. It explains why public scoreboards for embedding models can mislead, and how private test data helps.

---

## Day 6: Build `token-budget` (1 h 45 min)

**Goal:** A program that counts the tokens in a file or folder.

**Must do:** The build. Read the whole file once before you type anything. `any`, `sys.argv` and `__name__` are in the Day 3 box.

**Do this:**

1. Delete `main.py`. Make a folder `samples` with two or three short text files. Use one in English, one in your language and one Python file.
2. Make the file below and complete the three TODOs.

   **`token_budget.py`**

   ```python
   """token_budget.py: count tokens in a file or folder and estimate the cost."""
   import json
   import sys
   from pathlib import Path

   import tiktoken

   ENDINGS = [".txt", ".md", ".py", ".json"]
   encoder = tiktoken.get_encoding("o200k_base")


   def count_tokens(text):
       """How many tokens is this text?"""
       # TODO 1: one line. Use encoder.encode(text, disallowed_special=()).


   def cost_usd(tokens, price_per_million):
       """What do these tokens cost, in US dollars?"""
       # TODO 2: one line. The price is for 1,000,000 tokens.


   def find_files(path):
       """One file gives a list of one. A folder gives every text file inside it."""
       path = Path(path)
       if path.is_file():
           return [path]
       files = []
       for file in sorted(path.rglob("*")):
           hidden = any(part.startswith(".") for part in file.relative_to(path).parts)
           # TODO 3: add file to files if it is a file, its suffix is in ENDINGS,
           # and it is not hidden. (.venv is hidden, and holds thousands of files.)
       return files


   def main():
       if len(sys.argv) != 2:
           print("Use it like this: uv run python token_budget.py samples")
           return
       files = find_files(sys.argv[1])
       if not files:
           print("No text files found. Check the path.")
           return

       total = 0
       for file in files:
           tokens = count_tokens(file.read_text(encoding="utf-8", errors="replace"))
           total += tokens
           print(f"{str(file):<30}{tokens:>10,}")
       print(f"{'TOTAL':<30}{total:>10,}")

       prices = json.loads(Path("prices.json").read_text(encoding="utf-8"))
       for model, price in prices.items():
           print(f"Reading this once with {model}: ${cost_usd(total, price):.6f}")


   if __name__ == "__main__":
       main()
   ```

3. Make `prices.json`. Prices change often, so they live in their own file. Copy two model names and their **input** prices for 1 million tokens from [Models](../TOOLS.md#models), and replace the zeros.

   **`prices.json`**

   ```json
   {
     "a cheap model": 0.0,
     "a strong model": 0.0
   }
   ```

4. Run `uv run python token_budget.py samples`.

**Check it worked:** You see one line for each file, a total and two costs.

<details><summary>Answer to the three TODOs</summary>

```python
# TODO 1
return len(encoder.encode(text, disallowed_special=()))

# TODO 2
return tokens / 1_000_000 * price_per_million

# TODO 3
if file.is_file() and file.suffix in ENDINGS and not hidden:
    files.append(file)
```

</details>

**Check yourself:** A file has 2,000 tokens. The price is 1 dollar for 1 million tokens. You send the file 500 times. What does it cost?

<details><summary>Answer</summary>

2,000 × 500 = 1,000,000 tokens, so 1 dollar. The model's answers cost extra, and answers usually have a higher price for each token.

</details>

**If you are stuck:** An error with `NoneType` in it means a TODO does not return anything yet. With `+=` in the message, look at TODO 1. With `__format__`, look at TODO 2. "No text files found" means that the path is wrong, or that TODO 3 is not finished.

**An honest limit:** `o200k_base` is an OpenAI tokenizer from 2024. We did not find a public statement that OpenAI's newest models still use it, and other companies use their own. Treat your number as an estimate.

---

## Day 7: Test, finish and write (1 h 30 min)

**Goal:** Tests pass, the project is on GitHub, and you have checked your own understanding.

**Do this:**

1. Make the test file. The first two tests are ready. Write the third yourself.

   **`test_token_budget.py`**

   ```python
   from bpe import decode, encode, train
   from token_budget import cost_usd, count_tokens


   def test_decode_undoes_encode():
       merges = train("the cat sat on the mat", 5)
       text = "the cat नमस्ते 🙂"
       assert decode(encode(text, merges), merges) == text


   def test_empty_text_has_no_tokens():
       assert count_tokens("") == 0


   # Test 3 (yours): 1,000,000 tokens at 0.5 dollars per million must cost 0.5 dollars.
   ```

2. Run `uv run pytest`. All three should pass.
3. In `README.md`, write what the project does, how to run it, one example output, and your language table from Day 4.
4. Commit, and push to a new GitHub repo called `token-budget`.
5. Close this page and write five sentences from memory: what a token is, how BPE learns, what an embedding is, what surprised you, and what is still unclear.

**Check it worked:** `pytest` ends with `3 passed`, and you can open your repo in a browser.

---

## The build: `token-budget`

**Basic version** (Core)

- Counts tokens in one file or a folder.
- Estimates the cost with prices from `prices.json`.
- Includes your own `bpe.py`.
- Has 3 passing tests and a README.

```text
token-budget/
  bpe.py
  token_budget.py
  test_token_budget.py
  prices.json
  compare.py
  similarity.py
  samples/
  README.md
```

Example output. Yours will differ. (The prices here are still zero.)

```text
samples/code.py                       12
samples/english.txt                    7
samples/hindi.txt                     11
TOTAL                                 30
Reading this once with a cheap model: $0.000000
Reading this once with a strong model: $0.000000
```

**Stretch version** (Go further)

- **Split first, then join.** Real GPT tokenizers cut text into words, numbers and spaces with a pattern before they join pairs. Follow the [minbpe exercise](https://github.com/karpathy/minbpe/blob/master/exercise.md) and build a `RegexTokenizer` class. You will need `uv add regex`, because Python's own `re` module cannot read the pattern. Goal: match `cl100k_base` on three sentences.
- If you get stuck there, read [BPE Tokenizer From Scratch](https://sebastianraschka.com/blog/2025/bpe-from-scratch.html) by Sebastian Raschka. It explains the same algorithm in a different style.
- Add `--compare`, which shows two tokenizers side by side, and `--rare`, which lists the longest tokens that appear in a folder.
- If you have a paid key, get exact counts from the provider ([OpenAI](https://developers.openai.com/api/docs/guides/token-counting), [Claude](https://platform.claude.com/docs/en/build-with-claude/token-counting)). Report how far your estimate was from the real number.

## You are done when

- [ ] `try_bpe.py` prints the same five lines as this page.
- [ ] `decode(encode(text)) == text` is true for text in your own language.
- [ ] Your README has a table with English and one other language, for at least three tokenizers.
- [ ] `similarity.py` runs, and your notes say what the word "not" did to the score.
- [ ] `uv run pytest` shows 3 passing tests.
- [ ] `token-budget` is on GitHub with a README.
- [ ] You wrote your five sentences without looking.

## Common mistakes

1. **Thinking a token is a word.** It can be a word, part of a word, a space or a single byte. Print the pieces and look.
2. **Mixing up characters and bytes.** `len("न")` is 1, but `len("न".encode("utf-8"))` is 3. BPE works on bytes.
3. **Watching for three days and coding for none.** If `bpe.py` does not exist by the end of Day 3, stop the videos and write it.
4. **Trusting a high similarity score.** It says "same topic". It does not say "same claim", and it does not say "true".

---

Checked: December 2026. Next check due: June 2027.

← [Phase 0](../PHASE-0.md) · [All weeks](../README.md) · [Week 2: Inside the Transformer](./WEEK-02.md) →
