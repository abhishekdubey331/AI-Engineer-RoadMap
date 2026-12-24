# Glossary

Short meanings for the words in this course, from A to Z. Each one is a first step, not the full story. The week in the last column explains it properly.

To find a word fast, press `Ctrl+F` (Mac: `Cmd+F`).

## A

| Word | Meaning | First used |
|---|---|---|
| **Adapter** | The small file LoRA training produces. | [Week 9](./weeks/WEEK-09.md) |
| **Agent** | A model that picks its next step in a loop, using tools. | [Week 13](./weeks/WEEK-13.md) |
| **Agent memory** | Notes an agent saves and reads later. | [Week 14](./weeks/WEEK-14.md) |
| **Agentic search** | The model searches, looks, and searches again. | [Week 6](./weeks/WEEK-06.md) |
| **AGENTS.md** | A file of short instructions for coding agents. | [Week 14](./weeks/WEEK-14.md) |
| **API** | A fixed way for one program to ask another for something. | [Phase 0](./PHASE-0.md) |
| **Attention** | A step where each token decides which earlier tokens to look at. | [Week 2](./weeks/WEEK-02.md) |

## B

| Word | Meaning | First used |
|---|---|---|
| **Baseline** | The first score, which later versions must beat. | [Week 7](./weeks/WEEK-07.md) |
| **Benchmark** | A public test many people run. | [Week 15](./weeks/WEEK-15.md) |
| **BM25** | A smart Ctrl+F that gives rare words more weight. | [Week 6](./weeks/WEEK-06.md) |
| **BPE (byte-pair encoding)** | Build tokens by joining the most common neighbouring pair, many times. | [Week 1](./weeks/WEEK-01.md) |
| **Byte** | A number from 0 to 255; computers store all text as bytes. | [Week 1](./weeks/WEEK-01.md) |

## C

| Word | Meaning | First used |
|---|---|---|
| **Catastrophic forgetting** | The model gets good at the new task and worse at everything else. | [Week 10](./weeks/WEEK-10.md) |
| **Chat template** | The exact text layout a chat model expects. | [Week 3](./weeks/WEEK-03.md) |
| **Checkpoint** | A saved game for an agent. | [Week 14](./weeks/WEEK-14.md) |
| **Chunk** | A small piece of a document. | [Week 5](./weeks/WEEK-05.md) |
| **CI (continuous integration)** | Tests that run by themselves on each push. | [Week 8](./weeks/WEEK-08.md) |
| **Citation** | A pointer to where the answer came from. | [Week 5](./weeks/WEEK-05.md) |
| **Class** | A plan for making objects, as a house plan is for making houses. | [Week 2](./weeks/WEEK-02.md) |
| **Coding agent** | An agent that reads and changes the code of a project. | [Week 14](./weeks/WEEK-14.md) |
| **Commit** | One saved point in the history of a project. | [Phase 0](./PHASE-0.md) |
| **Compaction** | Replace a long history with a short summary. | [Week 14](./weeks/WEEK-14.md) |
| **Comprehension** | A list built in one line, such as `[x * 2 for x in numbers]`. | [Phase 0](./PHASE-0.md) |
| **Container** | A running copy of a packed app, kept apart from your computer. | [Week 8](./weeks/WEEK-08.md) |
| **Contamination** | Test answers were in the model's training data. | [Week 15](./weeks/WEEK-15.md) |
| **Context engineering** | Choosing what the model sees at each step. | [Week 14](./weeks/WEEK-14.md) |
| **Context window** | How many tokens a model can read and write at once. | [Week 3](./weeks/WEEK-03.md) |
| **Continuous batching** | A new request joins as soon as another finishes. | [Week 11](./weeks/WEEK-11.md) |
| **Cosine similarity** | How closely two lists of numbers point the same way; 1 means the same direction. | [Week 1](./weeks/WEEK-01.md) |

## D

| Word | Meaning | First used |
|---|---|---|
| **Data leakage** | Test answers, or near copies, hiding in the training data. | [Week 9](./weeks/WEEK-09.md) |
| **Dataset card** | A page that says where data came from and its limits. | [Week 9](./weeks/WEEK-09.md) |
| **Decision model** | A model that does not write text. It answers yes or no, picks from a list or gives a score, and says how sure it is. | [Week 7](./weeks/WEEK-07.md) |
| **Decorator** | A label on the line above a function that changes how it runs. It starts with `@`. | [Week 2](./weeks/WEEK-02.md) |
| **Deploy** | Put your app where other people can use it. | [Week 8](./weeks/WEEK-08.md) |
| **Dictionary** | Pairs of names and values: look up a name, get its value. | [Phase 0](./PHASE-0.md) |
| **Diff** | A list of the lines that a change removes and adds. | [Tools](./TOOLS.md) |
| **Docker** | A tool that packs an app with everything it needs. | [Week 8](./weeks/WEEK-08.md) |
| **DPO** | Train from pairs of a better and a worse answer. | [Week 10](./weeks/WEEK-10.md) |
| **Drift** | An app gets worse although its code stays the same, for example because its documents become old. | [Week 8](./weeks/WEEK-08.md) |

