# Week 7: Evals: Prove It Works

> Month 2: Build and Ship an App · about 12 hours · Build: `docs-rag` v0.3

## In plain words

A cook tastes the soup before serving it. A good cook also remembers what was wrong last time, changes one thing, and tastes again. Until now you tasted your app a few times and said "looks fine". This week you make a proper test. You read every answer, give each failure a name, and let a small program repeat the checks. Then you can say "version 0.3 is better", and also say how sure you are.

## What you will learn

- Read 30 outputs, write honest notes, and turn the notes into named failure groups.
- Write checks in ordinary code for the things that code can check.
- Use a model as a judge, and measure how often the judge agrees with you.
- Work out how far a score can move by luck, with school maths.
- Run all tests with one command, and compare the result with a saved baseline.
- Repair the biggest failure group, and prove that nothing else broke.

## Why it matters

AI apps fail in a quiet way: the answer looks good and is wrong. A change that repairs one answer can also break three others. Without a test you will not notice. A test that you can repeat lets you change your app without fear, and gives other people a reason to believe your claims.

## Before you start

- **What you need to know:** your `docs-rag` v0.2 with 30 questions from [Week 6](./WEEK-06.md), and `parse()` with Pydantic from [Week 4](./WEEK-04.md).
- **What to install:** open a terminal in your `docs-rag` folder and run `uv add pydantic`. It is small.
- **Cost:** 0. No account and no API key.
- **Hardware:** Path A, laptop only. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on). A full test asks the model 30 questions or more. Expect 10 to 30 minutes for each run, so start it and do something else.

## New words

| Word | Meaning |
|---|---|
| Eval | A repeatable test of an AI system. |
| Test set | Cases with known good answers, kept apart. |
| Judge | A model that marks another model's answer pass or fail. |
| Baseline | The first score, which later versions must beat. |
| Regression | Something that used to work and now fails. |
| Margin of error | How far a score can move by luck. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: Read everything (1 h 45 min)

**Goal:** Read all 30 answers yourself, and find out what your app really gets wrong.

