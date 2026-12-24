# Appendix: Optional Extras

Nothing here is needed to finish the course. Read a part when a week sends you here, or when you want more after Week 16.

- [Optional tracks](#optional-tracks): web apps, voice, reward training, cloud
- [Code benchmarks](#code-benchmarks): public tests for coding models, and why they go stale
- [MLOps](#mlops): keeping AI systems healthy in a team
- [How to read a paper](#how-to-read-a-paper)
- [Paper list](#paper-list)

---

## Optional tracks

Pick **one**, after Week 16. Each is a direction, not a checklist.

### Web apps with TypeScript and React

**Why:** Gradio is good for a first screen. Most public websites are made with JavaScript or TypeScript, which is JavaScript with type checks. In our count of 335 job posts for AI engineers (December 2026), about a third named one of them.
**Start:** [Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) by MDN. Free, and written for beginners.
**Then:** [AI SDK](https://ai-sdk.dev/docs/introduction) by Vercel, a TypeScript library for AI chat pages.
**Small project:** give `docs-rag` a new chat page that shows each source as a link.

### Voice

**Why:** people who cannot type well can still talk. A voice app has three parts in a row: speech to text, a model, and text to speech.
**Start:** [Creating a voice assistant](https://huggingface.co/learn/audio-course/chapter7/voice-assistant), from Hugging Face's free audio course.
**Then:** [LiveKit Agents](https://docs.livekit.io/agents/), for live conversations. Harder, and needs an account.
**Small project:** ask `docs-rag` a question by voice and read the answer on the screen.

### Reward training (GRPO)

**Why:** Week 10 shows this idea in pictures. The model tries many answers, and gets a point when a check passes. It suits tasks where code can check the answer, such as maths.
**Start:** [Reinforcement Learning Guide](https://unsloth.ai/docs/get-started/reinforcement-learning-rl-guide) by Unsloth. It begins from the basics.
**Then:** [GRPO Trainer](https://huggingface.co/docs/trl/grpo_trainer), the page for TRL, which you used in Week 9.
**Know first:** this needs a GPU and patience. It is not a laptop task.

### Cloud (AWS, Google Cloud, Azure)

**Why:** many companies run their apps on rented computers in the cloud. The ideas from Week 8, such as containers, logs, limits and secrets, are the same there.
**Be careful:** Google's free trial, for example, [asks for a card or another payment method](https://docs.cloud.google.com/free/docs/free-cloud-features). A machine you forget keeps costing money. If you are under 18, wait, or do this with an adult.
**For later:** [Azure for Students](https://azure.microsoft.com/en-us/free/students) needs no credit card, but it is only for full-time university students.

---

## Code benchmarks

A **benchmark** is a public test that many people run. Code benchmarks ask a model to write or fix code, and then run hidden tests.

| Benchmark | What it asks | What to know |
|---|---|---|
| [HumanEval](https://arxiv.org/abs/2107.03374) (2021) | Write 164 small Python functions | Most modern models have probably seen it. OpenAI marks its [own code for it](https://github.com/openai/human-eval) as no longer maintained |
| [SWE-bench Verified](https://www.swebench.com/) (2024) | Fix 500 real bugs from GitHub projects | OpenAI stopped reporting it in February 2026 |
| [Terminal-Bench](https://www.tbench.ai/) | Finish tasks in a terminal | At version 4.1 in December 2026. Hard for small models |

### Why benchmarks go stale

Think of an exam paper that leaked. High marks no longer prove much. The same happens here:

1. **The answers leak into training data.** This is called *contamination*.
2. **Some questions are broken.** OpenAI studied 138 hard tasks from SWE-bench Verified and found real problems in 59.4% of them. It then [stopped reporting the score](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/).
3. **The replacement can have the same problem.** At first OpenAI recommended a newer set, SWE-bench Pro. In July 2026 it estimated that about 30% of those tasks were broken, and [took its advice back](https://openai.com/index/separating-signal-from-noise-coding-evaluations/).

**The lesson:** use public benchmarks for practice. For a decision, trust a small test set that you wrote for your own problem. That is why the capstone uses your own cases.

### Try HumanEval safely

These tests run code written by a model. **Never run such code directly on your computer.** [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/src/inspect_evals/humaneval) runs it inside Docker by default. Start Docker and Ollama first. As always, run `uv init` from your `ai-course` folder, not inside another project.

```bash
uv init --no-package --python 3.12 humaneval-try
cd humaneval-try
uv add inspect-evals openai
uv run inspect eval inspect_evals/humaneval --limit 10 --model ollama/qwen3.5:2b
```

We have not run this. The commands follow the project's page and the [Inspect documentation](https://inspect.aisi.org.uk/providers.html). With 10 tasks, one task is 10 points, so do not compare models with it.

### Try SWE-bench Verified Mini

[SWE-bench Verified Mini](https://huggingface.co/datasets/MariusHobbhahn/swe-bench-verified-mini) is a fixed list of 50 tasks from the full 500. Its author says it needs about 5 GB of storage in place of 130 GB. This is an optional exercise for Week 16, Track B.

**Before you start**
- You need Docker, and a hosted model that you pay for. The 2B local model is too weak for these tasks, in our opinion.
- For the full test, the [SWE-bench project](https://github.com/SWE-bench/SWE-bench) recommends 120 GB of free disk, 16 GB of memory, 8 processor cores and an x86_64 machine. The Mini set needs less disk.
- **Cost = tasks × versions × price per task.** On the public results page, runs from February 2026 cost about $0.05 to $0.96 per task, depending on the model. So 50 tasks once would be about $2.50 to $48. Try 3 tasks first, then multiply.
- Set a hard limit on the provider's website, and in the terminal: `export MSWEA_GLOBAL_COST_LIMIT=2` (US dollars).

The agent here is [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent), a well-known small one of about 100 lines. Use it as the baseline that your own agent must beat. Start again from your `ai-course` folder.

```bash
uv init --no-package --python 3.12 swebench-try
cd swebench-try
uv add swebench mini-swe-agent

# 1. Check your setup with the known correct answer to one task
uv run swebench eval verified --gold -i sympy__sympy-20590 --run-id check

# 2. Let the baseline agent try the first 3 tasks
uv run mini-extra swebench --subset MariusHobbhahn/swe-bench-verified-mini --split test \
  --slice 0:3 --model <provider/model> --workers 1 -o runs/baseline

# 3. Grade its answers with the hidden tests
uv run swebench eval MariusHobbhahn/swe-bench-verified-mini \
  -p runs/baseline/preds.json --run-id baseline-1 -j 2
```

**We have not run these three steps**, because they cost money and large downloads. We checked the options against the `--help` text of both programs on 24 December 2026. On Windows, write step 2 and step 3 on one line, without the `\`.

**Rules for an honest result**
- The agent must never see the hidden tests. It may run only the project's own tests and tests that it writes.
- Give the agent no internet, and no later Git history. The answer may be in there.
- Use a new `--run-id` each time, or you may read old results.
- Write "practice on a public set that models have probably seen" next to your score. Show a margin of error, as in Week 7.

---

## MLOps

**MLOps** means the habits and tools that keep AI systems healthy when a team works on them for months. You already did part of it: tests that run on each push (Week 8), dataset and model cards (Weeks 9 and 10), cost logs (Week 12), and regression checks (Weeks 7 and 15).

| Topic | In plain words | You need it when |
|---|---|---|
| Data versioning | Git for large data files | Two people change the same dataset |
| Experiment tracking | A lab notebook that fills itself in | You have more training runs than you can remember |
| Model registry | A list of which model is live, and who approved it | Test and live systems use different models |
| Pipelines | Jobs that start by themselves, in the right order | You retrain or re-index every night |
| Drift monitoring | Noticing that the world changed and quality fell | Your app has been live for months |
| Careful releases | Give the new version to a few users first | A bad release would hurt people |

**Three small steps you can add to your own repos**
1. Log each Week 9 and 10 training run with [MLflow](https://mlflow.org/docs/latest/ml/getting-started/quickstart/). It runs on your laptop.
2. Track the `small-finetune` data files with [DVC](https://doc.dvc.org/start), so you can go back to an old dataset.
3. Run the same 10 test questions against your live app once a week. If the score falls, find out why.

**A full course or book, if you want one**
- [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) by DataTalks.Club: free and self-paced, with a final project. Good for people who like exercises.
- [Made With ML](https://madewithml.com/) by Goku Mohandas: free lessons with code, from design to live system.
- [Chip Huyen's books](https://huyenchip.com/books/): *AI Engineering* (2025) fits this course best. *Designing Machine Learning Systems* (2022) is about the wider system. They are paid; ask a library. The [free companion page](https://github.com/chiphuyen/aie-book) for *AI Engineering* has useful links.

---

## How to read a paper

A **paper** is a report by researchers. You do not need papers to finish this course. When you try one, do not read it from start to end like a story. Read it three times, and go deeper each time. The method is from S. Keshav's [How to Read a Paper](https://web.stanford.edu/class/ee384m/Handouts/HowtoReadPaper.pdf), a short PDF.

| Pass | Time | What to read | Stop and ask |
|---|---|---|---|
| 1 | 5 to 10 minutes | Title, summary, introduction, headings, conclusion | What is the one new idea? Do I need it? |
| 2 | About 1 hour | The text and every picture and table. Skip the proofs | Can I explain it to a friend? |
| 3 | Several hours | Everything, with the maths | Could I rebuild a small part? What did they assume? |

Most of the time, stop after pass 1 or 2.

**Tips**
- Look at the pictures first. The main idea is often in one of them.
- Write three sentences afterwards: the problem, the idea, and one thing you doubt.
- You may ask an AI model to explain a paragraph. Do pass 1 yourself first. If you cannot explain the paper afterwards without the AI, read that part again.
- A paper shows what worked in the authors' tests. It may not work on your problem. Measure it.

---

## Paper list

**Read one of these.** Do pass 1 and pass 2, after the week in the last column.

| Paper | Why it matters | After |
|---|---|---|
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017) | It introduced the transformer. Look closely at Figure 1 | Week 2 |
| [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) (2020) | It gave RAG its name | Week 5 |
| [LoRA](https://arxiv.org/abs/2106.09685) (2021) | The small-matrix trick you use yourself | Week 9 |
| [ReAct](https://arxiv.org/abs/2210.03629) (2022) | Think, act, look, repeat: the agent loop. The friendliest of the four | Week 13 |

**For later**

| Paper | The idea in one line | After |
|---|---|---|
| [BPE for rare words](https://arxiv.org/abs/1508.07909) | Build words from common pieces | Week 1 |
| [GPT-2](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) (PDF) | A model that learned many tasks by guessing the next word | Week 2 |
| [Contextual retrieval](https://www.anthropic.com/research/contextual-retrieval) (article) | Add a line of context to each chunk before you index it | Week 6 |
| [HyDE](https://arxiv.org/abs/2212.10496) | Search with a made-up answer in place of the question | Week 6 |
| [LLM as a judge](https://arxiv.org/abs/2306.05685) | When a model can mark another model, and when it is unfair | Week 7 |
| [QLoRA](https://arxiv.org/abs/2305.14314) | Fine-tune a model stored in 4 bits | Week 10 |
| [DPO](https://arxiv.org/abs/2305.18290) | Learn from "this answer is better than that one" | Week 10 |
| [DeepSeekMath](https://arxiv.org/abs/2402.03300) | The paper that introduced GRPO | Week 10 |
| [vLLM and PagedAttention](https://arxiv.org/abs/2309.06180) | Waste less memory when many people use one model | Week 11 |
| [Speculative decoding](https://arxiv.org/abs/2211.17192) | A small model guesses ahead, a big model checks | Week 11 |
| [Toolformer](https://arxiv.org/abs/2302.04761) | A model that taught itself to use tools | Week 13 |
| [SWE-bench](https://arxiv.org/abs/2310.06770) | Test a model on real GitHub bugs | Week 15 |
| [SWE-agent](https://arxiv.org/abs/2405.15793) | Tools designed for an agent help it work better | Week 16 |

One paper a month is plenty.

---
Checked: December 2026. Next check due: June 2027.

← [All weeks](./README.md) · [Tools](./TOOLS.md) · [Glossary](./GLOSSARY.md)
