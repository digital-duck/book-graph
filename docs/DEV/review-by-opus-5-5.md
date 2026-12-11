# book-graph code review (Opus 5.5)

> **Status (2026-12-10):** the bugs below (B1-B12) were fixed after this review; see `CHANGELOG.md` ("Fixes after the Opus 5.5 review"). Kept as a record of what was found and why.

Date: 2026-11-25 · Commit reviewed: `30807a4` (main) · Scope: all of `src/bookgraph/`, the `generate_chapter` recipe, prompts,
policy and tests. I compared it with the sibling graf apps (app-graph, work-graph, data-graph) and checked it against the
GraphLang runtime (`graflang/graphlang/grafr/solver.py`) and zinet (`zinet/algorithms.py`).

**How I checked it.** I read all the code. `pytest` passes: 20 tests in about 34 s. `graf validate` on the recipe prints
"Valid GraphLang workflow" and exits 0 (an earlier note here said 1; that was my error, see §8). I built a wheel, and the recipe files are in
it. I ran scripted probes (no LLM) for each bug marked **confirmed** below.

---

## 1. Summary

book-graph is a small (~1.8 kLOC), clean and well-layered port of the SPL concept-book pipeline onto GraphLang. The
architecture is right: the deterministic steps are pure JSON-in/JSON-out functions, and the model calls live only in the
recipe. Paths go through one module, and the catalog writes are safe under concurrency. The tests run the real recipe end
to end with a scripted model.

The main problems are at the edges, not in the core:

- one recipe wiring bug (the index step runs twice);
- a documented escape hatch that cannot work (`BOOKGRAPH_WRITE_ROOTS`);
- subject-rigor inference that the new chapter layout silently broke;
- model names that the path rules reject (`qwen2.5:7b`, `claude-3.5-sonnet`);
- no HTML escaping of model output;
- crashes (uncaught `CycleError`) on cyclic graphs outside `generate`.

All of these are small fixes.

---

## 2. Strengths

| Area | What is good |
|---|---|
| Layering | `book` → `graph` → `steps`/`tool` → recipe → `run` → `builder` → `cli` is a clean one-way stack. No private `graph_lib` copy: the algorithms come from `zinet.algorithms`, as the plan wanted. |
| Recipe design | It follows the SPL flow closely: prepare → GUARD → LOOP (cache / write / check / one refine / store) → payoff → index. A broken graph stops in `prepare` before any model call, and a test covers that. Every step that writes files is `risky: true` behind the `write_ok` GUARD. |
| Determinism | Each step re-derives the teaching order in its own `python3 -I` subprocess, where hash randomization is on. That is safe: `productivity_order` breaks heap ties by node id (`zinet/algorithms.py:206-215`), so every subprocess computes the same order. I verified this; it was the main risk of the "recompute per step" design. |
| Path safety | `safe_segment` is applied to press, book, chapter, level, language and model. `write_root_ok` rejects relative paths and `..`, and resolves symlinks before comparing. |
| Catalog | `flock` plus write-to-tmp and `os.replace` (`catalog.py:21-48`), so concurrent runs cannot lose each other's updates. |
| Cache | The key includes a hash of the node's `defines`, so editing a definition invalidates the cached section. A refined section is cached as the final text. A run with some sections cached and some not works: I tested it, though no test covers it. |
| Compatibility | Old ConceptBook `graph.yaml` files load unchanged. The `input/graph.yaml` layout is recognised (`graph.py:53`). English pages keep unsuffixed names, so old links still work. |
| Tests | Offline, and they drive the real recipe through GraphLang: call counts, cache hits, a language as its own cache slot, the refinement path, a non-application target, a broken graph, and the catalog. |
| Docs | Docstrings say *why*, not just what. CLAUDE.md records the GraphLang rules that caused trouble. |

---

## 3. Bugs

Severity: **High** = wrong output or a feature that cannot work; **Medium** = a crash or wrong behaviour in a reachable
case; **Low** = an edge case or polish.

### B1 (High, confirmed): the index step runs twice whenever the payoff is generated
`generate_chapter.graph.yaml:156` has `index: on: [p_final, p_store]`. When the payoff is written fresh, `p_write` fires
both `p_final` (`:139`) and `p_store` (`:142`). Under GraphLang's rule that `on: [a, b]` fires once per arriving token
(CLAUDE.md), `index`, `path` and `done` each run **twice**.

My probe of an uncached run counted `p_final`×1, `p_store`×1, `index`×2, `path`×2, `done`×2. The book page is written
twice. Worse, the first `done` can end the run before `p_store` has cached the payoff (at `workers>1`, or if the runtime
changes its order). The double `on:` was probably meant as "wait for both", which this join cannot express.

**Fix:** make `p_store` a step on the path *before* `p_final` (`p_write → p_store → p_final`, with `p_final` reading
`p_write.payoff`), and have `index` fire on `p_final` only. Add a test that counts `index` events through `on_node`.

