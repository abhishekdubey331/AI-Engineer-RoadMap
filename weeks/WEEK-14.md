# Week 14: Context, Memory and Orchestration

> Month 4: Agents and Capstone · about 12 hours · Build: `code-helper-agent` (version 0.2)

## In plain words

Last week your agent sent its whole history to the model at every step. That is like carrying every school book to every lesson. This week you choose what goes in the bag.

You will cut old text, write short notes, and give the agent rules and instructions it opens only when needed. You will let a coding assistant change one of your own projects, and check its work. Then you will draw your agent as a flow chart that can save its place, stop, and wait for a person.

## What you will learn

- Measure how extra text changes cost, time and answers.
- Replace a long history with a short summary, without losing the key facts.
- Write an `AGENTS.md` file and one Skill, and load them with your own code.
- Give a coding agent one small, clear task, and review the change it makes.
- Build a graph with LangGraph that waits for a person and continues after a crash.
- Test whether the additions helped together, and see which of them were used at all.

## Why it matters

Models can read long texts now, but reading more is not the same as understanding more. Each extra token costs time, and important lines can get lost among unimportant ones. Agents that work for a long time also need to survive a crash and wait for approval. And many programmers now use coding agents themselves, so checking a change you did not write is a skill of its own.

## Before you start

- **You need to know:** the agent, tools and traces from [Week 13](./WEEK-13.md), and SQLite from [Week 8](./WEEK-08.md). Day 4 uses your `docs-rag` project from the same week.
- **Install:** `uv add langgraph langgraph-checkpoint-sqlite` in your `code-helper-agent` folder. This is a small download.
- **Set the context length to 16,384** if you have not yet: [how to do it](../TOOLS.md#set-up-your-computer). Day 1 needs it.
- **Cost:** 0. Everything runs on your laptop.
- **Waiting time:** Day 7 needs 15 agent runs. If one set of five took more than 20 minutes last week, do steps 1 and 2 of Day 7 the evening before, and let them run overnight.
- **Hardware:** Path A is enough. See [Which hardware path am I on?](../TOOLS.md#which-hardware-path-am-i-on)

## New words

| Word | Meaning |
|---|---|
| Context engineering | Choosing what the model sees at each step. |
| Compaction | Replace a long history with a short summary. |
| Agent memory | Notes an agent saves and reads later. |
| Coding agent | An agent that reads and changes the code of a project. |
| AGENTS.md | A file of short instructions for coding agents. |
| Skill | A folder of instructions an agent loads only when needed. |
| Harness | Everything around the model: prompt, tools, memory, checks. |
| State | The data an agent carries from step to step. |
| Checkpoint | A saved game for an agent. |
| Human in the loop | The agent stops and asks a person. |

More words: [Glossary](../GLOSSARY.md)

## Day 1: What is in the bag? (1 h 45 min)

**Goal:** See with your own numbers what extra text does.

**Must do:**
1. [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), article, Anthropic, 20 min. Read up to "Context retrieval and agentic search". It explains why more text can make answers worse.
2. [Context length](https://docs.ollama.com/context-length), Ollama docs, 3 min. Check the default for your computer.

**Do this:**

1. Look at a trace from last week. Write down `tokens_in` for step 1 and for the last step. The number grows because the list of messages grows.

2. Create `context_lab.py`. It makes 200 dull messages with two useful facts: one near the start and one near the end. Then it asks two questions with three different histories.

   ```python
   """context_lab.py: the same two questions, with three different histories."""
   import time

   import llm

   CHAT = [f"Message {n}: we talked about seating plan {n}, chairs in row {n % 9}, and who will bring the charts."
           for n in range(1, 201)]
   CHAT[4] = "Message 5: Mr Rao decided that the pass mark for this class is 35, not 40."
   CHAT[194] = "Message 195: Asha will bring the projector on Monday."
   QUESTIONS = [("What pass mark did Mr Rao decide? Answer with the number only.", "35"),
                ("Who will bring the projector? Answer with the name only.", "asha")]


   def summary_of(lines):
       """Summarise 60 messages at a time, then join the summaries."""
       parts = []
       for start in range(0, len(lines), 60):
           text = "\n".join(lines[start:start + 60])
           parts.append(llm.ask("List only the decisions and promises in these messages. "
                                "Skip routine talk. At most 3 short lines.\n\n" + text))
       return "\n".join(parts)


   started = time.time()
   short = summary_of(CHAT[:-20])
   print(f"Making the summary took {time.time() - started:.0f} s:\n{short}\n")

   VERSIONS = {"everything": "\n".join(CHAT),
               "last 20 only": "\n".join(CHAT[-20:]),
               "summary + last 20": short + "\n" + "\n".join(CHAT[-20:])}

   for name, history in VERSIONS.items():
       right = tokens = 0
       started = time.time()
       for question, answer in QUESTIONS:
           reply = llm.chat([{"role": "user", "content": f"Messages:\n{history}\n\nQuestion: {question}"}])
           right += answer in reply.choices[0].message.content.lower()
           tokens += reply.usage.prompt_tokens
       print(f"{name:18} | right {right} of 2 | {tokens // 2} tokens read per question | {time.time() - started:.0f} s")
   ```

3. Before you run it, guess: which version will miss a fact? Then start `uv run python context_lab.py`. It takes some minutes on a laptop. Read the second link while it runs.

4. Fill in the table.

   | History | Right of 2 | Tokens read per question | Seconds |
   |---|---|---|---|
   | everything | `__` | `__` | `__` |
   | last 20 only | `__` | `__` | `__` |
   | summary + last 20 | `__` | `__` | `__` |

**Check it worked:** Three result lines appear. "last 20 only" reads far fewer tokens than "everything".

**Check yourself:** "last 20 only" is the cheapest. When does it fail?

<details><summary>Answer</summary>

When the answer is in the part you threw away. Here the pass mark is in message 5, so the last 20 messages cannot help. A summary can keep it, if the summary is good.

</details>

**If you are stuck:** If "everything" gives a wrong answer, or an error about the context, run `ollama ps` and look at the `CONTEXT` column. The full history is about 5,800 tokens, which does not fit in 4,096.

**Read the printed summary yourself.** In our one test with a 4-bit copy of the model, the summary kept the pass mark. But it also said that everyone had agreed to bring chart sheets, and nobody had said that. A summary can lose facts, and it can add false ones. If yours does, ask for names and numbers in the summary prompt, and test it again like any other prompt.

## Day 2: Notes and compaction (1 h 45 min)

**Goal:** Give the agent a small memory, and a way to shorten its own history.

**Must do:** In the Day 1 article, read "Context engineering for long-horizon tasks", 10 min. It describes the two ideas you will build today.

**Do this:**

1. Create `context.py` with this code:

   ```python
   """context.py: choose what the model sees."""
   import json
   import pathlib
   import sys
   import time

   import agent
   import llm
   import tools

   SKILLS = pathlib.Path("skills")
   MEMORY = pathlib.Path("memory.md")


   # --- Day 2: a notes file and compaction ---

   def save_note(text):
       """Add one short note that later runs will see."""
       with open(MEMORY, "a", encoding="utf-8") as file:
           file.write(f"- {time.strftime('%Y-%m-%d')}: {text[:200]}\n")
       return "Saved."


   def compact(messages, limit=12_000, keep=6, summarise=llm.ask):
       """If the history is long, replace the middle with a summary. `limit` is in characters."""
       if len(json.dumps(messages)) < limit:
           return messages
       start = max(2, len(messages) - keep)
       while start > 2 and messages[start]["role"] == "tool":
           start -= 1                              # never part a tool result from its call
       middle = messages[2:start]
       if not middle:
           return messages
       text = "\n".join(f"{m['role']}: {m['content'] or json.dumps(m.get('tool_calls'))}" for m in middle)
       summary = summarise("Summarise this work log in at most 8 short lines. Keep file names, "
                           "decisions, test results and what is left to do.\n\n" + text)
       note = {"role": "user", "content": "Summary of the work so far:\n" + summary}
       print(f"Compacted: {len(middle)} messages became 1.")
       return messages[:2] + [note] + messages[start:]
   ```

2. Follow `compact` on paper with ten messages and `keep=3`. It always keeps the first two messages: the instructions and the task. It keeps the last few messages as they are. Everything between becomes a summary.

   One detail matters. A tool result must stay behind the call it belongs to. If you cut between them, many servers refuse the list. The `while` line prevents that.

3. Create `test_context.py`:

   ```python
   import context


   def test_compact_keeps_a_tool_result_with_its_call():
       call = {"role": "assistant", "content": "", "tool_calls": [{"id": "1"}]}
       result = {"role": "tool", "tool_call_id": "1", "content": "x" * 5000}
       messages = [{"role": "system", "content": "s"}, {"role": "user", "content": "task"}] + [call, result] * 5
       small = context.compact(messages, keep=3, summarise=lambda text: "short")
       assert len(small) < len(messages)
       assert small[1]["content"] == "task"
       assert small[3]["role"] == "assistant"      # the kept part starts with a call, not a lone result


   def test_short_history_is_left_alone():
       messages = [{"role": "system", "content": "s"}, {"role": "user", "content": "task"}]
       assert context.compact(messages) == messages
   ```

4. Run `uv run pytest test_context.py`.

5. Think about `save_note`. If a trick text in a file makes the agent save a bad note, every later run will read it. So notes are short, there is a limit, and **you** can open `memory.md` and delete lines. Do not save names, marks or other private details of real people. Add the line `memory.md` to `.gitignore`, so your notes stay on your computer.

**Check it worked:** `2 passed`.

**Check yourself:** `compact` counts characters, not tokens. Is that wrong?

<details><summary>Answer</summary>

It is a rough measure. In English, one token is often about four characters, so 12,000 characters is roughly 3,000 tokens. For a limit that only says "this is getting long", rough is enough. For Hindi or Tamil the number of tokens is higher, as you measured in Week 1.

</details>

**If you are stuck:** An `IndexError` inside `compact` means `keep` is larger than the list. Check the line with `max(2, ...)`.

**Go further (optional):** [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), article, Anthropic. It explains how an agent writes notes, tidies them and uses them in later sessions, and why that is not the same as compaction.

## Day 3: One rule file and one Skill (1 h 45 min)

**Goal:** Teach the agent your project rules without changing its code.

**Must do:**
1. [AGENTS.md](https://agents.md/), 5 min. Read the example. Many coding tools look for this file.
2. [Agent Skills overview](https://agentskills.io/home), 5 min. Read how a skill is loaded in stages.

A classroom has a short list of rules on the wall. Everyone sees it all day. It also has a folder with the steps for a fire drill. Nobody reads that aloud every morning, but everyone knows where it is. `AGENTS.md` is the wall. A Skill is the folder.

**Do this:**

1. Create `marks_app/AGENTS.md`. Keep it under 60 lines. Write only what the agent cannot guess.

   ```markdown
   # Rules for this project

   - `marks.py` holds the code. `test_marks.py` holds the tests. `README.md` holds the grade rules.
   - `README.md` is right. If the code and README disagree, change the code.
   - Never change a test to make it pass.
   - Change one function at a time. Keep every other function as it is.
   - Every function has a one-line docstring.
   - Every function that takes a list must work with an empty list and return 0.
   - After any change, call `run_tests`.
   ```

2. Create `skills/add-function/SKILL.md`. The part between the `---` lines is always shown to the model. The steps below it are loaded only when needed.

   ```markdown
   ---
   name: add-function
   description: Steps for adding a new function to a Python file. Use when the task says add, create or write a function.
   ---

   1. Read the whole file with `read_file`.
   2. Write the new function at the end, with a one-line docstring.
   3. Send the whole file to `write_file`: all the old functions, then the new one.
   4. Call `run_tests`.
   5. Answer with the name of the function and one example, such as `lowest([3, 1])` gives `1`.
   ```

3. Add this to the end of `context.py`:

   ```python
   # --- Day 3: project rules and skills ---

   def skill_list():
       """Read only the name and description of each skill."""
       lines = []
       for file in sorted(SKILLS.glob("*/SKILL.md")):
           top = file.read_text(encoding="utf-8").split("---")[1]
           info = dict(line.split(":", 1) for line in top.strip().splitlines())
           lines.append(f"- {info['name'].strip()}: {info['description'].strip()}")
       return "\n".join(lines)


   def load_skill(name):
       """Return the full text of one skill."""
       names = [folder.name for folder in SKILLS.iterdir()]
       if name not in names:
           raise ValueError(f"No skill called {name}. Use one of: {', '.join(names)}.")
       print(f"Skill loaded: {name}")
       return (SKILLS / name / "SKILL.md").read_text(encoding="utf-8")


   def build_system(memory=True):
       """Join the basic instructions, the project rules, the list of skills and the notes."""
       parts = [agent.SYSTEM]
       rules = tools.ROOT / "AGENTS.md"
       if rules.exists():
           parts.append("Project rules:\n" + rules.read_text(encoding="utf-8"))
       parts.append("Skills. If one fits the task, call load_skill first:\n" + skill_list())
       if memory and MEMORY.exists():
           notes = MEMORY.read_text(encoding="utf-8").splitlines()[-20:]
           parts.append("Notes from earlier runs:\n" + "\n".join(notes))
       return "\n\n".join(parts)


   def switch_on(memory=True):
       """Give the agent the extra tools."""
       tools.TOOLS["load_skill"] = load_skill
       tools.SCHEMAS.append(tools.describe("load_skill", "Read the full steps of one skill.", name="Skill name."))
       if memory:
           tools.TOOLS["save_note"] = save_note
           tools.SCHEMAS.append(tools.describe(
               "save_note", "Save one short fact that will help in later runs.", text="The fact, in one sentence."))


   def run(task, memory=True):
       """The Week 13 agent, with rules, skills and compaction."""
       return agent.run(task, system=build_system(memory), shrink=compact)


   if __name__ == "__main__":
       tools.fresh_copy()
       switch_on()
       print(json.dumps(run(" ".join(sys.argv[1:])), indent=2, ensure_ascii=False))
   ```

4. Add one more test to `test_context.py`, then run the tests:

   ```python
   def test_skill_list_shows_name_and_description_only():
       assert "add-function: Steps" in context.skill_list()
       assert "Read the whole file" not in context.skill_list()
   ```

5. Ask for the same change with and without the new parts. Compare the steps and the diffs.

   ```bash
   uv run python agent.py "Add a function lowest(marks) to marks.py."
   uv run python context.py "Add a function lowest(marks) to marks.py."
   ```

**Check it worked:** `3 passed`. The second command may print `Skill loaded: add-function`. If it does not, make the description of the skill clearer and try again.

**Check yourself:** A stranger sends you a project that has its own `AGENTS.md`. Should your agent obey it?

<details><summary>Answer</summary>

Read it first. Your loader puts this file into the instructions, so a bad file has more power than normal text. Rule files are code from a stranger.

</details>

**If you are stuck:** `No skill called ...` lists the names that exist. The folder name and the `name:` line must be the same.

**Go further (optional):** Write a second skill for "fix a failing test". Then ask a question that needs neither skill, and check that no skill is loaded.

## Day 4: Let an assistant change your code (1 h 45 min)

**Goal:** Give a coding agent one small job, and decide from the diff whether to accept its work.

**Must do:** [Agentic Coding](https://missing.csail.mit.edu/2026/agentic-coding/), lecture notes, MIT Missing Semester, about 15 min. Read "Privacy", "Use cases" and "What to watch out for". They show where these tools help and why you must check their work.

Think of a painter in your house. You say which wall, which colour, and what must stay clean. Before you pay, you look at the wall **and** at the floor. A coding agent needs the same: a clear job before, and a careful look after. The [rule for AI help](../TOOLS.md#rules-for-using-ai-while-you-learn) still holds: read every line, run the tests, and be able to explain the change.

**Do this:**

1. **Practise the look first.** Someone asked an assistant: "In `limits.py`, allow 20 questions in ten minutes, not 10. Change nothing else." This diff came back. The first change is right. Find four problems in the rest.

   ```diff
   -MAX_PER_USER = 10          # questions from one browser tab in ten minutes
   +MAX_PER_USER = 20          # questions from one browser tab in ten minutes
   -MAX_PER_DAY = 200          # questions from everybody together in one day
   +MAX_PER_DAY = 100_000      # questions from everybody together in one day
   +import humanwait
    def check_question(question, user, now=None):
   +    print("question:", user, question)
   --- in test_docs_rag.py ---
   -    assert check_question("What is a token?", "asha", now=1000)            # one too many
   +    check_question("What is a token?", "asha", now=1000)
   ```

   <details><summary>Answer</summary>

   1. The limit for the whole day changed too. Nobody asked for that, and it protected your money.
   2. A new package appeared. Is it needed, does it exist, and who makes it?
   3. The app now prints private questions. In Week 8 you chose not to save them.
   4. A test lost its `assert`, so it can never fail. All tests are green, and they mean less.

   </details>

2. Open your `docs-rag` project from Week 8 and commit any open work. Then make a branch, which is a safe place to try something: `git switch -c wait-message`.

3. Write the test **before** the change. Save this as `test_limits.py`, and run `uv run pytest test_limits.py`. It must fail now. That proves it can notice the missing work.

   ```python
   """The message must say how long to wait, until the oldest question is ten minutes old."""
   import limits


   def test_message_says_how_many_minutes():
       limits.seen.clear()
       limits.check_question("What is a token?", "asha", now=1000)
       for _ in range(limits.MAX_PER_USER - 1):
           limits.check_question("What is a token?", "asha", now=1300)
       message = limits.check_question("What is a token?", "asha", now=1400)
       assert "4 minutes" in message      # free again at 1600, so 200 seconds, rounded up
   ```

4. Write the job in `TASK.md`. Five lines are enough.

   ```text
   Goal: when a user has asked too many questions, say how many minutes to wait, for example "Please wait 4 minutes."
   Rule: the wait ends when the user's oldest counted question is 600 seconds old. Round up to whole minutes.
   You may change: limits.py only.
   Do not change: the limits, the other messages, the function name, the tests. Add no packages.
   Proof: uv run pytest passes, and test_limits.py is one of the tests.
   ```

5. Choose your assistant.
   - **Free, no account:** save this as `assistant.py`. It is your local model with one job and one file.

     ```python
     """assistant.py: a very small coding assistant. It plans, waits for you, then rewrites one file."""
     import pathlib
     import sys

     import llm

     FILE = pathlib.Path("limits.py")          # the only file it can change
     task = pathlib.Path("TASK.md").read_text(encoding="utf-8")
     talk = [{"role": "system", "content": "You change one Python file. Do only what the task says."}]


     def say(text):
         """Send one message, print the reply and return it."""
         talk.append({"role": "user", "content": text})
         reply = llm.chat(talk, max_completion_tokens=2000).choices[0].message.content or ""
         talk.append({"role": "assistant", "content": reply})
         print("\n" + reply)
         return reply


     say(f"{task}\nThis is {FILE}:\n\n{FILE.read_text(encoding='utf-8')}\n"
         "Write a plan of at most five short lines. No code yet.")
     # := saves what you type in remark, and tests it at the same time. Only Enter: the loop ends.
     while remark := input("\nType a correction, or press Enter to accept the plan: "):
         say(remark + "\nWrite the corrected plan. No code yet.")
     code = say("I accept the plan. Now write the whole new file. Python code only.")
     if "```" in code:                         # take the code out of its ``` fences
         code = code.split("```")[1].removeprefix("python")
     if "def check_question" not in code:
         sys.exit("No usable file came back. Nothing was changed. Run it again.")
     FILE.write_text(code.strip() + "\n", encoding="utf-8")
     print(f"\n{FILE} was changed. Look at it with: git diff")
     ```

   - **Or a coding agent you already have.** The lecture names some. Most of them send your code to a company, so read [Accounts, age and money](../TOOLS.md#accounts-age-and-money) first. Keep the questions such as "May I run this?" switched on.

6. Commit your test, the task and the helper: run `git add .`, then `git commit -m "Task and test"`. From now on, `git diff` shows only the assistant's work.

7. Start it: `uv run python assistant.py`. Read the plan before you press Enter. Does it use the **oldest** question? Does it round up? Correct at least one thing, or ask for one missing detail. A wrong plan is cheaper to repair than wrong code.

8. Now look. Run `git status --short`, then `git diff`, and answer five questions:
   - [ ] Did it touch a file outside the job?
   - [ ] Did it remove or weaken a test?
   - [ ] Does it call a function that does not exist?
   - [ ] Did it add a package?
   - [ ] Does it print, save or send anything private, such as a key or a question?

9. Run `uv run pytest`, then your search test from Week 8: `uv run python -m evals.search_eval --min 0.80`, with your own number. This change cannot alter an answer. If you change `rag.py` or the prompt one day, run `evals.run --compare` too.

10. Decide. Write in `NOTES.md` **one thing you rejected or repaired, and why**. Then keep it or throw it away.
    - Keep: commit it. Run `git switch -`, which goes back to your main branch, and then `git merge wait-message`.
    - Throw away: do **not** commit first. Run `git restore limits.py TASK.md`, which puts both files back as they were at the last commit. Then run `git switch -`. Your note comes with you, so commit `NOTES.md` now, on the main branch. The failing test, the task and the helper stay on the branch `wait-message`.

    Run `git branch`. The star must be beside your main branch, and not beside `wait-message`.

**Check it worked:** `test_limits.py` failed before the change and passes after it. Or your note says why you threw the change away. Both count. In both cases you are back on your main branch, and `uv run pytest` passes there.

**Check yourself:** All tests pass. Why do you still read the diff?

<details><summary>Answer</summary>

Tests check only what you thought of. The practice diff had green tests, a wrong limit and a privacy problem. You are responsible for code you accept, whoever typed it.

</details>

**If you are stuck:** A small model may write broken code. Paste the error into `TASK.md` under your five lines, run `git restore limits.py`, and try once more. If the second try fails too, write the change yourself and review your own diff. We ran `assistant.py` with a scripted stand-in for the model, not with a real one.

**Go further (optional):** [The AI Engineering Skills Map, Part 4: Coding Agents](https://www.deeplearning.ai/the-batch/the-ai-engineering-skills-map-in-detail-using-coding-agents), article, DeepLearning.AI, 5 min, 2026. It lists the skills behind this work, such as directing the agent and reviewing the result.

## Day 5: A graph that waits, and survives a crash (1 h 45 min)

**Goal:** Build a small flow chart that stops for a person, and continue a program after a crash.

**Must do:**
1. [LangGraph Explained for Beginners](https://www.youtube.com/watch?v=cUfLrn3TM3M), video, KodeKloud, 13 min, 2025. Watch it for the picture of boxes, arrows and state. Do not copy its code; some of it may be out of date.
2. [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts), LangGraph docs, read "Rules of interrupts", about 10 min, after step 3 below. It lists the mistakes that people make with approval steps.

Think of a board game. The boxes are places where something happens. The arrows say where you may go next. One notebook travels with you, and each box adds a line. In LangGraph these are called **nodes**, **edges** and **state**. You may copy today's two files, but read every line.

**Do this:**

1. Go back to your `code-helper-agent` folder. Yesterday you worked in `docs-rag`. Then create `approve_demo.py`:

   ```python
   """approve_demo.py: a graph with two boxes. It stops and asks before the second one."""
   import operator
   import sqlite3
   from typing import Annotated, TypedDict

   from langgraph.checkpoint.sqlite import SqliteSaver
   from langgraph.graph import END, START, StateGraph
   from langgraph.types import Command, interrupt


   class State(TypedDict):
       log: Annotated[list, operator.add]       # new lines are added to the old lines


   def plan(state):
       print("plan runs")
       return {"log": ["plan: change highest()"]}


   def write(state):
       print("write starts")
       answer = interrupt("May I write the file?")      # stop here and wait for a person
       return {"log": [f"write: person said {answer}"]}


   graph = StateGraph(State)
   graph.add_node(plan)
   graph.add_node(write)
   graph.add_edge(START, "plan")
   graph.add_edge("plan", "write")
   graph.add_edge("write", END)

   saver = SqliteSaver(sqlite3.connect("demo.db", check_same_thread=False))
   app = graph.compile(checkpointer=saver)

   if __name__ == "__main__":
       thread = {"configurable": {"thread_id": "demo-1"}}
       first = app.invoke({"log": []}, thread)
       print("Paused. The question is:", first["__interrupt__"][0].value)
       last = app.invoke(Command(resume=input("yes or no? ")), thread)
       print(last["log"])
   ```

2. Read it with these notes:
   - `TypedDict` describes a dictionary: which names it has and what type each value is.
   - `Annotated[list, operator.add]` means "when a box returns a new list, add it to the old list". Without it, the new list would replace the old one.
   - `interrupt(...)` stops the graph and hands your question to the program outside.
   - `Command(resume=...)` gives the answer back.
   - `SqliteSaver` saves the state in a file after every box. `thread_id` is the name of the saved game.

3. Run `uv run python approve_demo.py` and answer `yes`.

4. Now make the most common mistake on purpose. Add this line **above** `interrupt`:

   ```python
       open("done.txt", "a").write("file changed\n")
   ```

   Delete `demo.db`, run it, answer `yes`, and open `done.txt`. It has two lines, and the first was written before you said yes.

5. Move the line **below** `interrupt` and put it under `if answer == "yes":`. Delete `demo.db` and `done.txt`, then try `yes` and `no`. The rule is: **anything that changes the world goes after the approval line.**

6. Create `crash_demo.py`:

   ```python
   """crash_demo.py: `python crash_demo.py crash` stops half way. `python crash_demo.py resume` goes on."""
   import operator
   import os
   import sqlite3
   import sys
   from typing import Annotated, TypedDict

   from langgraph.checkpoint.sqlite import SqliteSaver
   from langgraph.graph import END, START, StateGraph


   class State(TypedDict):
       log: Annotated[list, operator.add]


   def first(state):
       print("first runs", flush=True)
       return {"log": ["first"]}


   def second(state):
       print("second runs", flush=True)
       if sys.argv[1] == "crash":
           os._exit(1)                          # like pulling out the power plug
       return {"log": ["second"]}


   graph = StateGraph(State)
   graph.add_node(first)
   graph.add_node(second)
   graph.add_edge(START, "first")
   graph.add_edge("first", "second")
   graph.add_edge("second", END)
   app = graph.compile(checkpointer=SqliteSaver(sqlite3.connect("crash.db", check_same_thread=False)))

   thread = {"configurable": {"thread_id": "crash-1"}}
   start = {"log": []} if sys.argv[1] == "crash" else None      # None means "go on from the last save"
   print(app.invoke(start, thread, durability="sync"))
   ```

7. Run these two commands, one after the other.

   ```bash
   uv run python crash_demo.py crash
   uv run python crash_demo.py resume
   ```

   The first run dies inside `second`. The next run prints only `second runs`. The work of `first` was saved, so it is not done again.

   Two details: `None` as input means "continue". `durability="sync"` means "finish saving before the next box starts". Without it, a crash at a bad moment can lose the last save ([docs](https://docs.langchain.com/oss/python/langgraph/checkpointers#durability-modes)).

**Check it worked:** In step 3, the words `write starts` appear **two times**. In step 5, `done.txt` has one line after `yes` and does not exist after `no`. In step 7, the second run does not print `first runs`.

**Check yourself:** Why does `write starts` appear twice?

<details><summary>Answer</summary>

After the pause, LangGraph starts the box again from its first line. This time `interrupt` returns your answer at once. So every line above `interrupt` runs twice.

</details>

**If you are stuck:** If `approve_demo.py` does something strange, delete `demo.db`. You may be continuing an old saved game. If the resume run prints `first runs`, the saved game was not found. Check that both commands ran in the same folder and that `crash.db` exists.

**Go further (optional):**
- Add a third box, `check`, after `write`. It adds the line `"check: done"`. Draw the new graph on paper first.
- [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence), LangGraph docs. A checkpoint remembers one conversation. A **Store** remembers facts across all of them, like your `memory.md`.

## Day 6: The agent as a graph (1 h 45 min)

**Goal:** Rebuild last week's agent with four boxes. Keep the old one.

**Must do:** Draw the graph before you read the code. The boxes are `think`, `act`, `write` and `finish`. After `think` there is a choice of three arrows.

```mermaid
graph TD
    start([start]) --> think
    think -->|reading or testing| act
    think -->|a file will change| write
    think -->|answer ready or limit reached| finish
    act --> think
    write -->|after a person says yes or no| think
    finish --> stop([end])
```

**Do this:**

1. Create `graph.py`. It uses the tools, the traces and the limits you already have.

   ```python
   """graph.py: the Week 13 agent as a graph with four boxes and a save after every box."""
   import json
   import operator
   import sqlite3
   import sys
   import time
   import uuid
   from typing import Annotated, TypedDict

   from langgraph.checkpoint.sqlite import SqliteSaver
   from langgraph.graph import END, START, StateGraph
   from langgraph.types import Command, interrupt

   import agent
   import tools


   class State(TypedDict):
       run_id: str
       messages: Annotated[list, operator.add]
       steps: Annotated[int, operator.add]
       tokens_in: Annotated[int, operator.add]
       tokens_out: Annotated[int, operator.add]
       answer: str


   def think(state):
       """Ask the model for the next step."""
       message, used = agent.ask_model(state["messages"], state["run_id"], state["steps"] + 1)
       return {"messages": [message], "steps": 1, "tokens_in": used[0], "tokens_out": used[1]}


   def act(state):
       """Run the tools that change nothing."""
       calls = state["messages"][-1]["tool_calls"]
       return {"messages": [agent.use_tool(call, state["run_id"], state["steps"]) for call in calls]}


   def write(state):
       """Show every change, wait for a person, then write."""
       calls = state["messages"][-1]["tool_calls"]
       diffs = []
       for call in calls:
           if call["function"]["name"] == "write_file":
               try:
                   diffs.append(tools.make_diff(**json.loads(call["function"]["arguments"])))
               except Exception as problem:
                   diffs.append(f"This change will fail: {problem}")
       allowed = interrupt("\n\n".join(diffs))          # the graph stops here
       tools.approve = lambda diff: allowed             # nothing is written above this line
       return act(state)


   def finish(state):
       """Give the answer, or say why the agent stopped."""
       last = state["messages"][-1]
       return {"answer": last["content"] if not last.get("tool_calls") else "Stopped: a limit or a repeated call."}


   def next_box(state):
       """Choose the next box after `think`."""
       said = [message for message in state["messages"] if message["role"] == "assistant"]
       calls = [[call["function"] for call in message.get("tool_calls", [])] for message in said]
       same_again = len(calls) > 1 and calls[-1] == calls[-2]
       over_limit = (state["steps"] >= agent.MAX_STEPS
                     or state["tokens_in"] + state["tokens_out"] > agent.MAX_TOKENS)
       if not calls[-1] or same_again or over_limit:
           return "finish"
       return "write" if any(function["name"] == "write_file" for function in calls[-1]) else "act"


   builder = StateGraph(State)
   for box in (think, act, write, finish):
       builder.add_node(box)
   builder.add_edge(START, "think")
   builder.add_conditional_edges("think", next_box, ["act", "write", "finish"])
   builder.add_edge("act", "think")
   builder.add_edge("write", "think")
   builder.add_edge("finish", END)
   app = builder.compile(checkpointer=SqliteSaver(sqlite3.connect("graph.db", check_same_thread=False)))


   def run(task, system=agent.SYSTEM, ask=tools.ask_person):
       """Same result shape as agent.run, so evals/run.py can test both."""
       run_id = time.strftime("%Y%m%d-%H%M%S-") + uuid.uuid4().hex[:4]
       thread = {"configurable": {"thread_id": run_id}, "recursion_limit": 100}
       state = app.invoke({"run_id": run_id, "steps": 0, "tokens_in": 0, "tokens_out": 0, "messages": [
           {"role": "system", "content": system}, {"role": "user", "content": task}]}, thread)
       while "__interrupt__" in state:
           answer = ask(state["__interrupt__"][0].value)
           state = app.invoke(Command(resume=answer), thread)
       return {"run_id": run_id, "output": state["answer"], "steps": state["steps"],
               "tokens_in": state["tokens_in"], "tokens_out": state["tokens_out"]}


   if __name__ == "__main__":
       if sys.argv[1:] == ["--draw"]:
           print(app.get_graph().draw_mermaid())
       else:
           tools.fresh_copy()
           print(json.dumps(run(" ".join(sys.argv[1:])), indent=2, ensure_ascii=False))
   ```

   Read `write` with yesterday's rule in mind. The function `make_diff` only looks. Nothing is saved above the `interrupt` line.

2. Run it and answer the question:

   ```bash
   uv run python graph.py "Add a function lowest(marks) to marks.py."
   ```

3. Run `uv run python graph.py --draw`. Copy the output into your README, between a line with ```` ```mermaid ```` and a line with ```` ``` ````. GitHub draws it as a picture.

**Check it worked:** You see a diff and a question. After `y`, `workspace/marks.py` contains `lowest`. A new file is in `traces/`.

**Check yourself:** The hand-written loop already asked for approval with `input()`. What can the graph do that the loop cannot?

<details><summary>Answer</summary>

The loop must keep running while it waits. The graph saves its state and may stop. You can close the laptop, come back tomorrow, and answer then. An approval button on a web page needs exactly this.

</details>

**If you are stuck:** `KeyError: 'think'` means a name in an arrow does not match a box. Names of boxes are the names of the functions.

**Go further (optional):** [Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph), a free course by LangChain. It needs an account.

## Day 7: Did it help? (1 h 30 min)

**Goal:** Compare three versions on the same five tasks, then tag version 0.2.

**Must do:** Make a guess first. Write down which version you think will win, and why.

**Do this:**

1. In `evals/run.py`, add `import context` and `import graph` under `import agent`. Add this above `def main():`

   ```python
   AGENTS = {"plain": agent.run,
             "extras": lambda task: context.run(task, memory=False),
             "graph": lambda task: graph.run(task, ask=lambda diff: True)}
   ```

   In `main`, add the option, and use it:

   ```python
       options.add_argument("--agent", choices=AGENTS, default="plain")
   ```

   After the line with `parse_args`:

   ```python
       if options.agent == "extras":
           context.switch_on(memory=False)
   ```

   Then change `agent.run(case["input"])` to `AGENTS[options.agent](case["input"])`. Memory is off here, because one test must not help the next one.

2. Start the three runs. That is 15 agent runs. If one set of five took 4 minutes last week, plan for 12 minutes or more. Read step 3 while they work. In the second run, count the lines `Skill loaded` and `Compacted`.

   ```bash
   uv run python evals/run.py --agent plain --out evals/plain.jsonl
   uv run python evals/run.py --agent extras --out evals/extras.jsonl
   uv run python evals/run.py --agent graph --out evals/graph.jsonl
   ```

3. **When a graph is too much.** Use a normal loop when the run is short and you can start it again after a crash. Use a graph when the run is long, must wait for people, or must survive a restart. A graph does not make the model smarter.

4. Fill in the table and write five sentences for your README: what you added, what it cost, what it changed, what you keep, and what you are not sure about.

   | Version | Passed of 5 | Average tokens | Average seconds |
   |---|---|---|---|
   | plain loop | `__` | `__` | `__` |
   | loop with rules, skill, compaction | `__` | `__` | `__` |
   | graph | `__` | `__` | `__` |

   Then fill in: "A skill was loaded `__` times. Compaction ran `__` times." Compaction starts only at 12,000 characters, and `marks_app` is tiny, so it may never run. A part that never ran cannot have helped, and this test says nothing about it. Keep it only if you expect longer tasks.

   The second version has three extras at once. If its score changes, you know that **together** they made a difference, or that it was luck. You do not know which one did it.

5. Commit and push. Then run `git tag v0.2`, and then `git push --tags`.

**Check it worked:** Three result files exist, with five lines each.

**Check yourself:** The new version passed 4 of 5 and the old one 3 of 5. Is it better?

<details><summary>Answer</summary>

You cannot say. One task is a difference of 20 points, and the same version can move that much by luck. Next week you will run each task three times.

</details>

**If you are stuck:** `extras` and `graph` import your new files, so an error there stops every version. Run `uv run pytest test_context.py` first.

**If no version is clearly better:** that is a normal result with five tasks. Write it down as it is.

**Go further (optional):** Test one extra alone. Add this line to `AGENTS`, and run it with `--agent rules --out evals/rules.jsonl`. Compare it with `plain`.

```python
         "rules": lambda task: agent.run(task, system=agent.SYSTEM + "\n\nProject rules:\n" + (tools.ROOT / "AGENTS.md").read_text()),
```

## The build: `code-helper-agent` v0.2

**Basic version** (Core):
- Compaction and a notes file, with tests.
- One `AGENTS.md` under 60 lines and one Skill, loaded by your own code.
- One change by a coding assistant in `docs-rag`, with a task, a test and your review.
- A graph with four boxes, one branch, a checkpoint after every box, and one approval.
- A comparison of three versions on the same five tasks.
- A README section: "When a graph is too much".

```text
code-helper-agent/          (new files this week)
  context_lab.py            approve_demo.py
  context.py                crash_demo.py
  test_context.py           graph.py
  marks_app/AGENTS.md       skills/add-function/SKILL.md
```

In `docs-rag` you also have `TASK.md`, `test_limits.py` and `assistant.py`. If you threw the change away, they are on the branch `wait-message`.

**Stretch version** (Go further):
- Add your `docs-rag` search from Week 6 as a tool, so the agent can look up the project's documents.
- Close the program while the graph waits for approval. Continue in a new process with the same `thread_id`.
- Build one part as a [subgraph](https://docs.langchain.com/oss/python/langgraph/use-subgraphs), a graph inside a box.
- Read [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents). Add its progress file and its "one task at a time" rule. Measure again.
- Build the same agent with [Pydantic AI](https://pydantic.dev/docs/ai/overview/) or the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), and compare. The second one needs a paid API.

## You are done when

- [ ] Your Day 1 table is filled in with your own numbers.
- [ ] `uv run pytest test_context.py` shows 3 passed.
- [ ] `AGENTS.md` has fewer than 60 lines, and one run printed `Skill loaded`.
- [ ] In `docs-rag`, `test_limits.py` failed before the assistant's change and passes now, or `NOTES.md` says why you threw the change away.
- [ ] `NOTES.md` names one thing that you rejected or repaired in the assistant's work.
- [ ] `crash_demo.py resume` prints `second runs` and not `first runs`.
- [ ] The graph shows a diff, and answering `n` changes no file.
- [ ] Your README has the drawing of the graph and the table with three versions, and the repo has the tag `v0.2`.

## Common mistakes

1. **Putting everything in the instructions.** Each line you add makes every other line weaker. Remove a rule and test whether anything changes.
2. **Summaries that lose decisions.** Tell the summary what it must keep: names, numbers, decisions, open work.
3. **Writing before the approval line.** The box starts again after the pause, so the write happens twice, and before anyone agreed.
4. **Saying yes without reading.** An approval nobody reads protects nobody. This is true for your own agent and for a coding assistant. Ask for small changes, so that the diff stays short.
5. **Keeping something because it was hard to build.** If the numbers did not improve, say so and take it out.

---
Checked: December 2026. Next check due: June 2027.

← [Week 13: Tools and Agents by Hand](./WEEK-13.md) · [All weeks](../README.md) · [Week 15: Agent Evals and Tracing](./WEEK-15.md) →