## E

| Word | Meaning | First used |
|---|---|---|
| **Edge** | An arrow in an agent's graph: it says which step may come next. | [Week 14](./weeks/WEEK-14.md) |
| **Embedding** | A list of numbers that stands for the meaning of a text. | [Week 1](./weeks/WEEK-01.md) |
| **Endpoint** | One address inside a web API, such as `/health`. | [Week 12](./weeks/WEEK-12.md) |
| **Environment variable** | A setting kept outside your code. | [Phase 0](./PHASE-0.md) |
| **Epoch** | One pass through all training examples. | [Week 9](./weeks/WEEK-09.md) |
| **Error analysis** | Read many outputs, name each failure, count them. | [Week 4](./weeks/WEEK-04.md) |
| **Eval** | A repeatable test of an AI system. | [Week 7](./weeks/WEEK-07.md) |
| **Exact cache** | Same question, same saved answer. | [Week 12](./weeks/WEEK-12.md) |

## F

| Word | Meaning | First used |
|---|---|---|
| **Fallback** | A second choice when the first fails. | [Week 12](./weeks/WEEK-12.md) |
| **Fine-tuning** | More training on your own examples. | [Week 9](./weeks/WEEK-09.md) |
| **f-string** | A text with values inside it, such as `f"Hello, {name}!"`. | [Phase 0](./PHASE-0.md) |
| **Function** | A small machine in code: something goes in, something comes out. | [Phase 0](./PHASE-0.md) |

## G

| Word | Meaning | First used |
|---|---|---|
| **Gateway** | One door that all model calls pass through. | [Week 12](./weeks/WEEK-12.md) |
| **GGUF** | A file format for running models on ordinary computers. | [Week 11](./weeks/WEEK-11.md) |
| **Git** | A tool that keeps the history of a project, like saved games. | [Phase 0](./PHASE-0.md) |
| **GitHub** | A website that keeps a copy of your Git projects. | [Phase 0](./PHASE-0.md) |
| **GPU** | A chip that does many small sums at the same time, which makes models faster. | [Tools](./TOOLS.md) |
| **Gradient descent** | Improve by taking many small steps downhill on the loss. | [Phase 0](./PHASE-0.md) |
| **GRPO** | Train by rewarding answers that pass a check. | [Week 10](./weeks/WEEK-10.md) |

## H

| Word | Meaning | First used |
|---|---|---|
| **Hallucination** | A confident answer that is not true. | [Week 4](./weeks/WEEK-04.md) |
| **Harness** | Everything around the model: prompt, tools, memory, checks. | [Week 14](./weeks/WEEK-14.md) |
| **Hit rate at 5** | For how many questions the right chunk was in the top 5. | [Week 5](./weeks/WEEK-05.md) |
| **Human in the loop** | The agent stops and asks a person. | [Week 14](./weeks/WEEK-14.md) |
| **Hybrid search** | Keyword search and meaning search together. | [Week 6](./weeks/WEEK-06.md) |

## I

| Word | Meaning | First used |
|---|---|---|
| **Inference** | Using a trained model. | [Week 3](./weeks/WEEK-03.md) |

## J

| Word | Meaning | First used |
|---|---|---|
| **JSON** | A simple text format for data, with names and values. | [Phase 0](./PHASE-0.md) |
| **Judge** | A model that marks another model's answer pass or fail. | [Week 7](./weeks/WEEK-07.md) |

## K

| Word | Meaning | First used |
|---|---|---|
| **KV cache** | Saved work on earlier tokens, so the model does not repeat it. | [Week 3](./weeks/WEEK-03.md) |

## L

| Word | Meaning | First used |
|---|---|---|
| **Latency** | How long you wait. | [Week 3](./weeks/WEEK-03.md) |
| **Learning rate** | How big each training step is. | [Week 9](./weeks/WEEK-09.md) |
| **Library** | Code other people wrote that you can use. | [Phase 0](./PHASE-0.md) |
| **List** | A queue of values, in order. | [Phase 0](./PHASE-0.md) |
| **LLM (large language model)** | A model that writes by guessing the next piece of text again and again. | [Phase 0](./PHASE-0.md) |
| **Log** | A record of what happened. | [Week 8](./weeks/WEEK-08.md) |
| **Logit** | A raw score before softmax. | [Week 2](./weeks/WEEK-02.md) |
| **LoRA** | Train two small matrices beside the frozen model instead of all its weights. | [Week 9](./weeks/WEEK-09.md) |
| **Loss** | A number that says how wrong the model is; lower is better. | [Phase 0](./PHASE-0.md) |