### B2 (High, confirmed): `BOOKGRAPH_WRITE_ROOTS` can never take effect
`steps.write_root_ok` reads `os.environ["BOOKGRAPH_WRITE_ROOTS"]` (`steps.py:27`). But `prepare` runs as a SOLVE
subprocess whose environment is only `PATH` and `PYTHONUTF8` (`graflang/graphlang/grafr/solver.py:237`, "nothing else of
the caller's environment leaks to it"). So the variable is never visible there.

The remedy in `graflang.errors.yaml:6` and the comment in `generate.cedar:3` therefore cannot work. A library outside
`$HOME` or `/tmp` (for example `/srv/books` or a mounted data disk) is refused, and there is no way around it.

**Fix:** compute `write_ok` in `builder.generate_chapter`, in the parent process where the environment is real, and pass
it in as a recipe input. Or pass the roots in explicitly as an input (`write_roots`). Or use the step's `env:` key, if
GraphLang allows a value taken from the caller.

### B3 (High, confirmed by reading): subject rigor is inferred from `ch01`, so it is always "rigorous"
`prepare` calls `infer_subject_rigor(g.chapter_id)` (`steps.py:48`). In the old apps `domain_id` was `chemistry_ch02` and
similar. In the new layout `chapter_id` is the chapter folder, `ch01` (`graph.py:55`), which matches no keyword in
`styles._RIGOR_KEYWORDS`. So every chemistry, biology, health or language book gets the **rigorous** style guide. This is a
silent change in content quality compared with the SPL apps.

**Fix:** pass the book's `tags` (and/or the book slug) into the recipe and infer from those. Fall back to the graph's
`domain:` value, which the scaffold sets (`book.py:122`), rather than the folder name.

### B4 (High, confirmed): common model names are rejected; different adapters share one folder and one cache slot
`model_dir_name` keeps everything after the first `:` (`book.py:104-106`), and `variant_dir` runs it through
`safe_segment`, which allows only `[A-Za-z0-9_-]` (`paths.py:20,46`):

- `ollama:qwen2.5:7b`, `openrouter:anthropic/claude-3.5-sonnet` and `claude-3.5-sonnet` all raise `BookError`. The local
  Ollama models the prompts are tuned for ("weaker and local models", `graph.py:35`) cannot be used.
- `ollama:llama3` and `openrouter:llama3` map to the same folder **and** the same cache key (`builder.py:48-51` passes the
  folder name as `model`). One adapter's cached sections are served as the other's.

**Fix:** keep one function that turns any model string into a safe slug (replace `[^A-Za-z0-9_-]` with `-` and keep the
adapter, e.g. `ollama-qwen2-5-7b`). Use the full `adapter:model` string in the cache key.

### B5 (Medium, confirmed): a cyclic graph crashes `catalog`, `order` and the end of `generate`
`ChapterGraph.default_target()` (`graph.py:92`) calls `productivity_order`, which raises `zinet.dag.CycleError`, not
`BookError`. Three places hit it:

- `describe_book` catches only `BookError` (`catalog.py:78`). So `bgr catalog` crashes on any library that contains one
  bad graph. `bgr generate` crashes too: it runs every variant and then dies in `register_book` (`builder.py:83`) with a
  traceback, and never prints the results it has.
- `bgr order` on a cyclic graph prints a raw traceback (exit 1). The `_guard` wrapper only catches `BookError`.

**Fix:** catch `CycleError` in `default_target()` and in `plan()` and re-raise it as `BookError` (with the members of the
cycle).

### B6 (Medium, confirmed): `retitle_heading` reads the label as a regex replacement
`graph.py:170-171` passes `f"## {label}"` as the `repl` argument of `re.sub`. A label with a backslash (very common in math
books: `$\alpha$ decay`, `$\mathbb{R}^n$`) is corrupted or raises an error. My probe turned `$\alpha$` into `$<BEL>lpha$`;
`\d` or `\g` raise `re.error`, and the page is never written.

**Fix:** pass a function as the replacement, `lambda _m: f"## {label}"`. The same pattern exists in `pages.py:59`; it is
safe today only because the `_ui()` strings are constants.

### B7 (Medium, confirmed): model output reaches the HTML without escaping
The comment at `render.py:44-45` says other HTML "is still escaped by `_inline_md` for XSS safety", but `_inline_md`
(`render.py:14-19`) escapes only the text inside backticks. Three paths are open:

- Prose: `Hi <script>alert(1)</script>` is emitted as is.
- Mermaid fences go out unescaped (`render.py:62-64`), so `</pre><img onerror=…>` breaks out of the block.
- Any line starting with `<figure` passes through verbatim up to `</figure>`, attributes and scripts included.

Today the only input is the author's own graph plus the model. But the next planned feature is ingestion from PDFs
(concept-book-press), which puts third-party text into the prompts: a prompt-injection path to stored XSS on a published
site.

**Fix:** call `_esc()` on the text first in `_inline_md`. For Mermaid, escape only `<` and `&` (Mermaid decodes entities).
For figures, check against a strict pattern (`<figure class="cb-figure">`, an `<img>` with an `https` src on the allowed
hosts, `<figcaption>` with plain text and `<a href>`).

### B8 (Medium, confirmed): duplicate node ids across sections pass validation
`load_graph` adds the same id once per section (`graph.py:146-153`). The later section's `kind` wins, but `node()` returns
the first section's data (`graph.py:59-64`). For `x` declared as both a primitive and a concept, `validate()` returns `[]`
and `kind('x') == 'concept'`, while `context('x')` is the primitive's `defines` text. This is silently inconsistent.

**Fix:** report "declared in both `primitives` and `concepts`" in `validate()`. While there, reject a `composed_of`/`needs`
given as a string, which `list()` currently splits into characters (`graph.py:150`), and a section that is not a mapping.

### B9 (Medium): `--target-node` applies to every chapter
`cli.py:115` passes `target=node` to `generate_book`, which passes it to every chapter. A node id from one chapter makes
every other chapter fail in `prepare` ("target … is not a node"). Either require `-c` together with `--target-node`, or
skip chapters that do not contain the node.

### B10 (Medium): one bad chapter aborts the whole book and skips the catalog update
`builder.generate_chapter` calls `load_graph(graph)` *outside* its `try` block (`builder.py:46`), and `generate_book` has
no per-chapter protection. So chapter 3's missing graph raises out of the loop: chapters 1–2 were generated, but their
results are never printed and `register_book` never runs. Record the error in a `ChapterResult` instead, as already
happens for a `RecipeError`, and register the catalog in a `finally` block.

### B11 (Low): the primitive-budget check is a substring count, and does nothing outside English
`new_primitives` (`graph.py:110-113`) counts every primitive name that appears as a substring anywhere in the text:

- Primitive `set` matches "settings", and `a` matches almost any text.
- It counts *all* primitive mentions, not *new* ones, so a concept made of three primitives always exceeds a budget of 2
  and always pays for a refinement.
- On a `zh` page the English ids never appear, so the check never fires.
- The feedback says "at most **one** new primitive" (`steps.py:19`), while the default budget is 2. It also does not say
  *which* primitives were flagged, so the refinement cannot do much with it.

Suggested fix: match whole words on the ids **and** the labels in the page language; leave out the node's own direct
`composed_of`; name the offending primitives in the feedback.

### B12 (Low): the cache key leaves out things that change the output
`section_params` (`graph.py:157-161`) covers language, style, model and a hash of `defines`. It does not cover:

- the prompt templates;
- the style-guide text, including the rigor tier (B3);
- `primitive_budget` (which decides whether a refinement happened);
- the node label (which is in the prompt).

So editing `write_section.md` or `styles.py` keeps serving old sections until `--skip-cache` is used. Add a short hash of
the three prompt files plus the resolved `style_guide`. The payoff key also ignores the target's prerequisites and
applications (`steps.py:91`).

### B13 (Low): smaller issues
- `catalog.read_catalog` treats corrupt JSON as an empty catalog (`catalog.py:32-36`), and the next `update_catalog` then
  overwrites the file, so every other book's entry is lost. `bgr catalog` can rebuild it, but `register_book` should
  refuse, or back the file up, instead of overwriting it.
- `cache_put` writes to a fixed `<name>.tmp` (`cache.py:31`). Two concurrent runs of the same variant race on it, and one
  `os.replace` can fail. Use `tempfile.NamedTemporaryFile(dir=…, delete=False)`.
- `scan_library` does not check that `book.yaml`'s `press:`/`book:` match its folder (`catalog.py:108-111`). The catalog
  can then list `acme/demo` for a book that `_find_book("acme/demo")` cannot find.
- `fill()` replaces placeholders one after another (`render.py:246-250`). Model text containing `{footer_meta}` (in the
  body) gets the footer inserted into it. Escape `{` in values, or substitute everything in one pass.
- `write_section.md:28-31` repeats the same two-line instruction twice (a copy-paste slip).
- `_find_book` prefers a path relative to the working directory over the `press/book` form (`cli.py:25-27`). A folder
  `acme/demo` in the working directory hides the library entry.

---

## 4. Weaknesses (design and quality, not bugs)

1. **Each section sees only its own `defines`.** `write_section` gets `concept`, `label` and `context`, and nothing about
   the node's prerequisites or the sections already written (`steps.py:56-58`). The point of a teaching order is that
   section *k* builds on 1…*k*−1; at present each section is written in isolation. Passing the prerequisite labels (and
   their one-line `defines`) is cheap and likely the biggest quality gain. (If the SPL version did the same, this is a gap
   it inherited, not one the port introduced.)
2. **Every step reloads the graph and recomputes the plan**, in a new interpreter: about 3 subprocesses per section plus
   4 fixed, roughly 0.3–0.5 s each. That is fine for 20 nodes and noticeable at 200 × levels × languages. `prepare`
   already returns `order`; `round` could take `order[node_index]` from the loop input instead.
3. **The Markdown converter is minimal**, kept from the old apps on purpose:
   - `<li>` is emitted without `<ul>`/`<ol>`, so numbered lists show as bullets and the HTML is invalid;
   - `*…*` inside `$…$` becomes `<em>` (`$a*b*c$`);
   - there are no tables, links or blockquotes;
   - headings can get duplicate `id`s.

   Moving to `markdown-it-py` with a math plugin would fix all of these and B7 together, but pages would then look
   different from the old ones. That is a product decision.
4. **Stale pages are never removed.** If a node is removed or renamed, its old `concept_*.html` stays in the output folder,
   and `_books_in` still lists old `book_<target>.html` files in the catalog.
5. **`--max-llm-calls` applies per variant, not per book.** `bgr generate` on a book with 10 chapters × 2 levels × 2
   languages is allowed up to 8,000 calls. The help text should say so, or there should be a book-wide limit as well.
6. **The CLI exposes no `checkpoint`/`resume`/`workers`/`record`/`replay`**, though `run_recipe` supports them. The cache
   makes a rerun mostly cheap, but replay would make bug reports reproducible.
7. **The level and style tables are thin.** `styles.py` has 7 profiles, but `levels.py` maps only 4. `middle_school` and
   `high_school` cannot be reached from `book.yaml`, and an unknown level silently falls back to `college`
   (`levels.py:10`). `load_book` does reject unknown levels, so that fallback is unreachable: drop it, or expose the extra
   styles.
8. ~~**`graf validate` exits 1 on a valid recipe**~~ **Retracted** (§8): it exits 0. The exit 1 I saw came from a `grep`
   that ran later in the same shell command, not from `graf`.

---

## 5. Gaps

### Compared with the SPL workflow (some already listed in CLAUDE.md)
- The symbolic `verify_section` check (sympy/z3 per domain) is not ported; only the primitive-budget check runs, and it is
  weak (B11). The `styles.py` docstring still refers to `graph_lib.verify_content`.
- The old spl3 cache is not read, so the first run on a migrated `cb-*` book pays for every section again.
- `migrate`, `publish`, ingestion and the web app are not built yet (stated in the README).

### Compared with the sibling graf apps
| | app-graph | data-graph | work-graph | **book-graph** |
|---|---|---|---|---|
| test files | 7 + fixtures | 3 + fixtures | 14 | **2** |
| CLI tests (`CliRunner`) | yes | yes | — | **none** |
| `docs/GUIDE`, `docs/DEMO` | yes | DEMO | yes | **none** (this file is the first in `docs/`) |

Missing tests worth adding, in order:
1. the recipe's `refused` exit (a library outside the allowed roots should end with `E_GENERATE_REFUSED`, with no model
   call);
2. how many times `index` runs (B1);
3. a run where some sections are cached and some are not;
4. a `CycleError` in `catalog`/`order` (B5);
5. labels containing a backslash (B6);
6. HTML escaping (B7);
7. a dotted model name (B4);
8. `bgr validate|order|generate|catalog|list` through `CliRunner`, including exit codes.

---

## 6. Suggested order of work

1. **B1, B2, B6, B5:** each a few lines, each a real failure.
2. **B3 and B4:** pass `tags` and the full model string into the recipe; one function for model slugs.
3. **B7:** escape the Markdown output before ingestion lands.
4. **B8–B10**, then the tests in §5.
5. Pass prerequisite context to `write_section` (Weakness 1), then add a prompt hash to the cache key (B12).
6. Then the planned features: `migrate` (with a spl3 cache import if possible), `publish`, ingestion.

---

## 7. Response (Claude Sonnet 5.5, 2026-11-25)

Status: fixes applied in the working tree, **not committed**. `pytest`: 39 passed (was 20), scripted model, no LLM calls.
`graf validate` on the recipe passes. B-numbers are the review's own. New regression tests are in `tests/test_review.py`
(named after the B-number they cover) and `tests/test_generate.py`.

### 7.1 Bugs: all 13 agreed and fixed

| | Fix | Where | Test |
|---|---|---|---|
| **B1** | The payoff is cached *before* the join: `p_write -> p_store -> p_stored -> p_final`, and `index` fires on `p_final` only. Each of `p_final`, `index`, `path`, `done` now runs once. | `recipes/generate_chapter/generate_chapter.graph.yaml` | `test_every_step_after_the_payoff_runs_once` (counts events via `on_node`) |
| **B2** | Confirmed in `graphlang/grafr/solver.py`: a SOLVE step sees only `PATH` and `PYTHONUTF8`. The builder reads `BOOKGRAPH_WRITE_ROOTS` and passes it as a new recipe input `write_roots`; `write_root_ok(path, extra_roots)` takes it as a parameter. | `steps.py`, `builder.py`, recipe, `graflang.errors.yaml` still accurate | `test_policy_refuses_a_folder_outside_the_roots_with_no_model_call`, `test_extra_write_roots_are_a_parameter_not_the_environment` |
| **B3** | Rigor is inferred from `subject` (book slug + tags, passed by the builder) plus the graph's `domain:`; the chapter folder name is only the last fallback. | `steps.prepare`, `builder.py`, recipe input `subject` | `test_subject_decides_the_rigor_note` |
| **B4** | `model_dir_name` makes the model part path-safe (`ollama:qwen2.5:7b` -> `qwen2-5-7b`). The cache key and recipe `model` input now carry the **full** `adapter:model`; the page footer and folder use the slug. | `book.py`, `builder.py`, `steps.py` | `test_dotted_model_names_and_adapters_sharing_a_folder` |
| **B5** | `ChapterGraph._order` turns zinet's `CycleError` into `BookError` for `default_target()` and `plan()`. `catalog` records it as the chapter's `error`; `order` prints one line; `generate` no longer dies after the loop. | `graph.py` | `test_cycle_is_a_book_error_not_a_traceback` |
| **B6** | `re.sub` replacements are functions (`lambda _m: ...`) in `retitle_heading` and in the payoff heading in `pages.py`. | `graph.py`, `pages.py` | `test_backslash_in_a_label_survives` |
| **B7** | `_inline_md` escapes first (the backtick content is no longer double-escaped); mermaid escapes `&` and `<` only (keeps `-->`); display math is escaped; a `<figure>` passes through only if it matches one strict pattern (`cb-figure`, https image on wikimedia/openstax/rcsb/nlm.nih.gov, plain-text caption, optional https link), else it is shown as escaped text. | `render.py` | `test_model_output_is_escaped`, `test_an_allowed_figure_passes_through` |
| **B8** | `validate()` reports an id declared in two sections. `load_graph` raises `BookError` for a section or node that is not a mapping and for `composed_of`/`needs` that is not a list. | `graph.py` | `test_duplicate_ids_and_string_deps` |
| **B9** | `--target-node` without `-c` is a usage error (exit 2). I chose "require `-c`" over "skip chapters without the node". | `cli.py` | `test_target_node_needs_a_chapter` |
| **B10** | `generate_chapter` does graph loading and style resolution inside its `try` and returns a failed `ChapterResult`. `generate_book` registers the catalog in a `finally`; a catalog error is reported (`BookResult.catalog_error`, printed to stderr, exit 1) instead of hiding the results. The "no model" check now runs before any generation. | `builder.py`, `cli.py` | `test_a_bad_chapter_does_not_abort_the_book_or_the_catalog` |
| **B11** | `new_primitives` returns the list of flagged primitives: whole-word match on id and on the label in the page language (substring for non-ASCII, since CJK has no word boundaries); the node itself and its **direct prerequisites are excluded**. Feedback now says "introduce at most N new primitive(s) ...; this one introduces M: names" using the real budget. | `graph.py`, `steps.check`, recipe (`check` now gets `node` and `language`) | `test_primitive_check_is_whole_word_and_names_the_offenders`; `test_primitive_budget_triggers_one_refinement` updated (now 2 refinements, not 5, because prerequisites no longer count) |
| **B12** | Cache params now include a `salt` = hash of the three prompt files + the resolved style guide + the primitive budget (`steps.cache_salt`, computed in `prepare`, carried as `key_salt`). The node key hashes label + `defines`; the payoff key hashes label, `defines`, prerequisite labels and application labels. | `steps.py`, `graph.section_params`, recipe | `test_cache_misses_when_the_prompt_inputs_change` |
| **B13** | `read_catalog` raises `BookError` on a damaged file (never treats it as empty, never overwrites it); `cache_put` uses `tempfile.mkstemp`; `scan_library` skips a book whose `press:`/`book:` do not match its folder; `fill()` substitutes in one pass; the duplicated two lines in `write_section.md` are gone; `_find_book` lets `press/book` in the library win over a same-named local folder (a path starting with `.`, `/`, `~`, or a file, still means the path). `list` now goes through `_guard`. | `catalog.py`, `cache.py`, `render.py`, `prompts/write_section.md`, `cli.py` | `test_corrupt_catalog_is_never_overwritten`, `test_fill_is_one_pass`, `test_library_entry_beats_a_folder_of_the_same_name` |