**Must do:** [AI Eval Concepts Explained in 15 Minutes](https://www.youtube.com/watch?v=3rlYBCDK0K4), video by Hamel Husain, 14 min. He explains why you read outputs first and choose measurements later. Watch it while step 1 runs.

**Do this:**

1. First save one answer to every question. You will study the same answers for three days, so you ask the model only once.

   **`evals/collect.py`**

   ```python
   """collect.py: ask every test question once and save the answers, so we can study them."""
   import json
   import time
   from evals.search_eval import load
   from rag import answer

   with open("evals/outputs.jsonl", "w", encoding="utf-8") as f:
       for case in load("evals/cases.jsonl"):
           start = time.time()
           result = answer(case["input"])
           row = {"id": case["id"], "output": result["text"],
                  "files": [hit["file"] for hit in result["hits"]]}
           f.write(json.dumps(row) + "\n")
           print(row["id"], f"{time.time() - start:.0f} s", flush=True)
   ```

   Run it with `uv run python -m evals.collect`.

2. Make a small tool for marking. It shows one answer at a time and saves your note.

   **`evals/label.py`**

   ```python
   """label.py: read each saved answer, mark it, and write one honest note."""
   import json
   from pathlib import Path
   from evals.search_eval import load

   LABELS = Path("evals/labels.jsonl")
   cases = {c["id"]: c for c in load("evals/cases.jsonl")}
   done = {x["id"] for x in load(LABELS)} if LABELS.exists() else set()

   for out in load("evals/outputs.jsonl"):
       if out["id"] in done:
           continue
       case = cases[out["id"]]
       print("\n" + "=" * 60)
       print("QUESTION:", case["input"])
       print("EXPECTED:", case["expected"], "| from", case.get("source", "-"))
       print("ANSWER  :", out["output"])
       print("FOUND   :", out["files"])
       mark = input("pass or fail? (p / f, q = stop for now) ").strip().lower()
       if mark not in ["p", "f"]:
           break
       note = input("one honest note: ")
       with open(LABELS, "a", encoding="utf-8") as f:      # "a" = add to the end of the file
           f.write(json.dumps({"id": out["id"], "passed": mark == "p", "note": note, "group": ""}) + "\n")
   ```

3. Run `uv run python -m evals.label`. Mark all 30. Rules for marking:
   - **Pass or fail only.** No 1 to 5 stars. "Is this good enough for a real user?" has two answers.
   - Write what you **see**, not what you think the cause is. "Says 7 days, the page says 30" is a good note. "Bad" is not.
   - If the answer is right but the source number is wrong, that is a fail. A user would check the wrong page.
4. Open `evals/labels.jsonl`. Read only the failures. Put similar ones together and write a short name in `group`, for example `wrong number`, `half an answer`, `said no but it was there`, `made something up`. Three to six groups are enough.
5. Count them.

   **`evals/count_groups.py`**

   ```python
   """count_groups.py: which kind of failure is the most common?"""
   from collections import Counter
   from evals.search_eval import load

   labels = load("evals/labels.jsonl")
   failures = [x for x in labels if not x["passed"]]
   print(f"{len(labels) - len(failures)} of {len(labels)} passed")
   for group, count in Counter(x["group"] or "NO GROUP YET" for x in failures).most_common():
       print(count, group)
   ```

**Check it worked:** `uv run python -m evals.count_groups` prints your pass count and your groups, with the largest first. No line says `NO GROUP YET`.

**Check yourself:** Why do we read the answers before we choose what to measure?

<details><summary>Answer</summary>

You cannot guess how your app fails. If you choose first, you may measure something that never goes wrong and miss the thing that goes wrong every day. This reading has a name, **error analysis**, and you did a small one in Week 4.

</details>

**If you are stuck:** If you made a wrong mark, open `labels.jsonl` and change `true` to `false` by hand. If all 30 pass, your questions are too easy. Add ten that a confused friend would ask.

**Go further (optional):** [AI Evals: Everything You Need to Know](https://hamel.dev/blog/posts/evals-faq/), by Hamel Husain and Shreya Shankar. It is long. Read only the answer to "Why is error analysis so important". The authors call their advice "sharp opinions", so test it on your own work.

---

## Day 2: Checks that code can do (1 h 45 min)

**Goal:** Let ordinary code find the simple failures: fast, free, and the same every time.

**Must do:** The build below.

**The idea.** A bus conductor does not need a judge to see that a ticket has yesterday's date. Many failures are like that. Code can check four things here:

1. The documents have no answer. Did the app say `NOT_IN_DOCS`?
2. The documents have the answer. Did the search find the right file?
3. Did the app say `NOT_IN_DOCS` although the right file was there?
4. Does the answer contain the numbers that the expected answer contains?

**Do this:**

1. Make this file. Two parts are new. `re` is Python's library for finding patterns in text, and the pattern `\d+` means "one or more digits in a row". A `set` is a collection without repeats, and `a - b` gives the things in `a` that are not in `b`.

   **`evals/checks.py`**

   ```python
   """checks.py: checks that ordinary code can do. Fast, free, and the same every time."""
   import re

   def numbers(text):
       """Every whole number in a text, for example {"20", "2027"}."""
       return set(re.findall(r"\d+", text))

   def check(case, output, files):
       """Return (passed, reason). The first problem found is the reason."""
       said_no = "NOT_IN_DOCS" in output
       if case["expected"] == "NOT_IN_DOCS":
           return (True, "ok") if said_no else (False, "answered, but the documents do not say")
       if not any(file in case["source"] for file in files):
           return False, "search missed the right file"
       if said_no:
           return False, "said NOT_IN_DOCS, but the right file was there"
       plain = re.sub(r"\[\d+\]", "", output)          # remove [1], [2] so they do not count
       missing = numbers(case["expected"]) - numbers(plain)
       if missing:
           return False, f"number missing: {sorted(missing)}"
       return True, "ok"

   if __name__ == "__main__":
       from evals.search_eval import load
       cases = {c["id"]: c for c in load("evals/cases.jsonl")}
       yours = {x["id"]: x["passed"] for x in load("evals/labels.jsonl")}
       for out in load("evals/outputs.jsonl"):
           passed, reason = check(cases[out["id"]], out["output"], out["files"])
           different = "" if passed == yours[out["id"]] else "   <-- you marked it differently"
           print(out["id"], "PASS" if passed else "FAIL", "|", reason + different)
   ```

2. Run `uv run python -m evals.checks`. It needs about a second, because it reads the saved answers.
3. Look at each line with an arrow, and sort them into two lists:
   - *The code was too strict.* Example: the answer says "ten" and the code looks for "10". Or the answer is right, but it came from a second file that your `source` does not name.
   - *The code was too soft.* Example: all numbers are there, but the sentence is wrong.
4. For the too-strict ones, repair the test case or the check. Leave the too-soft ones. They need a reader, and that is tomorrow's work.
5. Turn failures into new cases. For your two largest groups, write one or two **new** questions each that could fail in the same way. Use ids from `q31` on. You will run them on Day 5.

**Check it worked:** Every arrow is in one of your two lists, and you have two to four new cases.

**Check yourself:** The expected answer is "It takes 10 weeks". The app says "It does not take 10 weeks [2]." What does the code say?

<details><summary>Answer</summary>

It says PASS. The right file was found and the number 10 is there. Code sees that the number is present, not what the sentence means. A code check that passes means "no simple problem found", not "correct".

</details>

**If you are stuck:** Do not run `collect` again after you add new cases. If you did, you get `KeyError: 'q31'`, because the new answer has no mark yet. Run `evals.label` again; it asks only for the new ones.

---

## Day 3: A judge, and a test for the judge (1 h 45 min)

**Goal:** Let a model mark the answers that code cannot, and find out how far you can trust it.

**Must do:** [Using LLM-as-a-Judge For Evaluation](https://hamel.dev/blog/posts/llm-judge/), article by Hamel Husain. Read only "Step 3" and "Step 5", about 10 min. You learn why a pass or fail mark with a written reason works better than a score from 1 to 5.

**The danger.** A judge is only another model. While we prepared this course, we gave the same wrong answer to our small model three times. It said "wrong", then "correct", then "partly correct". So before you use a judge, you examine it, the way a new teacher first marks papers that an experienced teacher has already marked. Today you are the experienced teacher.

**Do this:**

1. Make the judge. It writes the reason **before** the mark, so that the mark can follow from the reason.

   **`evals/judge.py`**

   ```python
   """judge.py: ask a model to mark one answer pass or fail."""
   from pydantic import BaseModel
   from llm import EFFORT, MODEL, client

   class Verdict(BaseModel):
       reason: str
       passed: bool

   PROMPT = """You are marking an answer to a question.

   QUESTION: {question}
   EXPECTED ANSWER: {expected}
   ANSWER TO MARK: {output}

   Pass it only if it has the same key facts as the expected answer.
   Different words are fine. Extra correct detail is fine.
   Fail it if a key fact is missing or wrong.
   First give the reason in one sentence. Then give passed: true or false."""

   def judge(case, output):
       prompt = PROMPT.format(question=case["input"], expected=case["expected"], output=output)
       extra = {"reasoning_effort": EFFORT} if EFFORT else {}
       reply = client.chat.completions.parse(
           model=MODEL, messages=[{"role": "user", "content": prompt}],
           response_format=Verdict, temperature=0, max_completion_tokens=300, **extra)
       return reply.choices[0].message.parsed
   ```

2. The judge must see enough bad answers. Make `evals/broken.jsonl` with 10 lines. Take good answers and break each one in a different way: change a number, swap a name, add "not", leave out half.

   ```json
   {"id": "q01", "output": "OpenAI shuts down gpt-4o on 14 June 2028 [1]."}
   {"id": "q03", "output": "It does not take long, even beside school [2]."}
   ```

3. Make the exam for the judge.

   **`evals/check_judge.py`**

   ```python
   """check_judge.py: does the judge agree with you?"""
   from evals.judge import judge
   from evals.search_eval import load

   cases = {c["id"]: c for c in load("evals/cases.jsonl")}
   outputs = {o["id"]: o["output"] for o in load("evals/outputs.jsonl")}
   papers = [(x["id"], outputs[x["id"]], x["passed"]) for x in load("evals/labels.jsonl")]
   papers += [(b["id"], b["output"], False) for b in load("evals/broken.jsonl")]

   agree, total = {True: 0, False: 0}, {True: 0, False: 0}
   for case_id, output, yours in papers:
       if cases[case_id]["expected"] == "NOT_IN_DOCS" or "NOT_IN_DOCS" in output:
           continue                                        # code already checks these
       verdict = judge(cases[case_id], output)
       total[yours] += 1
       if verdict.passed == yours:
           agree[yours] += 1
       else:
           print(f"{case_id}: you {yours}, judge {verdict.passed}. {verdict.reason}", flush=True)

   print(f"\nGood answers: the judge passed {agree[True]} of {total[True]}")
   print(f"Bad answers : the judge caught {agree[False]} of {total[False]}")
   ```

4. Before you see any number, read the rule. **Use the judge only if both are true:**
   - it caught at least 8 of every 10 bad answers, **and**
   - it passed at least 9 of every 10 good answers.

   One number is not enough. A judge that fails everything catches every bad answer, and is still useless. In your test on Day 5 it would mark good answers as failures, and hide real progress.
5. Run `uv run python -m evals.check_judge`. It makes one model call for each paper, so start it and take a short break.
6. Read every disagreement. Sometimes **you** were wrong. Then change your label. Sometimes the prompt was unclear. Then change the prompt **once**, and run it again.
7. Compare the two numbers with the rule. If one of them is too low, do not use the judge. Mark by hand instead, and write that in your report. That is a good result, not a failure: you found out in time.
8. Write in `NOTES.md`: "The judge passed __ of __ good answers and caught __ of __ bad ones."

**Check it worked:** You have two numbers, you have read each disagreement, and you have written down "I use the judge" or "I do not use the judge".

**Check yourself:** 27 of 30 answers are good. A lazy judge passes everything. How often does it agree with you, and why is that number useless?

<details><summary>Answer</summary>

It agrees on 27 of 30, which is 90%. That sounds good, but it caught 0 of 3 bad answers. A judge exists to catch bad answers. So always give the two numbers separately.

</details>

**If you are stuck:** An error about `length` or `NoneType` means the reply was cut off or empty; raise `max_completion_tokens` to 600. If the judge fails nearly every good answer, your `expected` texts are probably too detailed. Keep only the key fact in them.

---

## Day 4: Better, or only lucky? (1 h 45 min)

**Goal:** Put a number on luck, with Class 12 maths.

**Must do:** [Understanding Confidence Intervals](https://www.youtube.com/watch?v=tFWsuO9f74o), video by Dr Nic's Maths and Stats, 4 min. It shows with pictures why a small sample gives a wide range.

**The first idea: one score has a margin.** Your 30 questions are a small sample of everything a user could ask. With 30 other questions you would get another score. If a share *p* of *n* questions passed, the margin of error is about

2 × √( p × (1 − p) / n )

About 95 times in 100, the true pass rate is inside this range. For 21 of 30, p = 0.7, and the margin is 2 × √(0.7 × 0.3 / 30) = 0.17. So the honest result is "70%, give or take 17 points".

**The second idea: compare the same questions.** Two versions answer the same 30 questions. Ignore the questions where nothing changed. Count only the **fixed** ones (failed before, pass now) and the **broken** ones (passed before, fail now). If your change did nothing, each changed question is like a coin toss: fixed or broken, half and half. Then ask how often a fair coin would give a result this good.

**Do this:**

1. By hand: find the margin for 24 of 30, and for 240 of 300. What did ten times more questions do?
2. By hand: 5 questions changed. 4 were fixed and 1 broke. With a fair coin, the chance of 4 or more heads in 5 tosses is (⁵C₄ + ⁵C₅) / 2⁵. How much is that?
3. Make this file and check your sums.

   **`evals/scores.py`**

   ```python
   """scores.py: is a difference real, or could it be luck?"""
   import math

   def margin(passes, n):
       """How far a score can move by luck, in points out of 100."""
       p = passes / n
       return 100 * 2 * math.sqrt(p * (1 - p) / n)

   def compare(old, new):
       """Look at the same cases in two runs. Which were fixed, and which broke?"""
       before = {r["id"]: r["passed"] for r in old}
       fixed = [r["id"] for r in new if r["passed"] and before.get(r["id"]) is False]
       broken = [r["id"] for r in new if not r["passed"] and before.get(r["id"]) is True]
       return fixed, broken

   def luck(fixed, broken):
       """If every change were a coin toss, how often would we see at least this many fixed?"""
       n = fixed + broken
       return sum(math.comb(n, k) for k in range(fixed, n + 1)) / 2 ** n

   if __name__ == "__main__":
       for passes, n in [(21, 30), (24, 30), (240, 300)]:
           print(f"{passes} of {n}: {100 * passes / n:.0f}%, give or take {margin(passes, n):.0f} points")
       for fixed, broken in [(4, 1), (8, 1)]:
           print(f"{fixed} fixed, {broken} broken: {luck(fixed, broken):.2f}")
   ```

   `math.comb(n, k)` is ⁿCₖ from school.

4. Go back to your Week 6 table. Choose the best and the second-best method, and count fixed and broken questions between them. What does `luck` say?
5. Write a rule for yourself in `NOTES.md` before you see new results. For example: "I say *better* only if luck is below 0.05. Otherwise I say *no clear difference*."

**Check it worked:** The program prints this.

```text
21 of 30: 70%, give or take 17 points
24 of 30: 80%, give or take 15 points
240 of 300: 80%, give or take 5 points
4 fixed, 1 broken: 0.19
8 fixed, 1 broken: 0.02
```

**Check yourself:** All 30 of 30 pass. The formula gives a margin of 0. Is your app perfect?

<details><summary>Answer</summary>

No. The formula does not work when p is 0 or 1. Use this instead: if you saw no failure in *n* tries, the true failure rate can still be up to about 3 / *n*. For 30 questions that is 10%, or one wrong answer in ten.

</details>

**If you are stuck:** `ZeroDivisionError` means `n` is 0, so a file was empty.

**Go further (optional):** [A statistical approach to model evaluations](https://www.anthropic.com/research/statistical-approach-to-model-evals), article by Anthropic, 10 min. The same two ideas, used on much larger tests.

---

## Day 5: One command for everything (1 h 45 min)

**Goal:** `uv run python -m evals.run` tests the whole app and writes a report.

**Must do:** The build below. It joins the pieces from Days 2, 3 and 4.

**Plan your time.** This day has three runs. The first two ask every question, so each can take 10 to 30 minutes, and longer with the judge. Start the first one (step 2) before a meal. The third one asks only ten questions. Do not start two runs at once, because only one program can open the database.

**Do this:**

1. Make this file. Read the text at the top first: it lists the five ways to use it.

   **`evals/run.py`**

   ```python
   """run.py: run every test case, check it, write a report, compare with a saved baseline.

   uv run python -m evals.run              run all cases
   uv run python -m evals.run --judge      also ask the judge
   uv run python -m evals.run --compare    show what changed since the baseline
   uv run python -m evals.run --save       keep this run as the new baseline
   uv run python -m evals.run --quick      only ten questions that passed in the baseline
   """
   import json
   import shutil
   import sys
   import time
   from pathlib import Path
   from evals.checks import check
   from evals.judge import judge
   from evals.scores import compare, luck, margin
   from evals.search_eval import load
   from rag import answer

   RESULTS, BASELINE = Path("evals/results.jsonl"), Path("evals/baseline.jsonl")

   def run_case(case, use_judge):
       """Ask one question, check the answer, and return one result."""
       start = time.time()
       result = answer(case["input"])
       seconds = round(time.time() - start, 1)
       files = [hit["file"] for hit in result["hits"]]
       passed, reason = check(case, result["text"], files)
       if passed and use_judge and case["expected"] != "NOT_IN_DOCS":
           verdict = judge(case, result["text"])
           passed, reason = verdict.passed, "judge: " + verdict.reason
       return {"id": case["id"], "output": result["text"], "passed": passed, "reason": reason,
               "seconds": seconds, "tokens_in": result["tokens_in"], "tokens_out": result["tokens_out"]}

   def make_report(results, old=None):
       """Return the report as a list of lines."""
       passes, n = sum(r["passed"] for r in results), len(results)
       lines = [f"# Report, {time.strftime('%Y-%m-%d')}", "",
                f"Passed {passes} of {n} = {100 * passes / n:.0f}%, "
                f"give or take {margin(passes, n):.0f} points", "",
                f"Average time: {sum(r['seconds'] for r in results) / n:.1f} s"]
       if old:
           fixed, broken = compare(old, results)
           lines += ["", f"Fixed: {len(fixed)} {fixed}", "", f"Broken: {len(broken)} {broken}"]
           if fixed or broken:
               lines += ["", f"Chance of this many fixed by luck alone: {luck(len(fixed), len(broken)):.2f}"]
       lines += ["", "## Failures", ""]
       lines += [f"- {r['id']}: {r['reason']}" for r in results if not r["passed"]]
       return lines

   if __name__ == "__main__":
       old = load(BASELINE) if "--compare" in sys.argv else None
       quick = "--quick" in sys.argv
       cases = load("evals/cases.jsonl")
       if quick:
           good = [r["id"] for r in load(BASELINE) if r["passed"]]
           cases = [c for c in cases if c["id"] in good and c["expected"] != "NOT_IN_DOCS"][:10]
       results = []
       with open(RESULTS, "w", encoding="utf-8") as f:
           for case in cases:
               r = run_case(case, "--judge" in sys.argv)
               results.append(r)
               f.write(json.dumps(r) + "\n")
               print(r["id"], "PASS" if r["passed"] else "FAIL", "|", r["reason"], flush=True)

       report = make_report(results, old)
       Path("evals/report.md").write_text("\n".join(report) + "\n", encoding="utf-8")
       print("\n" + "\n".join(report))
       if "--save" in sys.argv and not quick:       # ten questions are not a baseline
           shutil.copy(RESULTS, BASELINE)
           print("\nSaved as the new baseline")
   ```

2. Save your baseline: `uv run python -m evals.run --save`. Add `--judge` only if your judge met **both** parts of the rule from Day 3: it caught at least 8 of every 10 bad answers, and it passed at least 9 of every 10 good ones. **From now on, always use the same choice**, or the scores cannot be compared.
3. Change nothing, and run it again: `uv run python -m evals.run --compare` (with `--judge` if you used it before). While it runs, read `run.py` line by line, and say what each function gives back. Did any answer change?
4. Now break the app on purpose. In `rag.py`, change `k=5` to `k=1`. Run `uv run python -m evals.run --compare --quick`, again with `--judge` if you used it before. All ten questions passed before, so every failure now is damage or noise. Read the report, then change `k` back to 5.
5. Commit the code, `evals/cases.jsonl` and `evals/baseline.jsonl`.

**Check it worked:** After step 4 the report lists some ids under `Broken`. If it lists none, ten questions may be too few: run the same thing once without `--quick`. If that also finds nothing, your test cannot see a serious fault, and you need harder questions.

**Check yourself:** In step 3 you changed nothing, but one answer may still be different. What does that tell you?

<details><summary>Answer</summary>

Models are not perfectly repeatable, not even at temperature 0 on every system. So one or two changed answers can be noise. Now you know how much noise your test has, and you will not celebrate it as progress.

</details>

**If you are stuck:** `No such file or directory: 'evals/baseline.jsonl'` means you used `--compare` or `--quick` before `--save`. For a trial before you have a baseline, write `load("evals/cases.jsonl")[:3]` in the last part of `run.py`, so that only three cases run. Change it back afterwards.

---

## Day 6: Repair the biggest group (1 h 45 min)

**Goal:** Change one thing, and show with numbers whether it helped.

**Must do:** The work below. This is the daily work of an AI engineer: read, change one thing, measure.

**Do this:**

1. Take your largest failure group from Day 1. Before you repair it, print the prompt for one failed question, as in Week 5, Day 5. Is the fact in the passages? Your answer decides the repair.

   | What you see | One thing to try |
   |---|---|
   | The right file is not found | Give the model 8 chunks and not 5, or repair how that file is cut |
   | The right file is found, but the wrong part of it | Smaller chunks, or the reranker |
   | It says `NOT_IN_DOCS` although the fact is there | Make the rule softer: "if none of the passages helps" |
   | It answers although the documents do not say | Make the rule stricter, and add one example of a `NOT_IN_DOCS` answer |
   | Half an answer | Ask for "every step" or "every item" in the rules |
   | A wrong number, but the passage is right | Ask it to copy numbers exactly as they are written |

2. Write your guess in `NOTES.md`: "I will change __. I expect group __ to shrink from __ to about __."
3. Make **one** change. If you change how the text is cut, build the index again.
4. Start `uv run python -m evals.run --compare`. While it runs, open `evals/outputs.jsonl` and read the saved answers of another failure group.
5. Read the fixed and the broken questions, and write both counts in `NOTES.md`. You need them tomorrow. Then decide by the rule you wrote on Day 4: keep the change, or undo it.
6. If you keep it, make this run the new baseline: copy `evals/results.jsonl` over `evals/baseline.jsonl`. If not, undo it and write down what you learned. **If the change was about cutting the text, build the index again after you undo it** (`uv run python store.py`). Otherwise the app still searches the changed chunks. If you have time, try one more change.

**Check it worked:** `NOTES.md` has a guess, a result and a decision. A change that did not help counts as finished work.

**Check yourself:** You repair question after question until all 30 pass. Why can the app still be bad for a new user?

<details><summary>Answer</summary>

You have fitted the app to these 30 questions. It is like learning last year's exam paper by heart. That is why you need questions you have never used for repairs. In Week 8, three real people will give you some.

</details>

**If you are stuck:** If every change breaks as much as it repairs, the small model may be at its limit. Write that down as a result. It is a good reason to compare another model later.

---

## Day 7: Write the report (1 h 30 min)

**Goal:** Version 0.3 is on GitHub, with a report that a stranger can trust.

**Do this:**

1. Start `uv run python -m evals.run --compare` one last time, and write the report while it runs. It checks that nothing broke since your last saved baseline.
2. Make `EVALS.md`. Copy this form and fill it in with your own numbers. The counts for "Fixed" and "Broken" are in your notes from Day 6.

   ```markdown
   # How well does docs-rag work?

   Tested on __ questions, __ of them not answerable from the documents.
   Model: __ · Search: __ · Date: __

   | Version | Passed | Margin | Fixed | Broken |
   |---|---|---|---|---|
   | Baseline (v0.2) | __ of __ | ± __ | - | - |
   | v0.3 | __ of __ | ± __ | __ | __ |

   My conclusion: __ (better / no clear difference / worse), because __.

   ## The judge
   It passed __ of __ good answers and caught __ of __ bad ones. So I used it / did not use it.

   ## Five failures
   1. Question: __ · It said: __ · Right answer: __ · My guess at the cause: __

   ## What this test does not show
   __
   ```

3. For the last part, think about people. Who wrote the questions? Only you? In one language? Did anyone test rude, very long or very vague questions?
4. Put a link to `EVALS.md` near the top of your README.
5. Read the result of the run from step 1. If it is fine, commit, and tag this version:

   ```bash
   git tag v0.3 && git push --tags
   ```

   In older Windows PowerShell, run the two commands on separate lines.

6. Close this page and write five sentences from memory: what error analysis is, what code can check, what a judge can get wrong, what the margin means, and what your change did.

**Check it worked:** Someone who has never seen your app can say from `EVALS.md` how good it is, how sure you are, and where it fails.

---

## The build: `docs-rag` v0.3

**Basic version** (Core)

- 30 answers marked by you, with failure groups and counts.
- Code checks for the right file, for `NOT_IN_DOCS` and for numbers.
- A pass or fail judge that has been tested against your own marks, and is used only if it is good with both good and bad answers.
- One command that runs all cases, compares with a baseline, and writes a report.
- One repair with a guess, a measurement and a decision.

```text
docs-rag/
  EVALS.md
  evals/
    cases.jsonl
    label.py            and collect.py, count_groups.py
    checks.py
    judge.py            and check_judge.py, broken.jsonl
    scores.py
    run.py
    baseline.jsonl      and report.md
```

The report has this form. The marks `__` are for your own numbers.

```text
Passed __ of 33 = __%, give or take __ points
Average time: __ s
Fixed: _ ['q__']
Broken: _ []
Chance of this many fixed by luck alone: 0.__
```

**Stretch version** (Go further)

- **Keep some papers closed.** Split your labels in half. Improve the judge prompt with one half only, and report its two numbers on the other half.
- **Two judges.** Add a second judge from a different model family. Where they disagree, read the answer yourself. How much reading does this save?
- **Is every sentence supported?** Write a second judge that sees the passages, not the expected answer, and marks whether each sentence of the answer is supported by them. This is often called *faithfulness*.
- **Try a decision model as the judge.** A chat model writes an essay. A **decision model** ticks a box and says how sure it is. It answers yes or no, picks one choice from your list, or gives a score, and it adds a probability. It gives no reason, so you cannot read why it said no. Ollama added such models in September 2026, and its [Decision page](https://docs.ollama.com/capabilities/decision) shows all three kinds of question (10 min).

  You need Ollama 0.40.4 or newer; `ollama --version` shows yours. Get a small one (834 MB) and ask it one question:

  ```bash
  ollama pull tev1:0.8b
  ollama run tev1:0.8b "Expected: It takes 10 weeks. Answer: It does not take 10 weeks." --ask "Does the answer have the same key facts as the expected answer?"
  ```

  Then let it sit the same exam as your judge. Make this file:

  **`evals/decide.py`**

  ```python
  """decide.py: a decision model as the judge. It gives a probability, not a reason."""
  import json
  from urllib.request import Request, urlopen
  from evals.judge import Verdict

  CUTOFF = 0.5      # pass the answer only if the probability of "yes" is at least this

  def judge(case, output):
      body = {
          "model": "tev1:0.8b",
          "state": {"question": case["input"], "expected": case["expected"], "answer": output},
          "questions": {"same_facts": {
              "type": "noul",       # Ollama's name for a yes/no question
              "instructions": "Does `answer` have the same key facts as `expected`?"}},
      }
      request = Request("http://localhost:11434/v1/systemone", json.dumps(body).encode(),
                        {"Content-Type": "application/json"})
      with urlopen(request, timeout=300) as reply:
          yes = json.load(reply)["answers"]["same_facts"]["noul"]
      return Verdict(reason=f"probability of yes: {yes:.2f}", passed=yes >= CUTOFF)
  ```

  In `check_judge.py`, change the first import to `from evals.decide import judge`, and run it again. Compare the two numbers with those of your chat judge. Then try a cutoff of 0.8: does it catch more bad answers, and how many good ones does it lose? The probability is the model's own estimate, not a promise. The [model's page](https://ollama.com/library/tev1) reports that this small one was right in about 64 of 100 decisions in one test, so the rule from Day 3 still decides. (In December 2026 that page still said that these models do not work in the terminal. They do since Ollama 0.40.4.) We tested `decide.py` only against a pretend server, and we have not run the model. OpenAI sells the same idea as its [Decisions API](https://developers.openai.com/api/docs/guides/decisions); it is paid, and you do not need it.
- **Try a ready-made tool.** [promptfoo](https://www.promptfoo.dev/docs/getting-started/) runs tests from one settings file and shows the results as a table. It is open source; OpenAI [announced in March 2026](https://openai.com/index/openai-to-acquire-promptfoo/) that it would buy the company. [Ragas](https://docs.ragas.io/en/stable/) has ready-made scores for RAG. Many tutorials show its old commands, so check the [guide to version 0.4](https://docs.ragas.io/en/stable/howtos/migrations/migrate_from_v03_to_v04/). For either tool, ask: does it measure *your* failure groups?

## You are done when

- [ ] `evals/labels.jsonl` has your mark and a note for 30 answers, and each failure has a group.
- [ ] `evals/checks.py` runs on saved answers and needs no model.
- [ ] You can say how many good answers your judge passed, how many bad ones it caught, and whether both numbers were high enough to use it.
- [ ] `evals.run --compare` lists fixed and broken questions.
- [ ] When you broke the app on purpose, the test noticed.
- [ ] `EVALS.md` has a margin, five failures and a part about what the test does not show.
- [ ] `docs-rag` is on GitHub with the tag `v0.3`.

## Common mistakes

1. **Starting with a tool.** A dashboard full of scores does not know what your users need. Read the answers first.
2. **Trusting a judge that nobody examined.** Test it against your own marks, and report good and bad answers separately.
3. **Writing "80%" without a margin.** With 30 questions, 80% means "between about 65 and 95".
4. **Changing several things before you measure.** You will not know which one worked.
5. **Hiding failures.** A report without failures looks like advertising. Five honest failures make the rest believable.

---

Checked: December 2026. Next check due: June 2027.

← [Week 6: Better Search, Files and Images](./WEEK-06.md) · [All weeks](../README.md) · [Week 8: Ship It](./WEEK-08.md) →