## M

| Word | Meaning | First used |
|---|---|---|
| **Margin of error** | How far a score can move by luck. | [Week 7](./weeks/WEEK-07.md) |
| **MCP (Model Context Protocol)** | A common plug for connecting tools to AI apps. | [Week 13](./weeks/WEEK-13.md) |
| **Merge** | Add the adapter into the model to get one normal model. | [Week 10](./weeks/WEEK-10.md) |
| **MLOps** | The habits and tools that keep AI systems healthy over months. | [Appendix](./APPENDIX.md) |
| **Model** | A program that learned patterns from examples. | [Phase 0](./PHASE-0.md) |
| **Model card** | A page that says what a model does, how it was tested and where it fails. | [Week 10](./weeks/WEEK-10.md) |
| **MoE (mixture of experts)** | A model that uses only some of its parts for each token. | [Week 2](./weeks/WEEK-02.md) |
| **MRR (mean reciprocal rank)** | The average of 1 divided by the position of the first right result. | [Week 6](./weeks/WEEK-06.md) |

## N

| Word | Meaning | First used |
|---|---|---|
| **Node** | A box in an agent's graph: one step where something happens. | [Week 14](./weeks/WEEK-14.md) |

## O

| Word | Meaning | First used |
|---|---|---|
| **OCR** | Reading text from a picture. | [Week 6](./weeks/WEEK-06.md) |
| **Open-weight model** | A model whose weights you can download. | [Week 3](./weeks/WEEK-03.md) |
| **Overfitting** | Memorising past papers and failing a new question. | [Phase 0](./PHASE-0.md) |

## P

| Word | Meaning | First used |
|---|---|---|
| **p50 and p95** | Half of requests are faster than p50; 95 in 100 are faster than p95. | [Week 11](./weeks/WEEK-11.md) |
| **Parameter (weight)** | One number inside the model that training changes. | [Week 2](./weeks/WEEK-02.md) |
| **pass@k** | The chance that at least one of k tries works. | [Week 15](./weeks/WEEK-15.md) |
| **pass^k** | The chance that all k tries work. | [Week 15](./weeks/WEEK-15.md) |
| **PII** | Details that identify a person. | [Week 12](./weeks/WEEK-12.md) |
| **Port** | A number that says which program on a computer answers, like a flat number in a building. | [Tools](./TOOLS.md) |
| **Prompt** | The text you give a model. | [Week 4](./weeks/WEEK-04.md) |
| **Prompt caching** | The provider charges less for a start of the prompt it has seen before. | [Week 12](./weeks/WEEK-12.md) |
| **Prompt injection** | Text that tricks a model into following the wrong person's instructions. | [Week 4](./weeks/WEEK-04.md) |
| **Pydantic** | A Python library that checks data against a schema. | [Week 4](./weeks/WEEK-04.md) |

## Q

| Word | Meaning | First used |
|---|---|---|
| **QLoRA** | LoRA on a model stored in 4-bit form to save memory. | [Week 10](./weeks/WEEK-10.md) |
| **Quantization** | Store weights with fewer bits, like rounding 3.14159 to 3.14. | [Week 11](./weeks/WEEK-11.md) |

## R

| Word | Meaning | First used |
|---|---|---|
| **RAG (retrieval-augmented generation)** | Find the right pages first, then let the model answer from them. | [Week 5](./weeks/WEEK-05.md) |
| **Rank** | The size of LoRA's two small matrices; a bigger rank can learn a more complex change. | [Week 9](./weeks/WEEK-09.md) |
| **Rate limit** | A cap on how often someone can use your app. | [Week 8](./weeks/WEEK-08.md) |
| **Reasoning effort** | A setting for how much hidden working to do. | [Week 3](./weeks/WEEK-03.md) |
| **Reasoning model** | A model that writes hidden working before it answers. | [Week 3](./weeks/WEEK-03.md) |
| **Red teaming** | Attacking your own system to find its weak points. | [Week 12](./weeks/WEEK-12.md) |
| **Regression** | Something that used to work and now fails. | [Week 7](./weeks/WEEK-07.md) |
| **Repo** | A project folder whose history Git keeps. | [Phase 0](./PHASE-0.md) |
| **Reranker** | A slow, careful reader that re-orders a fast reader's shortlist. | [Week 6](./weeks/WEEK-06.md) |
| **Retry with backoff** | Try again, waiting longer each time. | [Week 12](./weeks/WEEK-12.md) |
| **Reward hacking** | The model learns what you measure, and not what you want. | [Week 10](./weeks/WEEK-10.md) |
| **Routing** | Choosing a model for each request. | [Week 12](./weeks/WEEK-12.md) |
| **RRF (reciprocal rank fusion)** | Join two ranked lists using positions, not scores. | [Week 6](./weeks/WEEK-06.md) |