Also done from the weaknesses and gaps:
- Weakness 5: `--max-llm-calls` help text now says the cap is per chapter x level x language x model run.
- Weakness 7: an unknown level now raises (the silent `college` fallback was unreachable from `book.yaml`).
- Gap: the `styles.py` docstring no longer refers to `graph_lib.verify_content`.
- §5 tests: items 1-8 are covered (refused exit, index runs once, partly cached run, cycle in catalog/order, backslash label, escaping, dotted model name, CLI through `CliRunner` with exit codes). The CLI test is basic, not exhaustive.
- Docs: `CLAUDE.md` (steps cannot read the caller's environment; join rules; untrusted model output; new cache key) and `CHANGELOG.md` updated.

### 7.2 Behaviour changes you should know about

These follow from the fixes and affect existing output or numbers:

1. **The cache key changed** (new `salt`, label in the key, full model string). Anything generated by the first commit is a cache miss once. No migrated data is affected, since migration is not built.
2. **B11 changes what triggers a refinement.** A section is only checked for primitives that are not the node's own prerequisites, so fewer sections get a refinement call than before. That is cheaper and, I think, closer to the intent ("new" primitives), but it is a behaviour change from the SPL workflow.
3. **B7 can change what the model's figures look like.** An `<img>` from a host outside the allow list now renders as visible escaped text instead of an image. The prompt already restricts the model to those hosts.

### 7.3 Questions for you to decide

| # | Question | My view |
|---|---|---|
| Q1 | **Model folder name (B4).** The folder is the model part only (`sonnet`, `qwen2-5-7b`), which keeps the old `output/core.en/<model>/html` layout. Consequence: `ollama:llama3` and `openrouter:llama3` share one folder, and the second overwrites the first's pages (their caches are separate, so the second run regenerates). The review suggests keeping the adapter in the slug (`ollama-llama3`). | Keep the model-only folder for compatibility with the existing `cb-*` content, and decide on the adapter prefix before `migrate` is written. If you will never run the same model name through two adapters, there is no collision to worry about. |
| Q2 | **Prerequisite context in `write_section` (Weakness 1).** Not done. Passing each node's prerequisite labels and one-line definitions is cheap and may be the biggest quality gain. | Worth doing, but it changes what the model sees, so output will differ from the SPL-era books and the cache keys change again. I would try it on one chapter and compare before making it the default (or put it behind a `book.yaml` flag). |
| Q3 | **Markdown converter (Weakness 3).** Not changed. `<li>` has no `<ul>`/`<ol>`, `*..*` inside `$..$` becomes `<em>`, no tables or links. Moving to `markdown-it-py` fixes these but changes how all pages look. | Product decision. If you want parity with the old apps, leave it; if you want correct HTML, switch and regenerate. |
| Q4 | **`graf validate` exit code.** The review says it exits 1 because of the model-call-cap warning. Here it exits 0 (same recipe, with and without a `max_iterations`), so I changed nothing. | Cannot reproduce. Which `graf` version/command did you or the reviewer run? |
| Q5 | **Styles `middle_school` and `high_school`.** `styles.py` has 7 profiles, `levels.py` maps 4 levels, so two styles are unreachable. | Either add levels for them or delete the two profiles. I did not guess. |
| Q6 | **B9 behaviour.** I required `-c` with `--target-node`. The alternative is to run only the chapters that contain the node. | Keep mine; it is explicit. Say if you prefer the other. |

### 7.4 Deferred (not done, no decision needed yet)

- Weakness 2: every step reloads the graph and recomputes the plan in a new interpreter (`round` could take `order[node_index]` from `prepare`). Fine for now; matters at hundreds of nodes. The tests take about 80 s because of it.
- Weakness 4: stale pages are not removed when a node is renamed or removed.
- Weakness 6: `checkpoint`, `resume`, `workers`, `record`, `replay` are not exposed on the CLI.
- `docs/GUIDE` and `docs/DEMO` like the sibling apps; a fuller `CliRunner` suite.
- Still true from §5: the symbolic `verify_section` is not ported, the old spl3 cache is not read, and `migrate`, `publish`, ingestion and the web app are not built.

---

## 8. Verification of the fixes (Opus 5.5, 2026-11-25)

I checked the working tree, which is not yet committed: I read the diff, ran `pytest` (39 passed), ran `graf validate`
(exit 0, graf 0.3.0), re-ran my original probes, and probed the new code.

### 8.1 The fixes hold

| | Re-check |
|---|---|
| B1 | An uncached run now shows `p_store`, `p_final`, `index`, `path` and `done` once each (before: `index`, `path` and `done` twice). |
| B2 | `write_roots` is a recipe input, read by the builder; the `refused` exit is tested end to end. |
| B3 | Rigor now comes from the book slug, the tags and `domain:`. |
| B4 | `model_dir_name` makes the name path-safe; the cache key carries the full `adapter:model`. (My probe's "model rejected" lines call `safe_segment` on raw names directly; they are expected.) |
| B5 | `bgr order` on a cyclic graph prints a one-line error; the catalog records it as the chapter's `error`. |
| B6 | `$\alpha$` survives `retitle_heading`. |
| B7 | `<script>`, a mermaid `</pre>` breakout and a figure from a host outside the allow list are all escaped. |
| B8 | An id declared in two sections is reported. |
| B9–B13 | Hold as described in §7.1. |

### 8.2 New or remaining issues

1. **(Medium) The primitive check still counts primitives that were already taught.** `new_primitives` leaves out only the
   node and its *direct* prerequisites (`graph.py`, `skip = {node, *self.prerequisites(node)}`). A section on `addition`
   (made of `counting`, which is made of `idea` and `quantity`) that mentions "idea" or "quantity" is told it introduces 2
   new primitives. But every ancestor comes before the node in the teaching order, so none of them is new. The result is
   wasted refinement calls, and feedback asking the model to stop referring to earlier material.
   **Fix:** `skip = {node} | nx.ancestors(self.G, node)`.
2. **(Medium, pre-existing; matters more now) An unterminated `<figure` drops the rest of the section.**
   `_md_to_html("Intro\n\n<figure class=\"cb-figure\">\n<img src=x>\n\nMore text after.")` returns only
   `<p>Intro</p>`: the buffer is never flushed if `</figure>` never comes. **Fix:** after the loop, if `in_raw_html`,
   append `_safe_figure(...)` (which escapes it), or end the block at the first blank line.
3. **(Low, introduced by the B13 fix) An existing relative path whose first folder is not a valid segment now fails.**
   `bgr validate books.v2/demo`, run where `./books.v2/demo` exists, raises "press 'books.v2' must be letters…" before
   the code falls back to the path. **Fix:** in `_find_book`, try the library form only when both parts pass
   `safe_segment`; otherwise fall through to `p.exists()`.
4. **(Low) `bgr catalog` cannot rebuild over a damaged catalog.** `scan_library` goes through `update_catalog`, which
   reads the old file first and now raises. The error message does say to delete the file first, so this is acceptable.
   Since a full scan never needs the old content, it could write the new catalog without reading the old one.
5. **(Nit) The cycle message repeats itself:** "the graph has a cycle among: dependency cycle among: a1, a2". Drop the
   prefix in `ChapterGraph._order`, since zinet's message already says it.
6. **(Nit) CLAUDE.md states the `on: [a, b]` rule twice** (the line ending "exclusive branches only" and the next line).

### 8.3 My view on the questions in §7.3

- **Q1:** agree. Keep the model-only folder for now, and decide on the adapter prefix before `migrate`.
- **Q2:** agree: try it on one chapter behind a `book.yaml` flag first.
- **Q3:** product decision. Weighing it again: since B7 the converter is safe, so this is now only about correct HTML.
- **Q4:** my error; see the retraction in §4.
- **Q5:** add `middle_school` and `high_school` as levels rather than delete them. They come from the concept-book-base
  profiles, and the geometry content uses them.
- **Q6:** agree: requiring `-c` is clearer.

### 8.4 Follow-ups fixed (Opus 5.5)

Items 1–3, 5 and 6 of §8.2 are fixed in the working tree; item 4 is left as is. `pytest`: 42 passed.

| | Fix | Test |
|---|---|---|
| 1 | `new_primitives` leaves out the node and **all** its ancestors (`nx.ancestors`). `test_primitive_budget_triggers_one_refinement` now uses budget 0: with the new rule, only the two primitive sections name a primitive that is not an ancestor. | `test_primitives_already_taught_are_not_new` |
| 2 | An open `<figure>` ends at the first blank line or at the end of the text, and is escaped (it cannot match `_FIGURE_OK`). The rest of the section still renders. | `test_unterminated_figure_does_not_swallow_the_section` |
| 3 | `_find_book` tries `press/book` under the library only when both parts are valid segments; otherwise it falls through to the local path. | `test_local_path_with_a_dot_still_works` |
| 5 | The cycle error is now `<path>: dependency cycle among: a1, a2`. | (existing B5 test) |
| 6 | The duplicate `on: [a, b]` rule is removed from CLAUDE.md. | — |

---

## 9. Against the plan (`docs/DEV/readme-book-graph-plan.md`) — Opus 5.5, 2026-11-25

This section measures the implementation against the plan, going beyond the bugs in §3 and §8. What I checked:

- every existing `graph.yaml` except cb-zinets: 260 files under `*/public/domains/*/input/`;
- the old pipeline in `concept-book-base/spl/` (`build_concept_book.spl`, `tools.py`, `graph_lib.py`, `style_profiles.py`);
- the spl3 content cache (`SPL.py/spl3/cache/`) and the real cache databases;
- how conceptbook-app and concept-book-base read generated pages.

### 9.1 Where it meets the plan, verified

| Plan item | Result |
|---|---|
| Back-compat: "all existing `graph.yaml` files must load as-is" | **260 / 260** load and pass `validate`. |
| Same teaching order as the old apps (CLAUDE.md claims "exactly") | **260 / 260** give the same order as the old `graph_lib.productivity_order` (target = the last application, weight 1.5). |
| "Keep prompts verbatim" | Verbatim, apart from the parameter renaming and one duplicated two-line instruction that was removed (that duplicate was in the SPL original too). |
| Single copy of `styles.py` | Identical to `concept-book-base`, apart from three docstrings. |
| HTML looks alike | `_MATHJAX_HEAD` and both page templates are identical to `tools.py`. The CSS differs only in the credit class name (but see 9.2-2). |
| No `graph_lib` copy; graflang/zinet/dd-llm are dependencies | Yes. |
| [WEN] answers: one repo, SPL dropped, press > book > chapter, conceptbook-app and cb-zinets left alone | All followed. |
| Guarded writes, `max_llm_calls`, logs in `~/book-graph/logs`, offline recipe tests | Yes. |
| SPL behaviour kept | The payoff is written only for an application target; the `<target>__payoff` key; localized headings; the cache-key fields language, style, model and defines-hash. |

### 9.2 Where it falls short of the plan

**1. (High) The old cache can be reused, but no code does it, and the code says it can't be done.**
The plan says: port the cache keys and don't re-derive them (Phase 3); "never regenerate existing content during
migration (cache keys must match)" (§5); and every `cb-*` book should rebuild "with unchanged cached content" (§6).

`cache.py` says the old spl3 keys "were not recorded in a form that can be recomputed here". That is wrong:

- spl3's key is `content_key(concept, params, "v1", {})` (`spl3/cache/keys.py`), and it recomputes for **798 / 798**
  entries in `cb-meta-health/spl/.spl/` and **669 / 669** in `concept-book/spl/.spl/`.
- 444 of the cb-meta-health entries use exactly `{ctx, language, model, style}`. The first commit's
  `section_params` produced that same JSON, with `model` = the folder name, so it was one reader away from reusing them.
- The B4 and B12 fixes (full `adapter:model`, the label in `ctx`, a salt) moved the key further from it. That was my
  recommendation in §3, and it conflicts with the plan. I should have checked the plan first.

**Fix, without undoing B4/B12:** on a miss, look the section up read-only in the book's spl3 store
(`<repo>/spl/.spl/content_cache.db`, through `spl3.cache.get_content_cache(...).get(concept, legacy_params, "v1", {})`).
Use `legacy_params = {language, style, model: <folder>, ctx: sha256(defines)[:16]}`, and copy any hit into `.bg_cache`.
Put it behind a `book.yaml` key (`legacy_cache:`) or in `migrate`. The older `{domain, language, llm, lvl}` entries in
concept-book are a different shape; they would need their own mapping, or can be left out.

**2. (Medium) conceptbook-app depends on the class name that was renamed.**
The pages now use `footer.bg-credit`. `conceptbook-app/src/components/ContentPanel.js:826` removes `.spl-credit` before
it extracts page text, so the footer text now leaks into the extracted chunks. `contentExists.js` still works, because
it also accepts "Generated by". WEN's answer on content location points at aggregation in conceptbook-app, so this
consumer matters. **Fix:** emit `class="spl-credit bg-credit"` (and the matching `__meta`/`__powered` class names).

**3. (Medium) Only the generation part of the plan exists, built out of the plan's order.**
Phase 1's gate ("no generation yet — pure packaging"; `bookgraph build` reproduces cb-calculus) and Phase 2 (one `web/`)
were skipped, and Phase 3 was built first. That is defensible, since generation is the core and now well tested. But
none of the user-facing success criteria in §6 can be met yet: `new` + `run` making a book, books rebuilding with
unchanged URLs, retiring concept-book-base and press's publish pipeline.

| Plan CLI | Status |
|---|---|
| `new`, `validate`, `generate` | done (`new PRESS BOOK`; the alias is `bgr` rather than `bg`, which is a shell builtin, so that is a good change) |
| `ingest`, `extract`, `build`, `serve`, `publish`, `run`, `migrate` | not built |
| (not in the plan) `order`, `catalog`, `list` | added |

**4. (Medium) Output the web apps need is not produced.**
- The **navigator** (`output/graph.html`, vis.js; `has_navigator` in the catalog) is not generated. The plan keeps it,
  and `zinet.vis` (cytoscape) is the intended replacement for `scripts/concept_graph.py`.
- **The catalog has a different shape.** book-graph writes nested `presses > books > chapters`. concept-book-base and
  conceptbook-app read a flat list of `{id, name, description, capstone, nodes, …, tags, has_navigator, has_book,
  books[]}`. `build` or `export` will need an adapter.
- **Chapter ids are local to their book** (`ch01`), while the old ids are global (`calculus_ch01`), and conceptbook-app
  lays content out as `public/domains/{publisher}/{id}/`. Decide the global id now (e.g. `<book>_<chapter>`). It
  decides URLs, the aggregator's layout and legacy-cache lookups, and it is what the rigor fix (B3) worked around.

**5. (Medium) Not resumable as the plan intended.**
The plan has `generate_concept` and `generate_book` recipes, "resumable" through GraphLang checkpoints, so that press's
`.pipeline/publish.db` stage tracker can be retired. Instead there is one recipe, `generate_chapter`. The book-level
loop is plain Python, and the CLI exposes no `--checkpoint`/`--resume`. The section cache makes a rerun cheap, which
covers most of the need, but the plan's claim is not met.

**6. (Low) The Phase 3 checks are missing.** There is no `record`/`replay` comparison against existing generated HTML,
and the symbolic `verify_section` (the SPL's second refinement pass) is still not ported. CLAUDE.md lists the latter.

**7. (Low) `validate` covers less than the plan's list** ("acyclic, reducible, connected, tiers"). Connectivity (nodes
that never reach the capstone) and `tier` consistency are not checked. The optional app-graph `validate`/`drift` reuse
is not used.

**8. (Low) The dependency is not pinned.** `graflang>=0.1.0`, but the recipe needs 0.3 features (`graphlang.recipes`,
GUARD), and app-graph pins `graflang>=0.3.0,<0.4`. The plan's risk table says to pin it. Use the same pin as app-graph.

**9. (Info) Parts of `book.yaml` are not used yet:** `publish:` is absent, and `site:` is read but nothing uses it.
That is fine until build/publish exist.

### 9.3 Scorecard by phase

| Phase | Status |
|---|---|
| 0 Scope | done ([WEN] answers followed) |
| 1 Skeleton + book.yaml + `build` | **partial**: `book.yaml`, `validate` and the library are done; `build` is not |
| 2 Single web app | not started |
| 3 Generation as recipes | **mostly done**: prompts, order and cache fields are faithful; missing are cache continuity (9.2-1), resumability, replay checks and `verify_section` |
| 4 Ingestion/extraction | not started |
| 5 Publish + migrate | not started |

### 9.4 Recommended next steps

1. Legacy cache read-through (9.2-1), **before** any real generation on a migrated book. Otherwise the first run pays
   again for content already paid for.
2. Keep the `spl-credit` class (9.2-2). This is a one-line change.
3. Decide the global chapter id and write the flat-catalog adapter; add the navigator through `zinet.vis` (9.2-4).
4. Pin `graflang>=0.3.0,<0.4` (9.2-8).
5. Expose `--checkpoint/--resume`, or move the book loop into a recipe (9.2-5).
6. Then the plan's own Phase 1 gate: `bookgraph build` reproducing cb-calculus.

### 9.5 Fixes made (Opus 5.5, 2026-11-25)

Items 9.2-1, 9.2-2 and 9.2-8 are fixed in the working tree, which is not yet committed. `pytest`: 45 passed;
`graf validate`: exit 0.

| | Fix | Where | Test |
|---|---|---|---|
| 9.2-1 | **Reuse of the old cache.** A new optional key, `book.yaml: legacy_cache: <path to the SPL app's spl/.spl>`, becomes a recipe input. On a miss in `.bg_cache`, `round` and `payoff_round` look the entry up in the spl3 store, using spl3's own key (`legacy_params` = `{language, style, model: <folder>, ctx}`; rubric `v1`, no deps). Stale entries are a miss, as in spl3. The store is opened read-only (`mode=ro`), and values are unpickled with an unpickler that refuses every global. A section hit is copied into `.bg_cache` by `store`, which is `risky: true`; the manifest says `legacy`. A payoff hit is read each run, not copied. `--skip-cache` skips both caches. | `legacy.py` (new), `steps.py`, `book.py`, `builder.py`, recipe | `test_legacy_spl3_cache_is_reused_and_copied`, `test_legacy_reader_refuses_pickled_objects` |
| 9.2-2 | The footer is `class="spl-credit bg-credit"` (the `__meta` span too), so conceptbook-app's `.spl-credit` filter still works. | `render.py` | `test_footer_keeps_the_spl_credit_class` |
| 9.2-8 | `graflang>=0.3.0,<0.4`, as in app-graph. | `pyproject.toml` | — |

Checked on real data, cb-meta-health's `spl/.spl` cache:

- `legacy_key` recomputes **444 / 444** of its ctx-style keys.
- Using today's graphs, 440 of those match a node and are read. The other 4 nodes have had their definitions edited
  since, so a miss is the correct result.
- End to end: a library book over `meta_health_ch03` with `legacy_cache:` set, at `core.en` with model
  `claude_cli:claude-sonnet-5`, generated all **24 sections and the payoff with 0 model calls**.

Still open from §9.2:

- the global chapter id, the flat-catalog adapter and the navigator (9.2-4);
- resumability (9.2-5);
- replay checks and `verify_section` (9.2-6);
- the extra `validate` checks (9.2-7).

The older `{domain, language, llm, lvl}` and ctx-less entries are deliberately not looked up: their text may belong to
an earlier definition of the node.

---

## 10. Build plan, step 3: `migrate` and `export` (Opus 5.5, 2026-11-25)

This delivers the content half of the plan's Phase 1 (book.yaml + "`build` reproduces an existing book from its existing
`public/domains/`") and `migrate` from Phase 5. The web build itself (Phase 2, one `web/`) is not part of it.

### 10.1 What was added

- **A global chapter id.** It is `Chapter.global_id`, defaulting to `<book>_<chapter>`. That reproduces the existing ids
  (`calculus` + `ch01` = `calculus_ch01`), so URLs do not change. An explicit `global_id:` is allowed, and two chapters
  sharing one is an error.
- **`bgr export TARGET DOMAINS`** (`export.py`, `export_book`). It writes each chapter's graph, pages and navigator, plus
  the book-level files (`<book>/domains/`: the super-graph, `groups.json`, …), into an app's `public/domains/`. It then
  merges the chapters into the apps' **flat** `catalog.json`:
  - other entries are kept, and a chapter already listed is replaced where it stands;
  - the write takes `catalog.json.lock` with the same flock the apps' `catalog_lock.py` uses, and is written the same way
    (`indent=2`, trailing newline);
  - an entry is the chapter's `catalog:` fields from book.yaml, kept as they are (`name`, `i18n`, `source`, `publisher`,
    `pdfs`, `default_level`, …), plus the computed fields: `id`, `capstone`, the counts (computed as press's
    `sync_from_press` does), `has_navigator`, `has_book`, `books` and `generated_concepts`, listed from the files on disk.
- **`bgr migrate REPO`** (`migrate_repo`). It reads a `cb-*` repo's `public/domains/` into `<library>/<press>/<book>/`:
  - each catalog entry becomes a chapter (`calculus_ch01` → `ch01`; any other id is kept, with `global_id:`);
  - graphs, `concept_sources.yaml`, generated pages, navigators and book-level files are copied;
  - levels, languages and model folders are read from `output/`, and models are written as `<adapter>:<folder>` (default
    `claude_cli`), so page folders and legacy-cache keys stay the same;
  - `legacy_cache:` points at the repo's `spl/.spl` when it has one;
  - the repo is only read, and an existing book is never overwritten.

### 10.2 Verified on every cb repo (13; cb-zinets left out)

`migrate` then `export`, compared with the repo's own `public/domains/`:

- **Files:** every file is byte-identical, with none missing and none extra. All 13 repos, from cb-linalg (219 files) to
  cb-world-powers (4,583).
- **Catalog:** the same chapters, in the same order. Every field difference falls into one of these kinds, each a
  correction of a stale or buggy old catalog:

| Count | Difference | Why the new value is right |
|---:|---|---|
| 1,951 | `generated_concepts` names with the `_<lang>` suffix (`counting_zh`, "Counting Zh") | the naming bug `catalog_svc.mark_book_generated` describes as fixed; the new entries use the bare node name |
| 635 | pages on disk that the old catalog never listed (621 concept, 14 book) | the old catalog was only updated by the API or batch run that made them |
| 174 | old records without `model`/`language` keys | always written now |
| 38 | entries with no counts | always computed now |
| 7 | stale counts (the graph was edited after its entry was written) | recomputed from the graph |
| 5 | catalog entries pointing at files that do not exist (4 book, 1 concept) | dropped: the old app showed "Content Not Available" for them |

`cb-meta-health` and `cb_biology` were migrated with `legacy_cache:` set. §9.5 shows that cb-meta-health's chapter 3
then generates with 0 model calls.

### 10.3 Still open

- **Navigators for new chapters.** `output/graph.html` is a vis.js page that the app's `GraphViewer.js` scripts through
  `frame.contentWindow` (relabelling, node selection, saved positions). zinet's cytoscape page does not meet that
  contract. New chapters therefore export with `has_navigator: false` until `concept_graph.py`'s page is ported, or
  zinet produces a page that meets the contract.
- **The super-graph** (`domains/graph.yaml`, from `build_super_graph.py`) is carried through, but not regenerated when a
  chapter graph changes.
- **The web build itself** (Phase 2: one `web/`, then `bgr build` = `export` + the Vite app with `site:` config), then
  `publish`.
- **Resumable book runs** (9.2-5), the `validate` additions (9.2-7), replay checks and `verify_section` (9.2-6).

---

## 11. Build plan, step 4: the navigator (Opus 5.5, 2026-11-25)

### 11.1 Which generator to port

There are six different `scripts/concept_graph.py` in the repos — the plan's §1 code drift in miniature:

- most `cb-*` repos share one older copy, without per-language `labels`;
- concept-book-base (also in cb-graph-network, cb-meta-health and cb-world-powers) adds `labels`;
- conceptbook-app adds a `timeline` layout and changes notes handling;
- cb-graph-intro, cb-zinets and SPL.py each have their own.

I checked which generator reproduces which shipped `graph.html` (cb-zinets left out):

- each repo's own copy reproduces most of its own pages;
- the concept-book-base copy reproduces all 9 of cb-meta-health's;
- a few pages match none of them, for example cb-graph-network's 8 and 16 of cb-world-powers' 17.

The plan folds concept-book-base's `src/` into the one `web/` (Phase 2), and its `GraphViewer.js` is the consumer whose
contract matters, so I ported **concept-book-base's** generator.

### 11.2 What was added

- **`navigator.py`**: `_load_yaml_graph` and `_to_html` copied **verbatim** from that script, extracted programmatically,
  with only the PyYAML import guard removed. It also passes the same `domain_name` the script derived (`"graph"`), so
  readers' saved notes and positions (localStorage key `graph`) keep working.
- **When a navigator is written:**
  - `export` and the new `bgr navigator TARGET [-c] [--force]` write `<chapter>/output/graph.html` when it is missing,
    or when the graph's sha256 differs from the one recorded in `<chapter>/.navigator`. That stamp file sits outside
    `output/`, so it is never exported.
  - `migrate` stamps the navigators it copies, so a migrated chapter keeps its own page until its graph is edited.
  - The check is on content, not mtimes: a git checkout or a copy sets mtimes arbitrarily. My first version compared
    mtimes, and the tests caught it rewriting every migrated navigator.

### 11.3 Verified

- **Identical to the script:** the output matches what concept-book-base's script produces, byte for byte, for all
  **260 / 260** existing chapter graphs. It also matches cb-meta-health's shipped `graph.html`, **9 / 9**. A test repeats
  this comparison, and skips when concept-book-base is not checked out.
- **Round trip:** `migrate` then `export` is still byte-identical for all 13 repos, so migrated navigators are left alone.
- **New chapters:** they now export with `has_navigator: true` and a working page.
- **Tests:** 54 passed.

### 11.4 Still open

- **conceptbook-app's additions** (the `timeline` layout through graph.yaml's `layout:` key, and its notes handling) are
  not ported. Decide when the aggregator integration is designed: port the conceptbook-app variant instead, or add the
  timeline mode on top.
