# Phase 0: Start From Zero

> 10 steps · about 8 hours each · about 80 hours in total · free

This part is for you if you have never written code, or if the [self-check](./PREREQUISITES.md) was too hard. At the end you will be able to write small Python programs, test them, put them on GitHub, and talk to an AI model that runs on your own laptop.

**What you need to know first:** school maths and basic computer use. Nothing else.

**How to work**
- Do the steps in order. One step a week is a good pace beside school. The times are our estimates. Nobody has timed them yet.
- In each step, do the **Must do** and the **Build**. "Optional" means optional.
- Type the code. Do not paste it. Mistakes while typing teach you a lot.
- Stop for exams. Come back to the last step you finished.

**The AI rule for Phase 0.** AI may explain, quiz you and give hints. It may not write your code. Try for 20 minutes before you ask. If you cannot explain a line, delete it and write it again. The full rule and the reason are in [TOOLS.md](./TOOLS.md#rules-for-using-ai-while-you-learn).

**You may know more than you think.** Class 12 maths has vectors, matrices, slopes and probability. AI models are built from these.

| Step | You learn | You build |
|---|---|---|
| [1](#step-1-first-lines-of-python) | What an AI model is, first Python | A program that greets you |
| [2](#step-2-choices-and-loops) | Choices, loops, first lists | A number-guessing game |
| [3](#step-3-functions-lists-and-dictionaries) | Functions, lists, dictionaries | A marks calculator |
| [4](#step-4-your-own-computer-errors-and-tests) | Set up your computer, errors, tests | The calculator with 5 tests |
| [5](#step-5-files-and-json) | Files and JSON | A quiz that saves scores |
| [6](#step-6-terminal-git-and-github) | Terminal, Git, GitHub | Your first public project |
| [7](#step-7-the-web-and-your-first-chatbot) | Web requests, a local AI model | A small chatbot |
| [8](#step-8-vectors-in-code) | Vectors and NumPy | Similarity from your own formula |
| [9](#step-9-how-machines-learn) | Loss, slope, overfitting | A line that learns to fit |
| [10](#step-10-a-page-people-can-use) | A simple web page, a taste of SQL | A chatbot page with a README |

---

## Step 1: First lines of Python

**Goal:** know what an AI chatbot does, and run your first code.

**Time:** 8 hours. Video 30 minutes with notes, lessons 6 hours, build 1.5 hours.

**Must do**
- [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) by 3Blue1Brown, 8 minutes. It shows, in pictures, how a chatbot guesses the next word. Watch it twice.
- [futurecoder](https://futurecoder.io/), the first four chapters: **The Shell**, **String Basics**, **Variables** and **For Loops**. It runs in your browser, checks your answers and gives hints. There is nothing to install. For the build below you need only the first three.

**New idea.** A *variable* is a name for a value, like a label on a box.

```python
name = "Asha"
print("Hello, " + name + "!")
```

**Build:** a program that stores your name, your class and your favourite subject, then prints three sentences about you.

**Check it worked:** change your name in one place. All three sentences should change.

**If you are stuck:** `SyntaxError` often means a missing quote mark or bracket. Look at the line in the message, and the line above it.

**Optional**
- Prefer to read? [Automate the Boring Stuff, chapter 1](https://automatetheboringstuff.com/3e/chapter1.html) covers the same ideas. The whole book is free online.
- Prefer Hindi? The [100 Days of Python Programming](https://www.youtube.com/playlist?list=PLKnIA16_Rmvb1RYR-iTA_hzckhdONtSW4) playlist is by the CampusX channel. We checked that it exists. We have not watched it.

---

## Step 2: Choices and loops

**Goal:** make a program that decides and repeats.

**Time:** 8 hours. Lessons 5 hours, build 3 hours.

**Must do**
- [futurecoder](https://futurecoder.io/), the next two chapters: **If Statements** and **Lists**. Lists is the longest chapter in the course. It also teaches `break`, which you need below. Loops are where many beginners slow down, so take your time.

**New ideas.** An `if` is a fork in the road. A loop says "do this again". These lines are new too:

```python
import random

secret = random.randint(1, 20)      # a random whole number from 1 to 20
guess = int(input("Your guess: "))  # input() gives text; int() turns it into a number
```

`while True:` repeats for ever, and `break` leaves the loop.

**Build:** a number-guessing game. The computer picks a number from 1 to 20. You guess. It says "too high", "too low" or "correct". It counts your guesses.

You can write it in the code editor inside futurecoder.

**Check it worked:** play five times. Then play the best way: guess the middle each time. You should never need more than 5 guesses. Can you say why? (Each guess removes half of the numbers.)

<details><summary>One possible answer. Open it only after you have tried.</summary>

```python
import random

secret = random.randint(1, 20)
count = 0

while True:
    guess = int(input("Your guess: "))
    count = count + 1
    if guess > secret:
        print("too high")
    elif guess < secret:
        print("too low")
    else:
        print("correct! guesses:", count)
        break
```

</details>

**If you are stuck:** if the program never stops, check that `break` is inside the `else` part. `Ctrl+C` stops a program in a terminal.

---

## Step 3: Functions, lists and dictionaries

**Goal:** split a program into small named parts, and store many values.

**Time:** 8 hours. Lessons 5.5 hours, build 2.5 hours.

**Must do**
- [futurecoder](https://futurecoder.io/), these chapters in this order: **A Bit More About Strings**, **Nested Loops**, **Functions**, **Boolean Operators** and **Dictionaries**. The strings chapter teaches f-strings, and Boolean Operators teaches `and`, `or` and `not`. The weeks use all of these. Skip the Tic Tac Toe Project, or do it later for fun. If Nested Loops takes too long, do its first page and come back later.

**New ideas.** An *f-string* puts a value inside a text: `f"Hello, {name}!"`. A *list* is a queue of values. A *dictionary* is like a phone book: look up a name, get a value. A *function* is a small machine: something goes in, something comes out.

```python
marks = {"Maths": 78, "Physics": 64, "English": 81}

def highest(marks):
    best = None
    for subject in marks:
        if best is None or marks[subject] > marks[best]:
            best = subject
    return best

print(highest(marks))
```

What does it print? Work it out on paper first, then run it.

**Build:** a marks calculator with three functions: `average(marks)`, `highest(marks)` and `grade(score)`. You choose the grade limits.

**Check it worked:** calculate the average by hand for three subjects. The program must give the same number.

**Check yourself:** what is the difference between `print` and `return`?
<details><summary>Answer</summary>

`print` shows a value on the screen. `return` hands the value back to the code that called the function, so the program can use it again.

</details>

**Optional:** [CS50P](https://cs50.harvard.edu/python/), Harvard's free Python course, weeks 0 to 2. It has clear video lectures and good exercises. It is a full course, so do not try to do both.

---

## Step 4: Your own computer, errors and tests

**Goal:** run Python on your laptop, handle a wrong input, and write tests.

**Time:** 8 hours. Setup 2 hours, reading 3 hours, build 3 hours.

**Must do**
- [Set up your computer](./TOOLS.md#set-up-your-computer), parts 1 and 2 (VS Code and uv).
- [pytest, Get Started](https://docs.pytest.org/en/stable/getting-started.html), down to "Run multiple tests". It is short, and pytest is the test tool for the whole course.

**New idea: errors.** Code can plan for a problem instead of crashing.

```python
try:
    score = int(input("Marks: "))
except ValueError:
    print("Please type a whole number.")
```

**New idea: tests.** A *test* is a small piece of code that checks other code. It is like checking your answer by putting it back into the equation.

**Do this**

1. Open a terminal in VS Code. Make one folder for the whole course, and go into it. You do this only once.

```bash
mkdir ai-course
cd ai-course
pwd
```

   `pwd` prints where you are. The address should end in `ai-course`. Write it down, so you can find the folder again.

2. Make your first project inside it:

```bash
uv init --no-package --python 3.12 marks-calculator
cd marks-calculator
uv add --dev pytest
```

3. In VS Code, use **File > Open Folder** and choose `marks-calculator`. From now on, a new terminal in this window starts in that folder.
4. Save your functions from step 3 in a file called `marks.py`, next to `pyproject.toml`. Keep only the functions in it. uv also made an example file, `main.py`. You may delete it.
5. Make a file called `test_marks.py`:

```python
from marks import average

def test_average_of_two():
    assert average({"Maths": 60, "Physics": 80}) == 70
```

6. Run it with `uv run pytest`. You should see `1 passed`.

**One rule for every project.** Projects sit beside each other in `ai-course`, never one inside another:

```text
ai-course/
  marks-calculator/
  quiz-app/          (you make this one in step 5)
```

So before each new project, go back up with `cd ..` and check with `pwd`.

**Build:** write 5 tests. Include one for an empty dictionary. What *should* the average be then? Decide, then make the code do it.

**Check it worked:** `uv run pytest` says `5 passed`. Now break your code on purpose. At least one test should fail. If none does, your tests are too weak.

**If you are stuck:** `ModuleNotFoundError: No module named 'marks'` means the two files are not in the same folder, or a file name has a typing mistake.

**Optional:** CS50P weeks 3 to 5 ([exceptions](https://cs50.harvard.edu/python/weeks/3/), libraries and [unit tests](https://cs50.harvard.edu/python/weeks/5/)) teach the same ideas on video.

---

## Step 5: Files and JSON

**Goal:** save data so it is still there tomorrow.

**Time:** 8 hours. Reading 3.5 hours, build 4.5 hours.

**Must do**
- [Automate the Boring Stuff, chapter 10](https://automatetheboringstuff.com/3e/chapter10.html), on reading and writing files. Try each example yourself.
- [Chapter 18](https://automatetheboringstuff.com/3e/chapter18.html), the JSON part only. Almost every AI tool sends and receives JSON, so you will use it every week.

**New idea.** *JSON* is a simple text format for data, with names and values. It looks a lot like a Python dictionary. Save this as `memory.py` in your `marks-calculator` folder:

```python
import json
from pathlib import Path

FILE = Path("scores.json")

def load_scores():
    if not FILE.exists():
        return []
    return json.loads(FILE.read_text(encoding="utf-8"))

def save_scores(scores):
    FILE.write_text(json.dumps(scores, indent=2, ensure_ascii=False), encoding="utf-8")

scores = load_scores()
scores.append({"name": "Asha", "score": 4})
save_scores(scores)
print(len(scores), "scores saved")
```

Run it three times with `uv run python memory.py`. The number grows, because the file remembers.

**Start a new project.** Your terminal is probably still in `marks-calculator`. First go back up to `ai-course`:

```bash
cd ..
pwd
```

The address must end in `ai-course`. If it does not, use `cd` to go there. Then:

```bash
uv init --no-package --python 3.12 quiz-app
cd quiz-app
```

Open the `quiz-app` folder in VS Code, as you did in step 4.

**Build:** a quiz app. Put 5 questions and answers in `questions.json`. The program asks them, gives a score, and adds the name and score to `scores.json`. At the end it shows the best score so far.

**Check it worked:** close everything, start again, and the old scores are still there. Then delete `scores.json`. The program must still work.

**If you are stuck:** `JSONDecodeError` means the file is not correct JSON. Common reasons are a comma after the last item, or single quotes in place of double quotes.

If uv says "Adding `quiz-app` as member of workspace", you are inside another project. Undo it before you go on. The steps are in [When something breaks](./TOOLS.md#when-something-breaks).

---

## Step 6: Terminal, Git and GitHub

**Goal:** put a project online, with its history.

**Time:** 8 hours. Terminal 2 hours, Git practice 3 hours, accounts 1 hour, build 2 hours.

**New ideas.** *Git* is like saved games for your project. Each *commit* is one save, and you can go back to it. *GitHub* is a website that keeps a copy. A *repo* is a project folder whose history Git keeps.

**Must do**
- [Learn Git Branching](https://learngitbranching.js.org/), the first "Introduction Sequence". It is a game with pictures, so you can see what each command does.
- Make your GitHub account first (below). Then do part 3 of [Set up your computer](./TOOLS.md#set-up-your-computer). **Set your private noreply email before your first commit.** Your commits are public.

**Practise these terminal commands**

These work on Mac, on Linux and in Windows PowerShell:

| Do this | Type this |
|---|---|
| Where am I? | `pwd` |
| What is in this folder? | `ls` |
| Go into a folder | `cd quiz-app` |
| Go up one folder | `cd ..` |
| Make a folder | `mkdir test` |
| Show a file | `cat README.md` |
| Stop a running program | press `Ctrl+C` |

**Make two free accounts**
1. **GitHub**: [create an account](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github). Do not use your full birth date or school name in your username.
2. **Hugging Face**: [sign up](https://huggingface.co/join) and **confirm your email today**. A free account must be more than 30 days old before it can host an app in Week 8, so the clock should start now.

Both allow ages 13 and up. See [accounts, age and money](./TOOLS.md#accounts-age-and-money).

**Build:** publish the quiz app.

1. Write a `README.md` with three parts: what it does, how to run it, one thing you learned.
2. Some files should never go online. Open the file `.gitignore`, or make it if it is missing. Check that it has these three lines, and add the ones that are not there:

```text
.venv/
__pycache__/
scores.json
```

   The last line keeps the names of your players private.
3. Save your work in Git. `git init` makes the folder a repo. It does no harm if it is one already.

```bash
git init
git add .
git status
git commit -m "First working quiz app"
```

   Read the list from `git status` before you commit. `scores.json` must not be in it.
4. In VS Code press `Ctrl+Shift+P` (Mac: `Cmd+Shift+P`), type **Publish to GitHub**, sign in, and choose a public repository. VS Code has a [short guide](https://code.visualstudio.com/docs/sourcecontrol/quickstart) if you need it.
5. Change one line, then save again and send it:

```bash
git add .
git commit -m "Make the welcome message clearer"
git push
```

**Check it worked:** open your GitHub page in a private browser window. You should see your files, your README and two or more commits. Look at a commit and check that your real email is not shown.

**If you are stuck:** "Please tell me who you are" means Git does not know your name and email yet. Go back to part 3 of the setup.

**Optional:** [The Missing Semester 2026](https://missing.csail.mit.edu/2026/) from MIT, lectures on the shell and on version control. Free videos and notes. They move fast, so use them when you want more depth. On Windows they need a Linux layer called WSL.

---

## Step 7: The web and your first chatbot

**Goal:** ask another program for data, then talk to an AI model on your own laptop.

**Time:** 8 hours. Web requests 2.5 hours, Ollama 1.5 hours, build 4 hours.

**Must do**
- [Requests, Quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/), from the top to "JSON Response Content". This library lets Python open web addresses.
- Part 4 of [Set up your computer](./TOOLS.md#set-up-your-computer) (Ollama). The download is large, so start it first and read while it runs.

**New idea.** An *API* is a fixed way for one program to ask another for something. Think of ordering at a counter: you ask in the right form, and you get your order. This one gives the weather. It is free and needs no account:

```python
import requests

url = "https://api.open-meteo.com/v1/forecast"
question = {"latitude": 28.6, "longitude": 77.2, "current": "temperature_2m"}

reply = requests.get(url, params=question, timeout=20)
reply.raise_for_status()
data = reply.json()
print("Temperature in Delhi now:", data["current"]["temperature_2m"], "°C")
```

To try it, make a new project. First go back to your `ai-course` folder with `cd ..`, and check with `pwd`. Then:

```bash
uv init --no-package --python 3.12 weather
cd weather
uv add requests
```

Save the code as `weather.py` and run it with `uv run python weather.py`. Then change the two numbers to a big city near you.

**Build:** a chatbot in about 25 lines.

1. Go back to `ai-course` with `cd ..`, and check with `pwd`. Then start the project:

```bash
uv init --no-package --python 3.12 first-chatbot
cd first-chatbot
uv add openai
```

2. Copy `llm.py` from [TOOLS.md](./TOOLS.md#the-llmpy-helper). This one file you may copy. Run `uv run python llm.py` and wait for a greeting.
3. Write `chatbot.py`:

```python
from llm import chat

messages = [{"role": "system", "content": "You are a friendly study helper. Use short sentences."}]

while True:
    text = input("You: ").strip()
    if text == "bye":
        break
    if not text:
        continue                 # nothing typed: go back to the top of the loop
    messages.append({"role": "user", "content": text})
    try:
        reply = chat(messages)
    except Exception as error:
        print("Something went wrong:", error)
        messages.pop()
        continue
    answer = reply.choices[0].message.content
    messages.append({"role": "assistant", "content": answer})
    print("Bot:", answer)
```

   Run it with `uv run python chatbot.py`. Type `bye` to stop.

4. Change the system message. Make it a quiz master, or a strict English teacher.

**Check it worked:** tell it your name. Ask two questions later, "What is my name?" It should know.

**Check yourself:** how does it remember your name?
<details><summary>Answer</summary>

The model itself remembers nothing. Your program sends the whole `messages` list again each time. Delete the line that adds the assistant's answers, or start the program again, and see what changes.

</details>

**Be careful:** the model can be wrong and still sound sure. Ask it about your own town and check two facts.

**If you are stuck:** see [When something breaks](./TOOLS.md#when-something-breaks). "Connection error" nearly always means that Ollama is not running.

---

## Step 8: Vectors in code

**Goal:** turn the vectors you know from school into code.

**Time:** 8 hours. Reading 4 hours, build 4 hours.

**Must do**
- [NumPy: the absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html). Read from the start to "Basic array operations", and try each example. NumPy is the library for fast maths with lists of numbers.

**New idea.** You know this formula from Class 11 or 12:

cos θ = (a · b) / (|a| |b|)

When two vectors point the same way, cos θ is 1. At a right angle it is 0. AI models turn a text into a long vector. Two texts with a similar meaning get vectors that point in nearly the same direction. So this one school formula can compare meanings. You will use it in Weeks 1, 5 and 6.

**Build**

1. By hand, find cos θ for a = (3, 4) and b = (4, 3).
2. Go back to `ai-course` with `cd ..`, and check with `pwd`. Then start the project:

```bash
uv init --no-package --python 3.12 vectors
cd vectors
uv add numpy
uv add --dev pytest
```

   In `similar.py`, write `cosine_similarity(a, b)` yourself, from the formula. Useful parts: `np.array([3, 4])`, `a @ b` for the dot product, and `np.linalg.norm(a)` for the length.
3. Test it. Save this as `test_similar.py`, next to `similar.py`:

```python
import pytest
from similar import cosine_similarity

def test_same_direction():
    assert cosine_similarity([1, 2], [2, 4]) == pytest.approx(1)

def test_right_angle():
    assert cosine_similarity([1, 0], [0, 5]) == pytest.approx(0)

def test_by_hand():
    assert cosine_similarity([3, 4], [4, 3]) == pytest.approx(0.96)
```

Run it with `uv run pytest`. `pytest.approx` means "very nearly equal". Computers round decimals, so 1 can come out as 0.9999999.

4. Give each friend a vector of how much they like cricket, films and music, from 0 to 10. Who is most similar to you?

**Check it worked:** three tests pass, and your hand answer is also 0.96.

**If you are stuck:** `RuntimeWarning: invalid value` means one vector is all zeros. Its length is 0, and you cannot divide by 0. What should your function do then?

---

## Step 9: How machines learn

**Goal:** make a program that finds the best line through points by itself.

**Time:** 8 hours. Videos 1.5 hours with notes, course 2.5 hours, build 4 hours.

**Must do**
- [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk), 19 minutes, then [Gradient descent, how neural networks learn](https://www.youtube.com/watch?v=IHZwWFHWa-w), 21 minutes. Both are by 3Blue1Brown. You do not need to follow every detail.
- [Google's Machine Learning Crash Course, Linear regression](https://developers.google.com/machine-learning/crash-course/linear-regression), about 80 minutes. It has small interactive pictures. The page's language menu includes Hindi and Bangla.

**New ideas**
- *Loss* is a number that says how wrong the model is. Lower is better.
- *Gradient descent* means: improve by taking many small steps downhill on the loss. Imagine walking down a hill in fog. You feel the slope under your feet and step down.
- *Overfitting* means memorising past papers and failing a new question.

**The maths.** We guess `marks = w × hours + b`. For one point the error is `(w·x + b) − y`, and the loss is the average of the squared errors. Its derivatives are:

- for w: the average of `2 × error × x`
- for b: the average of `2 × error`

To go downhill, move w and b a little *against* the derivative.

**Build**

1. Go back to `ai-course` with `cd ..`, and check with `pwd`. Then start the project:

```bash
uv init --no-package --python 3.12 learning
cd learning
```

   Type this into a file called `line.py`, and run it with `uv run python line.py`. It uses no library.

```python
"""Fit a line, marks = w * hours + b, with gradient descent."""
hours = [1, 2, 3, 4, 5]
marks = [35, 45, 50, 62, 68]

w, b = 0.0, 0.0
step = 0.02

for round_number in range(3001):
    dw = db = loss = 0.0
    for x, y in zip(hours, marks):    # zip pairs them up: (1, 35), (2, 45), ...
        error = (w * x + b) - y
        loss += error ** 2 / len(hours)    # a += b means a = a + b
        dw += 2 * error * x / len(hours)
        db += 2 * error / len(hours)
    w -= step * dw
    b -= step * db
    if round_number % 500 == 0:
        print(round_number, "loss", round(loss, 2), "w", round(w, 2), "b", round(b, 2))
```

The last lines should say `loss 1.82 w 8.3 b 27.1`. So each extra hour adds about 8 marks *in this made-up data*.

2. Change `step` to 0.1. The loss explodes and the program stops with an `OverflowError`. That is expected. Then try 0.0001.
3. Now see overfitting. Run `uv add numpy` first. The code below fits a straight line, then a very bendy curve, through the same points. Save it as a new file, `bendy.py`, next to `line.py`:

```python
import numpy as np

hours = np.array([1, 2, 3, 4, 5])
marks = np.array([35, 45, 50, 62, 68])

for power in (1, 4):
    curve = np.polyfit(hours, marks, power)
    seen = np.abs(np.polyval(curve, hours) - marks).mean()
    print("power", power, "| average error on seen points:", round(seen, 2),
          "| guess for 7 hours:", round(np.polyval(curve, 7), 1))
```

Run it with `uv run python bendy.py`. The bendy curve has zero error on the points it saw. For 7 hours it guesses **−115 marks**. That is overfitting.

**Check it worked:** you can explain to someone, without notes, why the curve with zero error is the worse model.

**Check yourself:** what went wrong with `step = 0.1`?
<details><summary>Answer</summary>

Each step was so big that it jumped over the bottom of the valley and landed higher on the other side. The loss grew until the number was too big for Python. With 0.0001 the steps are so small that 3,000 of them are not enough. This `step` is called the *learning rate*, and you will meet it again in Week 9.

</details>

**Optional:** the crash course part on [overfitting](https://developers.google.com/machine-learning/crash-course/overfitting/overfitting), 10 minutes.

---

## Step 10: A page people can use

**Goal:** give your chatbot a screen, and write a README that a stranger can follow.

**Time:** 8 hours. Page 3 hours, SQL 1.5 hours, README and publishing 1.5 hours, the gate 2 hours.

**Must do**
- [Gradio: Creating a Chatbot Fast](https://gradio.app/guides/creating-a-chatbot-fast), up to the first streaming example. Gradio makes a web page from a Python function.
- [SQLBolt](https://sqlbolt.com/), lessons 1 and 2. SQL is a language for asking questions of a database. You type in the browser. This is only a first taste; Week 8 uses it.

**Build**

1. Open your `first-chatbot` folder from step 7 in VS Code. In a new terminal there, run `uv add gradio`. Then write `app.py`:

```python
import gradio as gr
from llm import chat

def answer(message, history):
    messages = []
    for turn in history:
        messages.append({"role": turn["role"], "content": turn["content"]})
    messages.append({"role": "user", "content": message})
    try:
        return chat(messages).choices[0].message.content
    except Exception as error:
        print("Error:", error)
        return "I cannot reach the model. Is Ollama running?"

gr.ChatInterface(
    answer,
    title="Study helper",
    description="You are talking to an AI. It can be wrong. Do not type private details.",
).launch()
```

   **A shorter way to write that loop.** Python can build a list in one line. You will see this often from Week 1:

```python
messages = [{"role": turn["role"], "content": turn["content"]} for turn in history]
```

   This is a *list comprehension*. Read it from the word `for`: "for each turn in history, put this in the list". It gives the same list as the loop.

2. Run `uv run python app.py` and open `http://localhost:7860`.
3. Give it your own title and system message.
4. Write the README: what it does, a screenshot, how to install and run it, and one thing it gets wrong.
5. Publish the code to GitHub.

The page runs on your laptop, so only you can open it for now. In Week 8 you will put an app online for others.

**Check it worked:** ask a friend to follow your README on their own computer without your help. Every place they stop is a place to improve.

**If you are stuck:** if the page opens but the answer is "I cannot reach the model", read the error in the terminal. Then see [When something breaks](./TOOLS.md#when-something-breaks).

---

## The gate to Week 1

> Without help and without AI, write a program that reads a JSON file, uses two functions, handles one error, has three tests, and is on GitHub. If this takes more than one evening, repeat steps 3 to 6. That is normal.

**An idea if you have none:** read a JSON file of books or films, find the one with the highest rating, and count how many are longer than a limit. Handle a missing file with a clear message.

**You are ready when**
- [ ] The program works, and its three tests pass.
- [ ] It is on GitHub with a README.
- [ ] You can explain every line.
- [ ] You can say what loss and overfitting mean, in your own words.
- [ ] Your Hugging Face account exists and its email is confirmed.

You do **not** need classes, Docker, PyTorch or web servers yet. The weeks explain them when you need them.

Now open [Week 1: Tokens and Embeddings](./weeks/WEEK-01.md).

---
Checked: December 2026. Next check due: June 2027.

← [Prerequisites](./PREREQUISITES.md) · [All weeks](./README.md) · [Tools](./TOOLS.md) · [Glossary](./GLOSSARY.md)
