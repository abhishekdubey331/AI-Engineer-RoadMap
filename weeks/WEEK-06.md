# Week 6: Better Search, Files and Images

> Month 2: Build and Ship an App · about 12 hours · Build: `docs-rag` v0.2

## In plain words

Imagine two helpers in a library. One remembers what every page is about, but forgets exact names. The other finds exact words fast, but does not know that "fee" and "price" mean the same. Last week you hired only the first helper. This week you hire the second, join their two lists, and ask a slow, careful reader to put the best pages on top. After each change you measure, so you know whether it helped.

## What you will learn

- Write 30 test questions and score a search with two simple numbers.
- Explain and use keyword search, and join two ranked lists by hand and in code.
- Add a reranker and measure what it costs in time.
- Let the model search by itself, and compare that with your fixed steps.
- Read text from a PDF and from a photo, and check it against the original.
- Choose a search method from your own results, and say how sure you are.

## Why it matters

If the right page is not found, no model can answer from it. So better search is often the first repair to try. Real documents are also messy: names, codes, scanned pages, photos. And every extra part makes an app slower and harder to fix, so you should only keep a part that earns its place.

## Before you start

- **What you need to know:** your `docs-rag` v0.1 from [Week 5](./WEEK-05.md), and the tool loop from [Week 4](./WEEK-04.md).
- **What to install:** open a terminal in your `docs-rag` folder and run `uv add bm25s pypdf pillow`. On Day 3 a small model of about 90 MB downloads by itself.
- **Setting:** Ollama's reading space must be 16,384 tokens. See part 6 of [Set up your computer](../TOOLS.md#set-up-your-computer).
- **Cost:** 0. No account and no API key.
- **Hardware:** Path A, laptop only. See [which path am I on](../TOOLS.md#which-hardware-path-am-i-on).

## New words

| Word | Meaning |
|---|---|
| BM25 | A smart Ctrl+F that gives rare words more weight. |
| Hybrid search | Keyword search and meaning search together. |
| RRF (reciprocal rank fusion) | Join two ranked lists using positions, not scores. |
| Reranker | A slow, careful reader that re-orders a fast reader's shortlist. |
| MRR (mean reciprocal rank) | The average of 1 divided by the position of the first right result. |
| Agentic search | The model searches, looks, and searches again. |
| OCR | Reading text from a picture. |

More words: [Glossary](../GLOSSARY.md)

---

## Day 1: Thirty questions and two numbers (1 h 45 min)

**Goal:** Give last week's search a score that you can compare with every later version.

**Must do:** The questions below. Good questions matter more this week than any library.

**Two numbers.** Suppose you ask four questions. The first right chunk appears at place 1, place 3, nowhere, and place 2.

- **Hit rate at 5:** three of the four questions found something, so 3 / 4 = 0.75.
- **MRR:** (1/1 + 1/3 + 0 + 1/2) / 4 = 0.46.

The hit rate asks "was it there at all?". MRR also asks "how near the top?". A right chunk at place 1 earns 1 point, at place 2 half a point, and nowhere 0 points.

**Do this:**

1. By hand: for five questions, the first right chunk is at places 2, 1, 5, nowhere, 1. Find both numbers.
2. Grow `evals/cases.jsonl` from 10 to 30 questions. Mix the kinds, because each search has its own weak side:

   | Kind | How many | Example |
   |---|---|---|
   | An exact name, number or code | 8 | What does `OLLAMA_CONTEXT_LENGTH` do? |
   | The same idea in other words | 8 | My model gives me a blank reply. Why? |
   | The meaning of a term | 5 | What is compaction? |
   | How to do something | 5 | How do I report a step that failed? |
   | Not in the documents | 4 | Which laptop brand should I buy? |

   Here are six to start with. Find each answer in your own copy of the files before you trust it.

   ```json
   {"id": "q11", "input": "What does OLLAMA_CONTEXT_LENGTH do?", "expected": "It sets how many tokens the model can read at once in Ollama.", "source": "TOOLS.md", "tags": ["name"]}
   {"id": "q12", "input": "My model gives me a blank reply. Why?", "expected": "It used all its tokens on hidden thinking.", "source": "TOOLS.md or weeks/WEEK-03.md or weeks/WEEK-04.md", "tags": ["other-words"]}
   {"id": "q13", "input": "What is compaction?", "expected": "Replacing a long history with a short summary.", "source": "GLOSSARY.md or weeks/WEEK-14.md", "tags": ["meaning"]}
   {"id": "q14", "input": "How do I report a step that failed?", "expected": "Open an issue with the week and day, your system, the exact command and the full error text.", "source": "CONTRIBUTING.md", "tags": ["how-to"]}
   {"id": "q15", "input": "In the study about AI helpers, what did the group with an AI score on the quiz?", "expected": "50%", "source": "TOOLS.md", "tags": ["number"]}
   {"id": "q16", "input": "Which laptop brand should I buy?", "expected": "NOT_IN_DOCS", "tags": ["not-in-docs"]}
   ```

   `tags` is a list of labels. You will use it to see which kind of question fails.

3. Make this small file. It is a list of search methods, and it will grow this week.

   **`better_search.py`**

   ```python
   """better_search.py: all the ways this app can search."""
   from store import search as meaning_search

   METHODS = {"meaning": meaning_search}
   ```

4. Make the scorer.

   **`evals/search_eval.py`**

   ```python
   """search_eval.py: score each search method on the test questions. No chat model needed."""
   import json
   import time

   def load(path):
       """Read a .jsonl file: one JSON object on each line."""
       with open(path, encoding="utf-8") as f:
           return [json.loads(line) for line in f if line.strip()]

   def first_right(files, source):
       """Place of the first chunk from a right file: 1, 2, 3... or 0 if there is none."""
       for place, file in enumerate(files, start=1):
           if file in source:                  # source is a text such as "TOOLS.md or README.md"
               return place
       return 0

   def hit_rate(places):
       return sum(p > 0 for p in places) / len(places)

   def mrr(places):
       return sum(1 / p for p in places if p > 0) / len(places)

   if __name__ == "__main__":
       from better_search import METHODS       # slow to load, so only when we need it
       cases = [c for c in load("evals/cases.jsonl") if c["expected"] != "NOT_IN_DOCS"]
       print(f"{len(cases)} questions\nmethod    hit rate at 5    MRR   seconds each")
       for name, method in METHODS.items():
           start = time.time()
           places = [first_right([h["file"] for h in method(c["input"])], c["source"]) for c in cases]
           seconds = (time.time() - start) / len(cases)
           print(f"{name:9} {hit_rate(places):13.2f} {mrr(places):6.2f} {seconds:14.2f}")
           print("   missed:", [c["id"] for c, p in zip(cases, places) if p == 0])
   ```

5. Run it with `uv run python -m evals.search_eval`. Copy the line into `NOTES.md`. This is your **starting score**.

**Check it worked:** By hand you get 0.8 and 0.54. The program prints one line for `meaning`, and the ids of the questions it missed. It needs seconds, not minutes, because no chat model runs.

**Check yourself:** Why do we leave the four "not in the documents" questions out of this score?

<details><summary>Answer</summary>

There is no right chunk to find, so the search can neither win nor lose. Those questions test the answer step. You check them again next week.

</details>

**If you are stuck:** `KeyError: 'source'` means one of your questions has an answer but no `source`. `JSONDecodeError` means one line is not correct JSON; look for a missing quote or a comma at the end. If nothing is missed at all, your questions copy the words of the text. Ask them again the way a friend would.

**Go further (optional):** [Mean Reciprocal Rank (MRR)](https://www.youtube.com/watch?v=8y9bi2vIG4U), video by Computing For All, 8 min. It works through the formula slowly, with an example.

---

## Day 2: Add keyword search (1 h 45 min)

**Goal:** Join keyword search and meaning search, and measure the result.

**Must do:** [Top 3 RAG Retrieval Strategies](https://www.youtube.com/watch?v=r0Dciuq0knU), video by IBM Technology, 8 min. It names the three choices: *sparse* (keywords), *dense* (meaning) and *hybrid* (both).

**BM25 in three rules.** It gives each chunk points for the words it shares with the question.

1. A rare word earns more than a common one. "Compaction" says more than "the".
2. A second mention earns less than the first. Ten mentions are not ten times better.
3. A long chunk must work harder, because long texts contain more words by chance.

**Why not add the two scores?** They use different scales, like marks out of 20 and marks out of 100. **RRF** ignores the scores and looks only at the places. A chunk earns 1 / (60 + place) from each list. The number 60 is the choice of [the paper that introduced RRF](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf). They found that the exact number was not critical. It stops the first place from winning everything.

**Do this:**

1. By hand. Meaning search gives A, B, C. Keyword search gives C, A, D. Which chunk wins?

   | Chunk | From list 1 | From list 2 | Total |
   |---|---|---|---|
   | A | 1/61 | 1/62 | |
   | B | 1/62 | none | |
   | C | 1/63 | 1/61 | |
   | D | none | 1/63 | |

2. Add this function to `store.py`, above `search`. Keyword search needs the text of every chunk.

   ```python
   def all_chunks():
       """Return every stored chunk, in the order it was stored."""
       points, _ = db.scroll("docs", limit=100_000)
       return [{"id": p.id, **p.payload} for p in points]
   ```

3. Replace `better_search.py` with this. Complete the TODO in `rrf`.

   **`better_search.py`**

   ```python
   """better_search.py: all the ways this app can search."""
   from collections import defaultdict
   import bm25s
   from store import all_chunks, search as meaning_search

   chunks = all_chunks()
   bm25 = bm25s.BM25()
   bm25.index(bm25s.tokenize([c["text"] for c in chunks], show_progress=False), show_progress=False)

   def keyword_search(question, k=5):
       """BM25: chunks that share rare words with the question, best first."""
       words = bm25s.tokenize(question, show_progress=False)
       places, scores = bm25.retrieve(words, k=k, show_progress=False)
       return [{**chunks[p], "score": float(s)} for p, s in zip(places[0], scores[0])]

   def rrf(rankings, k=60):
       """Join ranked lists of ids. A place near the top of any list earns points."""
       points = defaultdict(float)              # a dictionary whose missing values start at 0.0
       for ranking in rankings:
           for rank, chunk_id in enumerate(ranking, start=1):
               pass                             # TODO: add 1 / (k + rank) to points[chunk_id]
       return points

   def hybrid_search(question, k=5):
       """Take 20 chunks from each search, then join the two lists."""
       by_meaning = [h["id"] for h in meaning_search(question, 20)]
       by_keyword = [h["id"] for h in keyword_search(question, 20)]
       points = rrf([by_meaning, by_keyword])
       best = sorted(points, key=points.get, reverse=True)[:k]
       return [{**chunks[i], "score": points[i]} for i in best]

   METHODS = {"meaning": meaning_search, "keyword": keyword_search, "hybrid": hybrid_search}

   if __name__ == "__main__":
       for name, method in METHODS.items():
           print("\n" + name)
           for hit in method("Which port does the gateway use?", 3):
               print("  ", hit["file"], "|", hit["text"][:60].replace("\n", " "))
   ```

4. Run `uv run python better_search.py`. Do the three lists differ?
5. Run `uv run python -m evals.search_eval`. Write the three lines into `NOTES.md`.
6. Look at the `missed` lines. Find one question that only meaning search found, and one that only keyword search found. Write down why.

**Check it worked:** By hand, A wins with 0.0325, very close to C with 0.0323. B gets 0.0161 and D gets 0.0159. The program now prints three methods.

<details><summary>Answer to the TODO</summary>

```python
points[chunk_id] += 1 / (k + rank)
```

</details>

**Check yourself:** Hybrid search has two lists of 20, but your prompt gets only 5 chunks. Why not take 5 from each?

<details><summary>Answer</summary>

A chunk at place 8 in both lists may be the best one, because two different helpers agree on it. With only 5 from each list, you would never see it.

</details>

**If you are stuck:** If `hybrid` returns nothing, your TODO still says `pass`. `Collection docs not found` means the index is missing; run `uv run python store.py`.

**Go further (optional):** [Hybrid Search Explained](https://weaviate.io/blog/hybrid-search-explained), article by Weaviate, 9 min. It shows the BM25 formula and another way to join the lists. Your database can also do this itself: see [Hybrid Queries](https://qdrant.tech/documentation/search/hybrid-queries/) by Qdrant.

---

## Day 3: Add a careful reader (1 h 45 min)

**Goal:** Put the best of 20 chunks on top, and measure the extra time.

**Must do:** [Retrieve & Re-Rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html), Sentence Transformers docs, 10 min. Read down to "Example Scripts". It has the best short explanation of why two steps beat one.

**The idea.** An embedding is made before anyone asks a question. It is like a one-line summary written in advance. A **reranker** (also called a cross-encoder) reads the question and one chunk **together**, and gives one score for how well they fit. That is more careful, but it must run once for each chunk. So you first let the fast search pick 20, and the reranker reads only those.

**Do this:**

1. Before you run anything, do the sum. Our copy of the course has about 1,000 chunks. Suppose the reranker needs 0.05 seconds for each. How long for all of them, and how long for 20?
2. In `better_search.py`, add one import at the top, and load the model below the `bm25.index` line.

   ```python
   from sentence_transformers import CrossEncoder
   ```

   ```python
   reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2", device="cpu")
   ```

3. Add this function below `hybrid_search`, and add `"rerank": rerank_search` to `METHODS`.

   ```python
   def rerank_search(question, k=5):
       """Take 20 from hybrid search, read each one with the question, keep the best."""
       hits = hybrid_search(question, 20)
       scores = reranker.predict([(question, h["text"]) for h in hits])
       for hit, score in zip(hits, scores):
           hit["score"] = float(score)
       return sorted(hits, key=lambda h: h["score"], reverse=True)[:k]
   ```

   `key=lambda h: h["score"]` means "sort by the score of each hit". A `lambda` is a tiny function without a name.

4. Run `uv run python -m evals.search_eval` and write down all four lines, **with the seconds**.
5. Choose one question where the reranker changed the top result. Read both chunks. Was the change right?

**Check it worked:** The sum gives 50 seconds for all chunks and 1 second for 20. The program prints four methods, and `rerank` is the slowest.

**Check yourself:** The right chunk was at place 27 in the hybrid list. Can the reranker save it?

<details><summary>Answer</summary>

No. It only sees the 20 chunks you give it. A reranker can improve the order, but it cannot find what the first search missed. That is why you look at the hit rate of the first step too.

</details>

**If you are stuck:** The first run downloads the model, so it needs the internet. `NameError: name 'CrossEncoder' is not defined` means the import line is missing.

**Go further (optional):** [`BAAI/bge-reranker-v2-m3`](https://huggingface.co/BAAI/bge-reranker-v2-m3) is a larger reranker that knows many languages. Change one line and measure. It is slower, and we have not timed it on a laptop.

---

## Day 4: Let the model search (1 h 45 min)

**Goal:** Give the model a search tool, and compare it with your fixed steps on the same questions.

**Must do:** [Retrieval](https://docs.langchain.com/oss/python/deepagents/retrieval), LangChain docs, only the part "RAG architectures", 5 min. Its table compares *2-step RAG* (your app) with *agentic RAG* (today). Ignore the library code.

**The idea.** Your app always searches once, with the user's exact words. A person does not work like that. You search, look at the results, and try other words. Today the model does the same. You already have the parts: the tool loop from Week 4 and your own search.

**Do this:**

1. To make the comparison fair, both sides must use the same search. In `rag.py`, replace the line `from store import search` with:

   ```python
   from better_search import hybrid_search as search
   ```

2. Make this file.

   **`agent_search.py`**

   ```python
   """agent_search.py: let the model search the documents itself, up to four times."""
   import json
   import sys
   from llm import chat
   from better_search import hybrid_search

   RULES = """You answer questions about a course. First call search_docs.
   If the results do not answer the question, search again with different words.
   Then answer in one to three sentences and name the file you used.
   If you still cannot find the answer, reply with only this word: NOT_IN_DOCS"""

   TOOLS = [{"type": "function", "function": {
       "name": "search_docs",
       "description": "Search the course documents. Returns the 3 best passages with file names.",
       "parameters": {"type": "object",
                      "properties": {"query": {"type": "string", "description": "a few search words"}},
                      "required": ["query"]}}}]

   def search_docs(query):
       return "\n\n".join(f"FILE {h['file']}\n{h['text']}" for h in hybrid_search(query, 3))

   def agent_answer(question, max_steps=5):
       messages = [{"role": "system", "content": RULES}, {"role": "user", "content": question}]
       queries, tokens_in, tokens_out = [], 0, 0
       for _ in range(max_steps):
           reply = chat(messages, tools=TOOLS, temperature=0)
           tokens_in += reply.usage.prompt_tokens
           tokens_out += reply.usage.completion_tokens
           message = reply.choices[0].message
           if not message.tool_calls:                       # no tool wanted: this is the answer
               return {"text": message.content, "queries": queries,
                       "tokens_in": tokens_in, "tokens_out": tokens_out}
           messages.append(message)
           for call in message.tool_calls:
               query = json.loads(call.function.arguments).get("query", question)
               queries.append(query)
               messages.append({"role": "tool", "tool_call_id": call.id,
                                "content": search_docs(query)})
       return {"text": "STOPPED: too many steps", "queries": queries,
               "tokens_in": tokens_in, "tokens_out": tokens_out}

   if __name__ == "__main__":
       print(agent_answer(sys.argv[1]))
   ```

3. Try one question: `uv run python agent_search.py "My model gives me a blank reply. Why?"`. Look at `queries`. Which words did the model search for?
4. Now compare both on six questions. Start this file, then read on while it runs. It may need several minutes.

   **`compare_agent.py`**

   ```python
   """compare_agent.py: fixed steps against a model that searches by itself."""
   import time
   from agent_search import agent_answer
   from evals.search_eval import load
   from rag import answer

   PICK = ["q01", "q04", "q11", "q12", "q14", "q16"]        # change these to any six of yours

   for case in load("evals/cases.jsonl"):
       if case["id"] not in PICK:
           continue
       print(f"\n{case['id']} {case['input']}\n  expected: {case['expected']}")
       for name, function in [("fixed", answer), ("agent", agent_answer)]:
           start = time.time()
           result = function(case["input"])
           tokens = result["tokens_in"] + result["tokens_out"]
           print(f"  {name}: {time.time() - start:.0f} s, {tokens} tokens | {result['text']}")
           if name == "agent":
               print("     searched for:", result["queries"])
   ```

5. Mark each answer right or wrong yourself, and fill in the table.

   | | Right, of 6 | Total seconds | Total tokens |
   |---|---|---|---|
   | Fixed steps | __ | __ | __ |
   | Model searches | __ | __ | __ |

**Check it worked:** You have a full table, and you can point to one question where the two behaved differently.

**Check yourself:** The model that searches uses many more tokens. Name two reasons.

<details><summary>Answer</summary>

It calls the model several times, and each call sends the whole conversation again, with all earlier search results. The tool description is sent each time too.

</details>

**Which one is better?** It depends on the task, so measure. One team that built a coding agent found that simple text search, repeated by a patient agent, [was enough for its benchmark](https://jxnl.co/writing/2025/09/11/why-grep-beat-embeddings-in-our-swe-bench-agent-lessons-from-augment/). The same article warns that this does not suit large collections or plain-language text. With a small model, the fixed steps are easier to predict. You will build real agents in Week 13.

**If you are stuck:** If the model never calls the tool, check that you passed `tools=TOOLS`. `STOPPED: too many steps` is a real result: write it down as a wrong answer. If answers ignore the first search, Ollama's reading space may still be 4,096 tokens.

**Go further (optional):** [Is Grep All You Need?](https://arxiv.org/abs/2605.15184), research paper, 2026. Read only the summary at the top. It compares both kinds of search inside several agents, and finds that the program around the model changes the scores a lot.

---

## Day 5: PDFs and photos (1 h 45 min)

**Goal:** Turn one PDF and one photo into text, and find out how much of it is right.

**Must do:** [Extract Text from a PDF](https://pypdf.readthedocs.io/en/stable/user/extract-text.html), pypdf docs, 5 min. Read the first example, then the part "Why Text Extraction is hard".

**Two kinds of PDF.** Some PDFs hold real letters: you can select the text with your mouse. Others hold only pictures of pages, for example a scan. The first kind is quick to read. The second kind needs OCR, which means reading text from a picture.

**Do this:**

1. Make a PDF with real text. Open any page of this course on GitHub, choose Print, then "Save as PDF". Put it in the `docs-rag` folder as `page.pdf`.
2. Make this file and run `uv run python read_pdf.py page.pdf`.

   **`read_pdf.py`**

   ```python
   """read_pdf.py: save the text of a PDF as Markdown, with one heading for each page."""
   import sys
   from pathlib import Path
   from pypdf import PdfReader

   source = Path(sys.argv[1])
   text = ""
   for number, page in enumerate(PdfReader(source).pages, start=1):
       words = page.extract_text().strip()
       print(f"page {number}: {len(words)} letters")       # 0 letters: probably a picture
       text += f"# {source.stem}, page {number}\n\n{words}\n\n"

   target = Path("data/extra") / f"{source.stem}.md"
   target.parent.mkdir(parents=True, exist_ok=True)
   target.write_text(text, encoding="utf-8")
   print("Saved", target)
   ```

   The page headings are useful. Your chunker copies them onto every chunk, so an answer can point to a page.

3. Open `data/extra/page.md` beside the PDF. Look at a table and a list. What broke?
4. Now a photo. Write five lines of study notes on paper, with at least two numbers and one formula. Take a photo in good light, and copy it to the folder as `notes.jpg`. **Use no names, addresses or marks of other people.**
5. Make this file and run `uv run python read_photo.py notes.jpg`.

   **`read_photo.py`**

   ```python
   """read_photo.py: turn a photo of notes into text with the local model."""
   import base64
   import io
   import sys
   from pathlib import Path
   from PIL import Image, ImageOps
   from llm import chat

   PROMPT = """Copy the text in this photo exactly as written. Keep the line breaks.
   Do not add, correct or explain anything. Stop after the last line."""

   def read_photo(path):
       photo = ImageOps.exif_transpose(Image.open(path)).convert("RGB")   # turn it the right way up
       photo.thumbnail((1000, 1000))                      # shrink it: a big photo is slow to read
       file = io.BytesIO()                                # a file that lives only in memory
       photo.save(file, "JPEG")
       data = base64.b64encode(file.getvalue()).decode()  # the picture, written as plain letters
       image = {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{data}"}}
       reply = chat([{"role": "user", "content": [{"type": "text", "text": PROMPT}, image]}])
       return reply.choices[0].message.content

   if __name__ == "__main__":
       source = Path(sys.argv[1])
       target = Path("data/extra") / f"{source.stem}.md"
       target.parent.mkdir(parents=True, exist_ok=True)
       target.write_text(f"# {source.stem}\n\n{read_photo(source)}\n", encoding="utf-8")
       print(target.read_text(encoding="utf-8"))
   ```

6. Type the true text of your notes into `truth.md`, with `# notes` as the first line and an empty line after it. Then compare:

   **`compare_text.py`**

   ```python
   """compare_text.py: show each difference between the true text and the copy."""
   import difflib
   import sys
   from pathlib import Path

   truth, copy = [Path(name).read_text(encoding="utf-8") for name in sys.argv[1:3]]
   print("\n".join(difflib.ndiff(truth.splitlines(), copy.splitlines())))
   print(f"\nSame: {100 * difflib.SequenceMatcher(None, truth, copy).ratio():.0f}%")
   ```

   ```bash
   uv run python compare_text.py truth.md data/extra/notes.md
   ```

   A line with `-` is only in your text, and a line with `+` is only in the copy.

7. Use it once. Copy `data/extra/notes.md` into `data/docs`, run `uv run python store.py`, and ask a question about your notes. Then delete that copy and build the index again, so that tomorrow's test is fair.

**Check it worked:** You have two files in `data/extra`, a percentage for your photo, and at least one mistake that you found yourself. Pay special attention to the numbers.

**Check yourself:** The model copied "3 A" as "8 A". Why is this worse than an answer that is clearly nonsense?

<details><summary>Answer</summary>

It looks correct. Nobody will notice, and every later answer will use the wrong number. That is why you compare important values with the original.

</details>

**If you are stuck:** `cannot identify image file` often means an iPhone photo in HEIC format; take a screenshot of the photo and use that. An empty text from a PDF means it holds only pictures. Take a screenshot of a page and use `read_photo.py`.

**Go further (optional):** [Docling](https://github.com/docling-project/docling), a free tool that reads PDFs with tables, columns and scans, and writes Markdown. It is a larger install. Try it on the page where the table broke.

---

## Day 6: Compare, and doubt the result (1 h 45 min)

**Goal:** Fill in one honest table, and read the questions where the methods differ.

**Must do:** The work below. No new tools today.

**Do this:**

1. Build the index once more: `uv run python store.py`. Then run `uv run python -m evals.search_eval`.
2. Fill in the table in your `README.md`.

   | Method | Hit rate at 5 | MRR | Seconds each | Questions it missed |
   |---|---|---|---|---|
   | Meaning only (v0.1) | __ | __ | __ | __ |
   | Keyword only | __ | __ | __ | __ |
   | Hybrid | __ | __ | __ | __ |
   | Hybrid and reranker | __ | __ | __ | __ |

3. Do the sum for luck. You have 26 questions with an answer. One question is worth 1/26, which is about 4 points out of 100. So a gap of 4 points is **one question**.
4. Compare question by question, not only the totals. For "meaning only" against your best method, write two lists: questions that became right, and questions that became wrong.
5. For each question that every method missed, open the right file and find the right chunk. Give the reason a name, for example:
   - *other words*: the question and the text share no words and no clear meaning;
   - *cut badly*: the fact and the word that explains it are in two chunks;
   - *wrong label*: another file also has the answer, but your `source` does not name it.
6. If the reason is *wrong label*, repair the question, and run **all** methods again.

**Check it worked:** The table is full, and you have at least three missed questions with a named reason. If fewer than three were missed, write five harder questions and add them.

**Check yourself:** Hybrid found 23 of 26 and the reranker 24 of 26. Is the reranker better?

<details><summary>Answer</summary>

You cannot say. The difference is one question. With other questions it could be the other way round. Next week you learn to put a number on this doubt. For now, write "about the same on this test".

</details>

**If you are stuck:** If all methods have the same score, look at MRR, and at the kinds of questions. Many easy questions hide the differences.

---

## Day 7: Choose one and finish (1 h 30 min)

**Goal:** Version 0.2 uses the method you chose, and your README says why.

**Do this:**

1. Choose. Think of three things: the score, the seconds, and how much there is to maintain. If two methods are about equal, choose the simpler one.
2. In `rag.py`, import the method you chose. For example, for the reranker:

   ```python
   from better_search import rerank_search as search
   ```

3. Ask three questions with `rag.py`, to be sure the whole app still works.
4. Write in the README: the table, your choice, two reasons, and one kind of question that still fails.
5. Save this version.

   ```bash
   git add .
   git commit -m "Better search, PDF and photo reading"
   git tag v0.2
   git push
   git push --tags
   ```

   Look at the list of files before you commit. Do you want your photo in public? If not, add `notes.jpg`, `page.pdf`, `truth.md` and `data/extra/` to `.gitignore`.

6. Close this page and write five sentences from memory: what BM25 adds, what RRF does, what a reranker costs, what went wrong with the photo, and what you chose.

**Check it worked:** GitHub shows the tag `v0.2`, and a stranger can read your table and see why you chose your method.

---

## The build: `docs-rag` v0.2

**Basic version** (Core)

- 30 test questions, 4 of them without an answer in the documents.
- Three better methods (keyword, hybrid, reranker), compared with last week's search on the same questions.
- A model that searches by itself, compared with the fixed steps on six questions.
- Text from one PDF and one photo, checked against the original.

New and changed files:

```text
docs-rag/
  better_search.py        new
  agent_search.py         new
  compare_agent.py        new
  read_pdf.py             new
  read_photo.py           new
  compare_text.py         new
  evals/search_eval.py    new
  store.py, rag.py        changed
```

The report has this form. The marks `__` are for your own numbers.

```text
26 questions
method    hit rate at 5    MRR   seconds each
meaning            0.__   0.__           0.__
   missed: ['q__', 'q__']
```

**Stretch version** (Go further)

- **Contextual Retrieval.** A chunk that says "its price rose by 3%" does not say whose price. In this method, a model writes one or two sentences of context for each chunk. You put them in front of the chunk **before you make the embedding and before you build the BM25 index**. In [Anthropic's own tests from 2024](https://www.anthropic.com/research/contextual-retrieval), the right chunk was missing from the top 20 in 5.7% of cases before, 3.7% with context in the embeddings, 2.9% with context in BM25 too, and 1.9% with a reranker as well. Those are their documents, not yours. The [cookbook](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) uses a paid API. A local model works too, but one model call for each of 1,000 chunks can take hours, so begin with one file. Measure it as method number five. If you do not keep it, go back to the old chunks and build the index again.
- **HyDE.** Ask the model to write a made-up answer first, then search with that text. A made-up answer often looks more like the real passage than the question does. The idea is from [this paper](https://arxiv.org/abs/2212.10496). Which of your missed questions does it save?
- **One vector for each token.** [PyLate](https://github.com/lightonai/pylate) runs models of the ColBERT kind. They keep a vector for each token and compare them all. This is more exact and needs more storage.
- **A word you may hear: GraphRAG.** [GraphRAG](https://microsoft.github.io/graphrag/) builds a map of people, places and things first, and is meant for questions about a whole collection. You do not need it for this project.

## You are done when

- [ ] `evals/cases.jsonl` has 30 questions, and four of them have no answer in the documents.
- [ ] `evals/search_eval.py` prints a hit rate, an MRR and a time for four methods.
- [ ] Your README has the table, your choice and two reasons.
- [ ] You compared fixed steps with a searching model on six questions, with time and tokens.
- [ ] `data/extra` holds text from a PDF and a photo, and you found at least one mistake in it.
- [ ] You named the reason for at least three missed questions.
- [ ] `docs-rag` is on GitHub with the tag `v0.2`.

## Common mistakes

1. **Changing two things at once.** Then you do not know which one helped. Change one, measure, write it down.
2. **Joining scores instead of places.** BM25 scores and cosine scores use different scales. Use RRF.
3. **Being proud of a gap of one question.** On 26 questions, that can be luck.
4. **Adding a part because it is modern.** Each part costs time and can break. Keep it only if your own test shows a gain.
5. **Trusting text from a photo.** Compare numbers and names with the original.

---

Checked: December 2026. Next check due: June 2027.

← [Week 5: RAG: Answer From Documents](./WEEK-05.md) · [All weeks](../README.md) · [Week 7: Evals: Prove It Works](./WEEK-07.md) →