- **Older navigators.** Pages made by the older generators have no `labels`, so the app cannot relabel them per
  language. `bgr navigator --force` upgrades them to the base version. Their notes key stays `graph`, but I have not compared
  the two versions' pages visually. Check one book in the app before running it on all of them.
- **Remaining plan steps:** the web build (Phase 2, `bgr build`), `publish`, resumable book runs, and the §9.2 items 6–7.

---

## 12. Build plan, step 5: the web build (Opus 5.5, 2026-11-25)

### 12.1 What the cb repos really customize

I diffed every cb repo's frontend against concept-book-base:

- **Most repos are not customized; they are older.** cb-calculus, cb-linalg, cb-chemistry and cb_biology run an older
  frontend: no `locales/`, no `html.js`, about 700 lines different across `src/`. So the plan's Phase 1 gate (rebuild
  cb-calculus's `dist/` identically) cannot be met by one shared app. Only a per-book copy of the old code could pass it,
  which is the fork model the plan retires. I used this gate instead: **the canonical app, built from the library,
  serves each book's content correctly.**
- **A current-version repo customizes a short list.** cb-meta-health, which is on the current frontend, changes only:
  - `index.html`'s title and description;
  - `locales/ui.yaml`'s app title, tagline and tag names;
  - the default level, hardcoded as `'intro'`/`'core'` in three components.

  `src/config.js` (the logo), the base path and the model list are the other per-book values.

