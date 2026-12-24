# AI Engineer Roadmap

**A free 16-week path from your first small program with AI to a tested app that solves one real problem for one real person.**

[![Weeks](https://img.shields.io/badge/weeks-16-4c6ef5)](#the-16-weeks)
[![Repos](https://img.shields.io/badge/repos_you_build-10-4c6ef5)](#the-10-repos-you-will-build)
[![Time](https://img.shields.io/badge/time-about_12_hours_a_week-4c6ef5)](#how-long-it-takes)
[![License: MIT](https://img.shields.io/badge/license-MIT-2f9e44)](./LICENSE)
[![Last update](https://img.shields.io/github/last-commit/abhishekdubey331/AI-Engineer-RoadMap?label=last%20update&color=868e96)](https://github.com/abhishekdubey331/AI-Engineer-RoadMap/commits)

An **AI engineer** builds useful apps around AI models. Think of a car. Some people design engines. An AI engineer builds the car around the engine: the steering, the brakes, the dashboard and the safety tests.

This course teaches that work in small daily steps. Each day has one or two things to read or watch, one thing to do, and a way to check that it worked. Everything in the Core path is free and runs on your own laptop.

## Start here

| You are... | Go to |
|---|---|
| **New to coding** | [Phase 0: Start From Zero](./PHASE-0.md). 10 steps, about 80 hours. You need only school maths |
| **Able to code a little** | The [5-minute self-check](./PREREQUISITES.md), then [Week 1](./weeks/WEEK-01.md) |
| **Here for one topic** | The [table of weeks](#the-16-weeks). Each week says what you need to know first |

Do one thing today, whichever door you take: make a free [Hugging Face account](https://huggingface.co/join) and confirm your email. It must be more than 30 days old before it can host your app in Week 8.

## Who this is for

- School and college students. We write for a reader of about 17 who knows Class 12 maths. English can be your second language.
- Programmers who want to add AI skills.
- Teachers and study groups who want ready-made weekly plans.

It is **not** a course for AI researchers, and it does not train very large models from zero.

## The 16 weeks

You go from "what is a token?" to a published app by Week 8, and then to your own model, safety work and agents.

### Month 1: Foundations

| Week | Topic | You build | In one line |
|:---:|---|---|---|
| 1 | [Tokens and Embeddings](./weeks/WEEK-01.md) | `token-budget` | How text becomes numbers, and why that costs money |
| 2 | [Inside the Transformer](./weeks/WEEK-02.md) | `mini-gpt` | How a model decides which words matter |
| 3 | [Run Open Models and Choose One](./weeks/WEEK-03.md) | `local-llm-bench` | Run models at home and compare them fairly |
| 4 | [Prompts, Structured Output and Tools](./weeks/WEEK-04.md) | `answer-checker` | Get answers that your program can use |

### Month 2: Build and Ship an App

| Week | Topic | You build | In one line |
|:---:|---|---|---|
| 5 | [RAG: Answer From Documents](./weeks/WEEK-05.md) | `docs-rag` v0.1 | Give the model an open book |
| 6 | [Better Search, Files and Images](./weeks/WEEK-06.md) | `docs-rag` v0.2 | Find the right page more often |
| 7 | [Evals: Prove It Works](./weeks/WEEK-07.md) | `docs-rag` v0.3 | Test an AI app, and know when a better score is only luck |
| 8 | [Ship It](./weeks/WEEK-08.md) | `docs-rag` v1.0 | Put your app where other people can use it |

### Month 3: Your Own Model, Run Well

| Week | Topic | You build | In one line |
|:---:|---|---|---|
| 9 | [Fine-Tuning 1: Data and a First LoRA](./weeks/WEEK-09.md) | `small-finetune` v0.1 | Teach a small model one narrow job |
| 10 | [Fine-Tuning 2: Improve and Publish](./weeks/WEEK-10.md) | `small-finetune` v0.2 | Fix the data first, then share the model honestly |
| 11 | [Make It Small and Serve It](./weeks/WEEK-11.md) | `model-serving-bench` | Trade size, speed and quality |
| 12 | [Reliability, Cost and Safety](./weeks/WEEK-12.md) | `ai-gateway` | Handle failures, limit the bill, attack your own app |

### Month 4: Agents and Capstone

| Week | Topic | You build | In one line |
|:---:|---|---|---|
| 13 | [Tools and Agents by Hand](./weeks/WEEK-13.md) | `code-helper-agent` v0.1 | A model that picks its next step, inside a safe box |
| 14 | [Context, Memory and Orchestration](./weeks/WEEK-14.md) | `code-helper-agent` v0.2 | Decide what the agent sees and remembers, and review a change made by a coding agent |
| 15 | [Agent Evals and Tracing](./weeks/WEEK-15.md) | `code-helper-agent` v0.3 | Measure an agent that behaves differently each time |
| 16 | [Capstone: One Real Problem, One Real Person](./weeks/WEEK-16.md) | `capstone` | Help someone you know, and prove that it helps |

**Did you come here from an old link?** In December 2026, Weeks 7 to 12 changed topic, and the final project changed too. Please use the table above.

## The 10 repos you will build

A repo is a project folder whose history is saved on GitHub. Some weeks improve an earlier repo, because real work is mostly improving things.

| Repo | Weeks | What it does |
|---|:---:|---|
| `token-budget` | 1 | Counts tokens and estimates the cost of a file |
| `mini-gpt` | 2 | A tiny GPT trained on an old public-domain book |
| `local-llm-bench` | 3 | Chats with local models and compares two of them on 20 questions |
| `answer-checker` | 4 | Checks a short answer against a marking scheme |
| `docs-rag` | 5 to 8 | Answers questions from documents and shows the source |
| `small-finetune` | 9, 10 | Turns a messy class message into clean data |
| `model-serving-bench` | 11 | Compares one model at several sizes |
| `ai-gateway` | 12 | Sits between an app and a model: saves cost, retries, sets limits |
| `code-helper-agent` | 13 to 15 | Reads, edits and tests a small code folder |
| `capstone` | 16 | Your own idea, for one real person |

## How long it takes

| Pace | Hours a week | Phase 0 | Weeks 1-16 |
|---|---|---|---|
| Student, beside school | about 8 | 10 weeks | about 24 weeks |
| Normal | about 12 | 7 weeks | 16 weeks |
| Normal plus Go further | about 18 | 5 weeks | 16 weeks |

These are our estimates. Nobody has timed them yet. Pause for exams.

**Weeks 2, 12 and 16 may each take you two weeks.** So at the normal speed, 16 to 19 weeks is on time, not late. The coding project in Week 16 (Track B) can add one more week. At the other speeds, leave some extra time too.

Every week has two levels. **Core** is for everyone. **Go further** is optional and goes deeper. You can finish the whole course on Core alone.

## How to work through a week

1. Read the whole week once, without a computer.
2. Do one day at a time. Finish the "Check it worked" line before you go on.
3. Build the project yourself. Watching a video feels like progress, but building is where you learn.
4. Push your work to GitHub on Day 7, even if it is not perfect.
5. Write five sentences: what worked, what failed, what surprised you.
6. Move on. If a week took twice as long as planned, that is normal.

**About using AI to study:** up to the end of Week 4, AI may explain and quiz you, but it may not write your project code. From Week 5 it may help, if you can explain every line. See [the four rules and the reason](./TOOLS.md#rules-for-using-ai-while-you-learn).

## What you need

- **A laptop** with Windows, Mac or Linux. We think 8 GB of memory is the minimum, but we have not tested that. Our own tests ran on one Linux laptop with more memory and no graphics card in use. With 8 GB, the Docker days in Weeks 8 and 13 may be very slow or may not work. Both weeks say what to do then.
- **About 30 GB of free disk space** (our estimate), and Wi-Fi for a few large downloads.
- **Two free accounts:** GitHub and Hugging Face. Both allow ages 13 and up.
- **Money: nothing** for the Core path. No paid API, no bank card, no graphics card.

The main tools are Python, uv, VS Code, Git, Ollama for local models, Qdrant for search, Gradio for screens, Docker, FastAPI, TRL for fine-tuning, llama.cpp for serving, and LangGraph for agents. [TOOLS.md](./TOOLS.md) has setup steps, model names, age rules for accounts, prices, and a table for when something breaks.

## Honest expectations

- **This course gives you skill and proof of work. It does not promise a job.** On 24 December 2026 we counted 335 public job posts for AI engineers, mostly from US technology companies. Only 8 had a junior, graduate or intern title.
- What helps at any stage is work that people can open and check: an app, its tests, and an honest list of what it gets wrong. That is what you build here.
- Small free models make many mistakes. That is useful, because you learn to find and measure mistakes.
- Some steps have not been tested on every system. Where we know that, the page says so.
- AI tools change fast. Each week file shows the date it was last checked.

## All the files

| File | What it is for |
|---|---|
| [PHASE-0.md](./PHASE-0.md) | Learn to code first, in 10 steps |
| [PREREQUISITES.md](./PREREQUISITES.md) | A 5-minute check of where to start |
| [TOOLS.md](./TOOLS.md) | Setup, models, accounts, prices, fixing problems |
| [GLOSSARY.md](./GLOSSARY.md) | The new words of the course, one line each |
| [APPENDIX.md](./APPENDIX.md) | Optional tracks, public benchmarks, MLOps, reading papers |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | How to fix or improve this course |

## Contributing

Found a broken link, a confusing sentence or a step that failed? Please [open an issue](https://github.com/abhishekdubey331/AI-Engineer-RoadMap/issues). Reports from beginners are the most useful ones. [CONTRIBUTING.md](./CONTRIBUTING.md) has the details. If the course helps you, a star helps other learners find it.

## Thanks

This course points to free work by many teachers. Special thanks to [3Blue1Brown](https://www.3blue1brown.com/), [Andrej Karpathy](https://karpathy.ai/), [Sebastian Raschka](https://magazine.sebastianraschka.com/), [Maarten Grootendorst](https://newsletter.maartengrootendorst.com/), [Hamel Husain](https://hamel.dev/), [Simon Willison](https://simonwillison.net/), [Hugging Face](https://huggingface.co/learn), and everyone who keeps the open-source tools alive. If your work is listed and you want a link or credit changed, please open an issue.

## Licence

[MIT](./LICENSE). You may use, copy and change this course, also for teaching. The linked videos, articles and books have their own licences.

## The final rule

> Every week must produce a working artifact.<br>
> Every model change must have an eval.<br>
> Every eval must have a report.<br>
> Every report must include failure cases.

An *artifact* is something you made that others can open. An *eval* is a repeatable test of an AI system.

**[Start with Phase 0](./PHASE-0.md)** or **[take the self-check](./PREREQUISITES.md)**.