## S

| Word | Meaning | First used |
|---|---|---|
| **Sandbox** | A closed space where code can do no harm outside. | [Week 13](./weeks/WEEK-13.md) |
| **Schema** | A description of the shape data must have. | [Week 4](./weeks/WEEK-04.md) |
| **Secret** | A value such as an API key that must never be in your repo. | [Week 8](./weeks/WEEK-08.md) |
| **Semantic cache** | Similar question, same saved answer; can be wrong. | [Week 12](./weeks/WEEK-12.md) |
| **SFT (supervised fine-tuning)** | Train from examples that show the right answer. | [Week 9](./weeks/WEEK-09.md) |
| **Skill** | A folder of instructions an agent loads only when needed. | [Week 14](./weeks/WEEK-14.md) |
| **Softmax** | Turns any list of scores into probabilities that add to 1. | [Week 2](./weeks/WEEK-02.md) |
| **SQL** | A language for asking questions of a database. | [Week 8](./weeks/WEEK-08.md) |
| **State** | The data an agent carries from step to step. | [Week 14](./weeks/WEEK-14.md) |
| **Streaming** | Showing the answer piece by piece. | [Week 3](./weeks/WEEK-03.md) |
| **Structured output** | An answer forced into a schema. | [Week 4](./weeks/WEEK-04.md) |
| **Synthetic data** | Examples written by a model. | [Week 9](./weeks/WEEK-09.md) |
| **System message** | Standing instructions that come before the conversation. | [Week 4](./weeks/WEEK-04.md) |

## T

| Word | Meaning | First used |
|---|---|---|
| **Task success** | Did the job get done, yes or no. | [Week 15](./weeks/WEEK-15.md) |
| **Temperature** | A setting for how adventurous the word choice is. | [Week 3](./weeks/WEEK-03.md) |
| **Tensor** | A grid of numbers with any number of dimensions. | [Week 2](./weeks/WEEK-02.md) |
| **Terminal** | A window where you type commands. | [Phase 0](./PHASE-0.md) |
| **Test** | A small piece of code that checks other code. | [Phase 0](./PHASE-0.md) |
| **Test set** | Cases with known good answers, kept apart. | [Week 7](./weeks/WEEK-07.md) |
| **Throughput** | Total tokens a second for all users together. | [Week 11](./weeks/WEEK-11.md) |
| **Token** | A small piece of text, often part of a word; models read and write tokens. | [Week 1](./weeks/WEEK-01.md) |
| **Tokenizer** | The tool that cuts text into tokens. | [Week 1](./weeks/WEEK-01.md) |
| **Tool** | A function the model may ask you to run. | [Week 4](./weeks/WEEK-04.md) |
| **Tool call** | The model asks your code to run a function. | [Week 4](./weeks/WEEK-04.md) |
| **Top-k** | The k best matches. | [Week 5](./weeks/WEEK-05.md) |
| **Trace** | A step-by-step record of one run. | [Week 13](./weeks/WEEK-13.md) |
| **Training step** | Show some examples, measure the loss, adjust the weights a little. | [Week 2](./weeks/WEEK-02.md) |
| **Transformer** | The design used by most LLMs: attention plus small networks, stacked in blocks. | [Week 2](./weeks/WEEK-02.md) |
| **TTFT (time to first token)** | How long until the first piece appears. | [Week 11](./weeks/WEEK-11.md) |
| **Type hint** | A note that says which kind of value is expected, such as `path: str`. | [Week 4](./weeks/WEEK-04.md) |

## V

| Word | Meaning | First used |
|---|---|---|
| **Validation set** | Examples used to choose between versions. | [Week 9](./weeks/WEEK-09.md) |
| **Variable** | A name for a value, like a label on a box. | [Phase 0](./PHASE-0.md) |
| **Vector database** | A store that finds the embeddings closest to yours. | [Week 5](./weeks/WEEK-05.md) |
| **vLLM** | A program that serves models to many users on a GPU. | [Week 11](./weeks/WEEK-11.md) |
| **Vocabulary** | The full list of tokens a model knows. | [Week 1](./weeks/WEEK-01.md) |
| **VRAM** | The memory on a graphics card. | [Week 11](./weeks/WEEK-11.md) |

## W

| Word | Meaning | First used |
|---|---|---|
| **Web API** | A program that waits for messages from other programs and answers them. | [Week 12](./weeks/WEEK-12.md) |
| **Workflow** | Steps fixed in advance by your code. | [Week 13](./weeks/WEEK-13.md) |

---
Checked: December 2026. Next check due: June 2027.

Missing a word? [Tell us](./CONTRIBUTING.md).

← [All weeks](./README.md) · [Phase 0](./PHASE-0.md) · [Tools](./TOOLS.md)