### 12.2 What was added

- **`src/bookgraph/web/`:** concept-book-base's frontend (25 git-tracked files at `4c88c04`), shipped with the package.
  The plan sketched `web/` at the repo root, but a wheel install could not then build. It has three extension points:
  - `config.js` gains `defaultLevel`, `defaultModel` and `models`, and the three hardcoded literals now read them;
  - `vite.config.js` takes `BOOKGRAPH_BASE`;
  - the defaults equal concept-book-base's values, so an unconfigured build behaves the same.
- **`bgr build TARGET [--out] [--stage]`** (`build.py`):
  - it stages the app, exports the book into its `public/domains/` (dropping the writers' lock file), and writes
    `config.js`, `ui.yaml` and `index.html` from `book.yaml: site:`;
  - it then runs `vite build` with the site's base path;
  - `node_modules` is installed once per `package-lock.json` under `~/book-graph/web/` and linked into each stage, so a
    build takes about 2 s;
  - the model list shows only the book's models: on a static site, the others just lead to "Content Not Available".
- **`migrate`** now also carries a repo's `index.html` title and description, and its `ui.yaml` app title, tagline and
  tag names, into `site:`.

### 12.3 Verified in Chromium (Playwright, `tests/web/smoke.mjs`)

| Site | Result |
|---|---|
| cb-meta-health: our build vs the repo's own `vite build` | **The same rendering**: page title, home page text, all 9 chapter cards, navigator (26 nodes), table of contents, the content panel loading the capstone's page, and no console errors. The only difference is the model dropdown (ours lists `sonnet (Claude)` only). |
| cb-calculus, cb-world-powers, cb_biology (older content under the current app) | 6, 17 and 47 chapter cards; navigators with 49, 28 and 40 nodes, older navigators included; the capstone's content loads; no console errors. |
| A new library book | `BOOKGRAPH_WEB_TESTS=1 pytest -k browser` generates a chapter with the scripted model, builds it, and checks the title, the chapter card, the 5-node navigator and the generated content. It passes. |

`pytest`: 59 passed, plus that one opt-in test. The wheel contains all 25 web files.

### 12.4 Notes and open items

- **Titles of older repos.** cb-calculus, cb_biology and most older repos never changed the template's "ConceptBook"
  title, so a migrated `book.yaml` says `site.title: ConceptBook`. Set a real title per book.
- **No `serve` yet.** The Generate, PDF and Settings controls call `/api/*`, which only the local API provides, so they
  do nothing on a static site, as on today's GitHub Pages sites.
- **conceptbook-app** is a separate, larger frontend (multi-tenant). The plan and WEN leave it alone; it reads the same
  `catalog.json`/`public/domains` contract that `export` writes.
- **Still to do:** `publish` (GitHub Pages), resumable book runs, ingestion, and the §9.2 items 6–7.

---

## 13. Build plan, step 6: publish (Opus 5.5, 2026-11-25)

### 13.1 Design

Today every `cb-*` repo deploys with `npm run deploy` = `vite build && gh-pages -d dist --no-history --dotfiles`: a
force-push of the built site, with no history, to the repo's `gh-pages` branch over SSH. `bgr publish` keeps that result,
and makes it the policy-checked step the plan asks for (§2.3: "Publishing becomes an explicit policy-checked step
instead of a shell script").

- **The target.** `book.yaml: publish: {repo: OWNER/NAME | remote: URL-or-path, branch: gh-pages, cname: ...}`. `migrate`
  fills `repo` from the repo's GitHub `origin`.
- **The recipe** (`recipes/publish/`, no model calls):
  - `check` gathers four facts;
  - a GUARD (`policies/publish.cedar`) permits the push only when all four hold;
  - `deploy` (`risky: true`) copies the site, dotfiles included, adds `CNAME` if set, commits it as the single commit of a
    fresh history, and force-pushes it to the branch;
  - a refusal ends at the `refused` exit (`E_PUBLISH_REFUSED`), with one plain reason per failed fact.

  | Fact | Holds when |
  |---|---|
  | `site_ok` | the folder is a built site (`index.html`, `domains/catalog.json`) |
  | `remote_ok` | the remote is a GitHub URL or a local repository, and answers `git ls-remote` |
  | `branch_ok` | the branch is not the remote's default branch (read with `ls-remote --symref`), nor main/master: a publish replaces the branch's whole history |
  | `base_ok` | the site was built for where it will be served (`/<repo>/` on project pages, `/` on `<owner>.github.io` or a custom domain). The base is read from the built `index.html`'s asset URLs, so `--no-build` cannot publish a folder built for another path. |

- **Environment.** Both steps get `HOME` and `SSH_AUTH_SOCK` through GraphLang's `env_passthrough` (names only), so git
  uses your SSH keys or agent, and nothing else of your environment. `GIT_TERMINAL_PROMPT=0`, so a step never waits for a
  password.
- **The CLI** builds first (unless `--no-build`), then asks before replacing the live site (unless `--yes`). `--dry-run`
  goes through the same check and policy, and pushes nothing.

### 13.2 Verified

- **Tests (`tests/test_publish.py`).** They push only to local bare repositories, under an isolated `HOME` with its own git
  identity. They cover:
  - a dry run pushes nothing;
  - a publish puts exactly the site, plus `CNAME`, on `gh-pages` as one commit, and leaves `main` untouched;
  - publishing again keeps a single commit;
  - `main`/`master`, an unbuilt site and an unknown remote are refused;
  - the base-path rules, including a built page that disagrees with book.yaml;
  - the CLI's confirmation prompt (answering "n" pushes nothing), `--dry-run`, and `--yes -m`.
- **Against the real GitHub remote, read-only.** A migrated cb-meta-health, built and published with `--dry-run`:
  - the policy allowed it ("would push 917 file(s) … git@github.com:digital-duck/cb-meta-health.git gh-pages");
  - with `branch: main` it was refused ("the remote's default or a protected branch");
  - with a wrong `site.base` it was refused ("built for '/meta-health/' but will be served at '/cb-meta-health/'").

  Only `git ls-remote` reached GitHub; **nothing was pushed to any real repository.**
- `pytest`: 66 passed, plus 1 opt-in; `graf validate` on both recipes passes.

### 13.3 Before the first real publish

- **It replaces the live site.** A real `bgr publish` replaces that repo's `gh-pages`, the live site, with the shared
  app's build. Do it one book at a time, after checking the dry run and the built site locally (`npx vite preview`).
  cb-meta-health is the safest first candidate, because its frontend is already the current version (§12.3).
- **Set a real title first.** The older repos' titles say "ConceptBook" (§12.4): set `site.title` before publishing them.
- **Still to do:** `serve` (the local API behind Generate/PDF/Settings), resumable book runs, ingestion, and the §9.2
  items 6–7.

---

## 14. Build plan, step 7: serve (Opus 5.5, 2026-11-25)

### 14.1 Design

The web app calls a local API for Generate, Export PDF and Settings. Today that is concept-book-base's FastAPI backend
(`api/`, about 700 lines), which shells out to `spl3 run build_concept_book.spl`. `bgr serve` replaces it while keeping
the **same endpoints and shapes**, so `web/` is unchanged:

| Endpoint | book-graph |
|---|---|
| `GET /api/generate` (SSE: `started`, `log`, `done`, `gen_error`) | `generate_chapter` (the recipe) in-process. Recipe events become log lines: the teaching order, one line per section ("budget: generated -> concept_budget.html"), the model calls, the book page. A failure is always a `gen_error` event, never a dropped stream. A second request for the same chapter variant is refused while one runs. If the browser leaves, generation still finishes and caches. |
| `GET /api/pdf` | concept-book-base's `html2pdf.js` (copied as `html2pdf.mjs`), run next to the shared `node_modules` (Playwright). The PDF goes into the library chapter's `output/<variant>/pdf/`, and the catalog now lists `pdfs` from disk. |
| `GET`/`PUT /api/settings`, `/api/settings/ollama-models` | the same fields. The Settings page's `google` adapter maps to dd-llm's `gemini` (`GEMINI_API_KEY`). `spl_max_llm_calls` caps generation; `spl_while_max_iter` is kept for the form, but GraphLang's loops are bounded by the graph. |
| `GET /api/domains`, `/api/domains/<id>/status` | the same, from the live catalog. |

- **One process, one origin.** The built app is served at the site's base path, and `<base>domains/` is served **live
  from the library**. `catalog.json` is recomputed per request, and pages are read from the chapter folders, so a page
  generated a moment ago is there on the next request. The old setup copied files and patched `catalog.json` after each
  run.
- **The standard library, not FastAPI.** `ThreadingHTTPServer`, plus an SSE writer fed from a queue. That adds no
  dependencies (fastapi, uvicorn, sse-starlette, pydantic-settings, python-dotenv) for six small endpoints, and the
  request checks are explicit.
- **Generation model.** A model folder must be one of the book's models, or the Settings LLM's folder. Anything else is a
  `gen_error` naming both.

### 14.2 Security: kept, and tightened (plan §5: "do not relax")

- **Kept:**
  - it binds `127.0.0.1` only, with no `--host` option;
  - settings, API keys included, live in memory only;
  - a key is never sent back, only the `*_api_key_set` flags (a key already exported in the environment counts as set,
    as before);
  - every query value that names a path must be a safe segment.
- **Tightened:**
  - the `Host` header must be this server, so DNS rebinding gets a 421;
  - `/api` requests must be same-origin, judged by `Origin` and `Sec-Fetch-Site`. The old API relied on CORS, which
    stops another site from *reading* a response but not from *sending* the request. Since `GET /api/generate` spends
    model calls, a crafted `<img>` or `EventSource` on any open website could start a paid generation. Now it gets a 403;
  - `PUT` needs `Content-Type: application/json`;
  - every file served is resolved and checked to be inside its root;
  - keys are set in this process only. Recipe SOLVE steps still see only `PATH`/`PYTHONUTF8`, so a key never reaches a
    step.

### 14.3 Verified

- **`tests/test_serve.py`**: 9 tests over real HTTP on 127.0.0.1, with the scripted model. They cover:
  - the live site and its domains;
  - path traversal attempts, which get 404;
  - generation streamed as SSE, with its pages then appearing live, and a cache hit on the second run;
  - error events for an unknown chapter, model, target or level;
  - cross-site and foreign-`Origin` requests refused (and nothing ran);
  - a wrong `Host` refused;
  - Settings: keys never echoed, set and cleared in the environment, and the `google:` mapping (generating with the
    Settings LLM's folder);
  - the domains API, and the PDF "Generate it first" case.
- **In Chromium** (opt-in, `BOOKGRAPH_WEB_TESTS=1`, `tests/web/serve_smoke.mjs`): the built app against `serve`.
  - Selecting a node and clicking **Generate** streams the log to "✓ Done".
  - The new page appears in the content panel.
  - **Export PDF** produces `output/core.en/sonnet/pdf/concept_budget.pdf`, served as `application/pdf` (`%PDF-`).
- **`bgr serve` on a migrated cb-meta-health**, without generating: 9 chapters and 856 concept pages served live;
  listening on `127.0.0.1:8765` only; a wrong `Host` gets 421.
- `pytest`: 75 passed, plus 2 opt-in. The opt-in browser tests pass as well (16 in `test_build.py` and `test_serve.py`).

### 14.4 Still open

- **Resumable book runs** (9.2-5): neither `bgr generate` nor `serve` exposes checkpoints. A failed run restarts, mostly
  from the cache.
- **Ingestion and extraction** from PDFs (concept-book-press, plan Phase 4).
- **The §9.2 items 6–7:** replay checks and `verify_section`, and the extra `validate` checks.
- **Development of `web/` itself.** `serve` uses the built bundle, so changing `web/` needs a restart. `vite dev` with
  its `/api` proxy pointed at `serve` does **not** work as is: the proxy forwards the dev server's `Origin` and `Host`
  (localhost:5173), which `serve`'s checks refuse. Supporting it needs an explicit opt-in, such as
  `--dev-origin http://localhost:5173`. Not done yet.

---

## 15. Build plan, step 8: resumable book runs (Opus 5.5, 2026-11-25)

### 15.1 What GraphLang's checkpoints can and cannot do here

The plan expected resumability "for free" from GraphLang's `checkpoint`/`resume`. GraphLang's guide is explicit, though:
**"A LOOP or BATCH counts as one step, so a failure inside one re-runs that node."** `generate_chapter` is essentially one
LOOP over the sections, so a checkpoint cannot resume mid-chapter.

The section cache already does what is needed. `store` caches each section as soon as it is written, so re-running a
failed chapter pays only for the sections it had not reached. **Measured:** a model that died after 3 of 6 calls, then a
re-run, cost 3 calls, not 6; the manifest showed `cache` for the finished sections and `generated` for the rest. So
checkpoints are not used, and the resumable unit is a book run.

### 15.2 What was added

- **A run ledger** (`runs.py`), `<book>/.bg_runs/<run id>.json`. Every chapter × level × language × model variant is
  listed with its status (pending, running, done, failed, interrupted), its model calls and its error. The ledger is
  written atomically after each variant.
  - `bgr generate … --resume last|<id>` runs only what is not done, with the run's own options. Selection options are
    refused with `--resume`; only `--budget` is allowed, to raise a spent budget.
  - `bgr runs TARGET` lists a book's runs.
- **`--budget N`** caps the model calls of the whole run, across resumes. Each variant gets `min(--max-llm-calls, what
  is left)`.
- **The run stops after 2 failed variants in a row.** The model is then likely down or rate-limited, and pressing on would
  only burn calls and time. The rest stays `pending`.
- **Ctrl-C** marks the running variant `interrupted`, saves the ledger and the catalog, prints the `--resume` command and
  exits with 130.
- **Retries in the recipe.** `write`, `refine` and `p_write` have `phases: {exec: {retry: {max: 2, wait_s: 15, on:
  [transient]}}}`, GraphLang's own lifecycle: an adapter or OS error is retried, and a configuration error (`ValueError`)
  is not. This replaces press's "rate_limited → retry".
- **A `--skip-cache` that survives a resume.** It now means "ignore cache entries written before this run started"
  (`fresh_after`, a new recipe input checked in `cache_get`; the legacy cache is skipped too). A resumed `--skip-cache`
  run therefore reuses the sections *it* already regenerated, and still ignores the older ones. A plain skip would have
  paid for them twice.
- **Fix: a failed variant now reports the model calls it spent**, read from `RecipeError.summary`. It used to report 0.

### 15.3 Verified

- **`tests/test_runs.py`** (6 tests):
  - a run that fails part-way resumes and pays only for the unfinished sections (6 − 3);
  - done variants are skipped, and two failures in a row stop the run with the last variant pending (`done, failed,
    failed, pending`), after which a resume runs exactly zh, fr and de;
  - the budget stops the run, a resume on the same budget makes no progress, and raising it finishes the run;
  - `--skip-cache` across a resume reuses this run's 2 sections and redoes the 4 older ones;
  - a transient error (`RuntimeError` "429") is retried by the recipe, so the run succeeds with one extra call;
  - the CLI: `generate`, `runs`, `--resume` with other options refused, an unknown run, and a done run.
- **A real Ctrl-C:** SIGINT to `bgr generate --llm mock` on a 4-language book gave exit 130, the resume hint, and the
  ledger `done, done, interrupted, pending`. `--resume last` finished the other two and the run ended `done 4/4`.
- `pytest`: 81 passed, plus 2 opt-in, in about 3 minutes; `graf validate` passes.

### 15.4 Notes

- **Failed attempts count.** GraphLang's meter counts a failed attempt as a model call (a failed request may still be
  billed), and so do the ledger and the budget.
- **Calls lost on Ctrl-C.** The model calls an *interrupted* variant made before Ctrl-C are not recorded, because the
  interruption arrives before GraphLang returns its summary. In the test above the ledger said 15 calls where about 16
  were made. This only matters for `--budget` accuracy after a Ctrl-C.
- **The retry wait is fixed** at 15 s, with no backoff, in the recipe. A longer outage ends with the stop-after-2 rule
  and a later `--resume`.
- **Still open:** ingestion and extraction (plan Phase 4), replay checks and `verify_section`, and the extra `validate`
  checks (§9.2 items 6–7).

---

## 16. Build plan, step 9: `verify_section` and `validate` (Opus 5.5, 2026-11-25)

### 16.1 `verify_section`: nothing to port

The SPL loop runs `verify_section(@section, @domain_yaml)` after the primitive-budget check, and refines on a failure. I
read the code behind it:

- `tools.verify_section` calls `graph_lib.verify_content(section, data)`, which **only checks that sympy can be imported**.
  The claim check itself is `# TODO: parse claims from section and recompute per-domain`, and the function returns
  `"pass"`.
- The exact verifiers in `graph_lib.py` (`verify_right_triangle`, `verify_momentum_conservation`,
  `verify_balanced_equation`, …) are **never called** by the concept-book pipeline.
- The 308 nodes in the 260 graphs that declare `verifier:` (sympy, structural, lean|sympy, …) never reach a check.

So in the SPL workflow this step always passed and never caused a refinement, and porting it would change nothing.
CLAUDE.md now says so. A real claim check (for example, re-computing worked examples with sympy) would be *new*
behaviour that costs refinement calls, so it is a product decision, not a port.

### 16.2 `validate`: checks chosen by what they find in the real graphs

The plan lists "acyclic, reducible, connected, tiers". I measured each candidate on the 260 graphs before adding it:

| Check | Finds | Decision |
|---|---|---|
| the chapter's capstone is a node of its graph | **3** chapters, all in cb-world-powers: `200years_7powers_ch06` (`china_1945_japan_s_surrender`), `ch12` (`russia_2024_navalny_s_death_putin_s`), `ch14` (`china_2025_deepseek_china_s_ai_competitiveness`) | **error.** Generating these chapters fails today; their capstone ids look truncated. Fix them in the data. |
| the capstone is an application | 18 | **warning:** that book gets no payoff |
| `tier` rises along every edge | 19 graphs, 31 edges (e.g. `black_height_property` (tier 1) → `red_black_tree` (tier 1)) | **warning** |
| every node is needed by the capstone | 235 graphs, 5,366 nodes | not added: chapters normally have several applications |
| the graph is in one piece | 95 graphs | not added: common, and not wrong |

- `bgr validate` prints warnings under each chapter and exits 0. `--strict` makes them fail, and `--format json` adds a
  `warnings` list.
- New: `ChapterGraph.check_target()` and `warnings()`.
- Tests: `tests/test_validate.py`, 4 tests.

---

## 17. Build plan, step 10: Phase 4, part 1: cross-chapter concept reuse (Opus 5.5, 2026-11-25)

### 17.1 What press does, and where

Phase 4 asks to "keep the cross-chapter concept registry … as deterministic steps". In concept-book-press it acts at
**generate** time, not extraction. `pipeline/publish/registry.py` collects every node id of the earlier chapters (first
chapter wins, plain id equality). For a node the current chapter re-declares, it appends a note to the node's `defines`
text: "Already introduced in Chapter N as: '…' — treat as established prerequisite knowledge here; give a brief recap
rather than a full re-derivation…". The LLM then recaps instead of re-deriving. book-graph's generation had no such step.

### 17.2 What was added

- **`registry.py`** builds the same registry over chapters in book.yaml order.
  - "Chapter N" is the number in the chapter id (`ch03`, `calculus_ch03` → 3), else the chapter's position.
  - `recap_note` is press's text **word for word**.
  - `ChapterGraph.context(node, note)` places the note where press's augmented graph put it: after `defines`, before the
    diagram hint.
- **The builder** passes the registry to the recipe (new input `earlier`). `round` and `payoff_round` use the noted
  context in the prompt and in this library's cache key.
- **The legacy (spl3) lookup keeps the plain context,** because the SPL apps wrote their sections without the note. So a
  migrated book's existing sections are still reused.
- **On by default,** as in press's publish runs. A book can opt out with `recap_earlier_chapters: false`.

### 17.3 Verified

- `tests/test_registry.py` (4 tests):
  - the registry rule (first chapter wins; nothing for chapter 1);
  - the note's text and placement;
  - **for every node, our context is byte-identical to what press's own `augment_graph_for_generation` gives** (that test
    skips when concept-book-press is not checked out);
  - generation sends the note only for the repeated node; the opt-out removes it, and only that node's section is
    regenerated, because only its key changed.
- **A real migrated chapter.** cb-meta-health `meta_health_ch03` repeats 11 concepts from earlier chapters (`dantian`,
  `generating_cycle_xiangsheng`, …). With the registry on, it generated with **0 model calls**: all 24 sections came from
  the legacy cache.
- **A hypothesis ruled out.** I first suspected that the 4 cb-meta-health legacy entries that "miss" (§9.5) were
  press-annotated sections. They are not: they match neither context. They are nodes whose definitions were edited
  after generation, so a miss is correct.
- `pytest`: 89 passed, plus 2 opt-in.

### 17.4 Next in Phase 4

- **`extract`** (chunks → graph.yaml) as a recipe: press's two passes, its YAML repair, a deterministic normalization
  (a concept with no prerequisites becomes a primitive, which press documents as a manual fix; tiers computed from the
  edges), and a validate-then-repair loop.
- **`ingest`** (OpenStax HTML and PDF → chunks.yaml).

---

## 18. Build plan, step 11: Phase 4, part 2: `extract` (Opus 5.5, 2026-11-25)

### 18.1 Design

`bgr extract TARGET -c CHAPTER` turns a chapter's `chunks.yaml` (from `ingest`; the same format press writes) into its
`graph.yaml`, as the recipe `extract_graph`:

- **prepare.** Read the chunks and format them with press's own `format_chunks_for_prompt`. Check where the graph may be
  written (`write_ok`); a GUARD, `policies/extract.cedar`, decides.
- **pass1 and concepts.** pass1 is press's concept prompt, verbatim, except that the subject is no longer fixed. Press's
  prompts said "a **physics** textbook" for every book, biology and calculus included; it is now "the <book title>
  textbook". The concepts step parses the answer (fences stripped, the YAML repair). An unreadable answer ends at the
  `unreadable` exit.
- **pass2 and check.** pass2 is press's prerequisites prompt. The check step normalizes the answer deterministically, then
  validates it with book-graph's own checks. The normalization:
  - a concept with no prerequisite becomes a primitive (press only documents this as a manual fix);
  - a primitive with prerequisites becomes a concept;
  - dependencies on unknown ids, or on the node itself, are dropped;
  - **pass 1's labels are kept** (all 5,749 nodes of press's graphs have none, because pass 2 drops them);
  - tiers are computed from the edges: primitives 0, every other node 1 + its highest prerequisite.
- **repair.** Only when check finds problems: one model call that lists the problems and includes the graph, then check
  again. A graph still invalid is kept as `graph.draft.yaml`, and the run ends at the `invalid` exit.
- **write** (risky): `graph.yaml` in press's readable style (block literals for `defines`), plus `concept_sources.yaml`
  (concept → sections).
- **Retries.** The three model calls retry transient errors. GraphLang counts 3 calls per run. An existing `graph.yaml`
  is never replaced without `--force`.

### 18.2 Two bugs in press's YAML repair, both fixed

I checked them against press's own functions:

1. **A bare colon got through.** `defines: Something measured: a length, a time.` is exactly the case the repair exists
   for. In isolation the value parses as a *mapping*, so press judged it valid and left it, and the document then failed:
   press's `_repair_yaml` plus `yaml.safe_load` raises "mapping values are not allowed here". Fix: the value must parse as
   a *scalar*.
2. **Valid YAML got broken.** The repair works line by line. PyYAML's dumper wraps a long quoted string onto the next
   line, so the first line looks broken, and the repair wrapped it in a second pair of quotes. This happened to **31 of
   press's 190 extracted graphs**: they parse as they are, but not after the repair. Fixes: parse the document as it is
   first, and repair only if that fails; and leave a quoted value that continues onto the next line alone.

### 18.3 Verified

- `tests/test_extract.py` (7 tests, scripted model):
  - extraction with every normalization rule (a colon in `defines`, a dependency-less concept, an unknown dependency,
    wrong tiers, labels kept, `concept_sources.yaml`), and the graph is then usable by `generate`;
  - a cycle fixed by the repair call (3 calls);
  - still invalid: the draft is kept and nothing is written as `graph.yaml`;
  - an unreadable pass 1 stops after 1 call;
  - an existing graph is not replaced without `--force`;
  - normalization in both directions, the two repair fixes, and the CLI.
- **On real model output: press's 190 extracted graphs, read as pass-2 answers.** All **190 come through `check` valid**.
  Before the two fixes, 31 failed because of the repair. Normalization changed tiers in 18 graphs and moved a
  dependency-less concept to the primitives in 3.
- **Not run:** a real extraction with a real model, which costs about 3 calls per chapter, pass 1 up to about 170k
  characters of text. It needs a run on one chapter with your model before it is trusted on a book.
- `pytest`: 96 passed, plus 2 opt-in.

### 18.4 Next

`ingest`: OpenStax HTML and PDF → `chunks.yaml`, press's `pipeline/ingest/`, which needs requests, BeautifulSoup and
PyMuPDF.

---

## 19. Build plan, step 12: Phase 4, part 3: `ingest` (Opus 5.5, 2026-11-25)

### 19.1 Scope

concept-book-press has two ingesters: PDF (`pipeline/ingest/pdf.py`) and OpenStax HTML (`openstax.py`, which fetches
openstax.org pages). Its publish pipeline uses the PDF one (`run_graph_stage` passes `--source pdf`), and OpenStax books
download as PDFs. So **the PDF ingester is ported and the HTML one is not.**

### 19.2 What was added

- **`ingest.py`:** press's `pdf.py`, copied programmatically. The only change is that its `print` progress goes through
  a `_log` hook. It does what press did:
  - chapters from the PDF's level-1 bookmarks ("Chapter N", or by position for books without that prefix, skipping
    front and back matter);
  - sections from the level-2 bookmarks, skipping Glossary, Summary and the like;
  - one chunk per section, with page numbers, "Chapter N" headers and "Access for free" footers removed;
  - an attribution (OpenStax CC BY 4.0 by default, or `--attribution`).
- **`bgr ingest TARGET --pdf FILE --chapter N [--id ID] [--attribution] [--force]`** writes
  `<book>/chapters/<id>/chunks.yaml`, and adds the chapter to book.yaml (title from the PDF). `--list` shows the PDF's
  chapters. The book.yaml edit:
  - appends only when `chapters:` is the file's last block, as `new` and `migrate` write it, keeping the rest of the file
    and its comments untouched;
  - checks that the result still loads, and otherwise prints the line to add;
  - never overwrites an existing `chunks.yaml` without `--force`.
- **The license.** PyMuPDF is **AGPL-3.0**, and book-graph is Apache-2.0. As in press, it is an optional extra
  (`pip install "book-graph[ingest]"`), imported only by `bgr ingest`, which explains how to install it when it is
  missing. I installed it (2.1) into the `graf` environment to test; `pip uninstall pymupdf` reverses that. **Whether an
  AGPL extra is acceptable for the project is your call.** pypdf (BSD) is the alternative, but its text differs, so the
  chunks, and hence the extraction prompts, would no longer match press's.

### 19.3 Verified

- **Against press's own output.** Our port run on press's two source PDFs, compared with every `chunks.yaml` press saved
  from them: **55 chapters** (21 chemistry-2e, 34 college-physics-2e). The chapter numbers and titles, section ids, page
  ranges, attribution and metadata are identical, and the text is identical **except for whitespace**. PyMuPDF 2.1
  inserts some spaces that the 1.x press used in June did not, which is a library difference and not a port difference.
- **End to end on a real PDF.** `bgr new`, then `bgr ingest --list` (21 chapters), then `bgr ingest --chapter 3` (6
  sections, 81k characters, chapter appended to book.yaml). `validate` then correctly reports the chapter as having no
  graph yet, and `bgr extract` with GraphLang's offline mock model stops cleanly at `unreadable` after 1 call.
- `tests/test_ingest.py` (4 tests, skipped without PyMuPDF):
  - a PDF built in the test, with front matter, a skipped Glossary, a page number and an OpenStax footer;
  - the CLI adding a chapter, refusing to overwrite, and recognizing a chapter already listed;
  - `add_chapter` refusing when `chapters:` is not last;
  - parity with press on college-physics-2e ch1, whitespace aside (skipped when press is not checked out).
- `pytest`: 100 passed, plus 2 opt-in.

### 19.4 Where Phase 4 stands

- **Done:** PDF → `chunks.yaml` (`ingest`), `chunks.yaml` → `graph.yaml` (`extract`), and cross-chapter recaps at
  generation (`registry`).
- **Not done:**
  - the OpenStax-HTML ingester (by choice; see 19.1);
  - press's `level_map` and its SQLite stage tracker, which resumable runs (§15) replace;
  - **a real-model `extract`**. Everything was tested with scripted models, and on press's 190 real extracted graphs as
    pass-2 answers, but the two prompts have not been run here against a live model. That costs about 3 calls per
    chapter (pass 1 up to about 170k characters), so try one chapter before a book.
- **With this, every command in the plan's §2.5 exists except `run`** (the whole chain in one command). Today it is
  `ingest` → `extract` → `validate` → `generate` → `build` → `publish`.

---

## 20. The asynchronous pipeline, with manifests and review at every step (Opus 5.5, 2026-11-25)

### 20.1 What was asked, and the decisions made

The request: let each step write a `STEP.out.yaml` that proves it completed (OK or NOT_OK) and triggers the next step,
so the pipeline can run asynchronously, resume from the step that failed, and support human review. Explicitly **no
`run` command**. The decisions taken with WEN:

- **Trigger: a dispatcher, `bgr next`.** No step knows about the next one.
- **Numbered steps:** `1-ingest 2-extract 3-validate 4-generate 5-build 6-publish`.
- **Two entry paths.** Path B extracts the graph from content. Path A starts from a graph authored by an expert, a
  teacher or other means.
- **Human review at every step.**

### 20.2 Design (`pipeline.py`, `cli.py`)

- **Paths.** A chapter with `source: {pdf: FILE, chapter: N[, attribution]}` in book.yaml is on path B
  (1 → 2 → 3 → 4); any other chapter is on path A (3 → 4). `5-build` waits for every chapter's `4-generate`, and
  `6-publish` waits for `5-build`.
- **Manifests.** `<book>/pipeline/<chapter>/<step>.out.yaml`, or `<book>/pipeline/<step>.out.yaml` for 5 and 6, written
  atomically. Each holds:
  - step, chapter, run id, status (OK, NOT_OK, or RUNNING with a pid), started and finished, summary, error, details;
  - **inputs:** fingerprints of what the step read (file hashes, a PDF by size and mtime, the config it used, the run id
    of each step it builds on);
  - **review:** pending, approved or rejected, with by, at and note.

  A failing step still writes a NOT_OK manifest: an exception becomes the error.
- **Readiness.** `bgr next` starts a step when the step before it is OK, **approved and current**, and its own manifest
  is missing, stale (inputs changed), rejected, or marked for retry.
  - "Current" was a design fix found by a test. Without it, editing a graph after its validation left the old approval
    in force, so generation, and even the build, would have run on a graph nobody had reviewed. Now an approval counts
    only while the step's inputs are unchanged, and a stale step blocks everything after it.
- **Asynchronous.** `bgr next` launches each ready step as a detached process (`bgr pipeline-step`, internal), logging to
  `<book>/pipeline/logs/`, and exits.
  - `--parallel N` (default 2) caps the steps running at once, `--watch SECONDS` keeps dispatching, `--foreground` runs
    them in-process, and `--dry-run` lists them.
  - The dispatcher writes a RUNNING placeholder (with the pid, and the previous manifest kept inside it) so a second
    dispatch cannot start the same step twice. A RUNNING manifest whose process is gone becomes NOT_OK.
- **Resume.** A NOT_OK step is not rerun on its own. Fixing its input (the fingerprint then differs) or `bgr retry` makes
  it ready again. A failed `4-generate` resumes its run ledger (§15), so what it finished is not paid for again (tested).
- **Review.** Every step waits by default.
  - `bgr approve STEP -c CH|all -m NOTE` approves an OK run; NOT_OK and RUNNING runs cannot be approved.
  - `bgr reject` runs the step again: `2-extract` re-extracts, and `4-generate` regenerates with skip-cache.
  - `bgr status` shows the grid of chapters × steps, what is ready and why the rest waits.
  - `pipeline: {auto_approve: [steps]}` in book.yaml lets chosen steps through (empty unless set).
  - The approval of `5-build` is publish's confirmation, because async mode has no terminal for the prompt.
- **Steps reuse the existing commands:** `ingest_chapter`, `extract_chapter`, the `validate` checks, `generate_book`
  for one chapter, `build_site`, `publish_site`.
  - On a first run, `2-extract` adopts a `graph.yaml` that already exists (for review) instead of overwriting it.
  - The direct commands (`bgr extract`, …) are unchanged and write no manifests. The pipeline sees their effects through
    the input fingerprints.

### 20.3 Verified

- `tests/test_pipeline.py` (7 tests):
  - path A end to end, waiting for review at every step (build and publish stubbed);
  - a changed input reruns the step and blocks what follows;
  - NOT_OK waits for a fix or a retry, and cannot be approved;
  - a failed generate resumes its own run;
  - reject reruns, and `auto_approve` lets a step through;
  - path B: ingest from a generated PDF, then extract with a scripted model, with run ids chained through the inputs;
  - **a real background dispatch** through the CLI (a detached process writes the manifest), plus `status`, `approve`,
    and usage errors.
- **On a migrated cb-meta-health (path A, 9 chapters):**
  - `bgr next --parallel 2` ran the 9 validations as background processes in 6 dispatch rounds (7 s): 9 OK;
  - `bgr status` showed them awaiting review;
  - `bgr approve … 3-validate -c all -m …` recorded the approvals, after which `bgr next --dry-run` listed `4-generate`
    for each chapter.

  I stopped there on purpose: 4 of that book's sections are not in the legacy cache, so generating would spend model
  calls.
- `pytest`: 107 passed, plus 2 opt-in.

### 20.4 Notes

- **No `run` command,** by request. Steps stay independent, and `bgr next` only starts what the manifests say is ready.
- **A rejection carries a note,** kept in the manifest, but the note does not yet reach the model. A rejected
  `2-extract` simply extracts again (another sample). Feeding the reviewer's note into the repair or refinement prompt
  would be the next improvement.
- **Generation is per chapter.** `4-generate` covers all of a chapter's levels, languages and models in one run, so a
  review approves a chapter's pages as a whole.
