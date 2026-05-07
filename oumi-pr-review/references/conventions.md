# Oumi Repo Conventions Cheat Sheet

Detailed conventions extracted from the top reviewers' historical feedback. Load this when SKILL.md's inline guidance isn't enough — for example, when an author pushes back, when a finding needs a deeper rationale, or when you're unsure whether something is actually a convention vs a one-off opinion.

## Table of Contents
1. [Docstrings](#docstrings)
2. [Logging](#logging)
3. [Exceptions](#exceptions)
4. [Configs](#configs)
5. [Naming](#naming)
6. [Types](#types)
7. [Tests](#tests)
8. [Refactor triggers](#refactor-triggers)
9. [Side effects](#side-effects)
10. [HF / upstream code copying](#hf--upstream-code-copying)
11. [Tokenizer / chat templates](#tokenizer--chat-templates)
12. [CLI args](#cli-args)
13. [Docs sweep](#docs-sweep)

## Docstrings

- Style: **Google**, with **third-person descriptive verbs**.
- Required on every public class, function, and module touched by the diff. Internal helpers can skip if intent is obvious from the name.
- For a class, the docstring should explain *what kind of value the class represents*, what the non-obvious fields mean, and what should not be done with it. Names like `task_result` and `backend_config` are opaque on their own — the docstring has to do the work.
- For a function, the first line summarises in one sentence; subsequent lines describe args, returns, raises if non-trivial.
- Reference: https://google.github.io/styleguide/pyguide.html#383-functions-and-methods
- Imperative-form examples to flag: "Get…", "Add…", "Iterate…", "Return…", "Set…", "Create…", "Build…", "Run…", "Compute…". Rewrite to "Gets…", "Adds…", etc.

## Logging

- Use the project's module logger (`logger = logging.getLogger(__name__)` or oumi's helper).
- `logger.info` for normal informational events, `logger.warning` for non-fatal issues, `logger.error` for failures that don't raise.
- `warnings.warn()` is **wrong** for most runtime user-visible messages — it is usually better as `logger.warning(...)` in oumi.
- Do **not** flag genuine `DeprecationWarning` paths just because they use `warnings.warn(...)`. Public API deprecations and dataset migration shims still use that pattern legitimately.
- `print()` is wrong for library code; CLI entry points may use it but should also feed the logger.
- Warnings should tell the user not just **what** happened but **why** and **what they can do** about it. `taenin`'s example: when picking a different output directory, `logger.warning` should say which directory and why.

## Exceptions

- Prefer the **typed Oumi exception hierarchy**:
  - `OumiConfigError` — invalid configuration encountered at load time.
  - `OumiConfigTypeError` — loaded config is not an instance of the expected class.
  - `OumiConfigParsingError` — wraps OmegaConf parsing/validation failures into a user-facing config error.
  - Deploy-specific: e.g. `FireworksUnsupportedHardwareError`, `DeployInvalidRequestError`.
- Don't add a new `*Error` class unless it adds **caller-visible semantic value**. "Config save failed" is not a config error — it's an I/O / permission problem; check `parent.exists()` explicitly and raise the right thing.
- When asserting on exceptions in tests, also assert on the **message** — bare `pytest.raises(ValueError)` is too broad.

## Configs

- Real configuration goes in **YAML**, not Python defaults.
- Inline numeric or string literals that a user might want to tune → promote to a module-level `UPPER_SNAKE` constant; if user-facing, expose as a config field.
- A config value with only one valid setting (`"auto"`) should usually not be a field at all — make it a code constant or remove it, and add a comment.
- Configs and example notebooks **must reference `oumi-ai/oumi`** or `oumi://`-prefixed paths, never a contributor's fork.
- Recipe configs include task suffixes in the filename: `20b_lora_single_gpu_train.yaml`, not `20b_lora.yaml`.

## Naming

- Concrete dataset classes go in `<dataset_family>_*.py` (e.g., `alpaca_instruct.py`), not lumped into a `base_*` file. Splitting a base class out from a concrete one usually requires a follow-up rename.
- A class that hardcodes labels needs a name that says so: `PretrainingAsyncTextDataset`, not `AsyncTextDataset`.
- Names should encode purpose, not behaviour-of-the-day: `disable_dropout`, not `remove_dropout` (the latter implies layer surgery).
- Match the repo's vocabulary: if oumi calls it an "evaluation function", call it `get_evaluation_function`, not `get_eval_fn` or `make_evaluator`.
- File renames must propagate: `git grep` the old name across **`docs/`, `configs/examples/`, `configs/recipes/`, `configs/projects/`, `tests/`, `notebooks/`, `src/oumi/`** and update every reference.

## Types

- Add a return type to every non-trivial function. `-> None` is fine; missing entirely is not.
- For functions whose return is a known finite set of types, use a `Union[A, B, C]` (or `A | B | C` on 3.10+).
- For "object with known keys", prefer `dataclass` (or `pydantic.BaseModel` if validation/serialization is needed) over `dict[str, Any]`.
- When `BaseModel` is imported in a file that also imports something else named `BaseModel` (HF, lm-eval), use the fully qualified `pydantic.BaseModel`.
- Mark abstract methods with `@abstractmethod` from `abc`. A method that "should be overridden" without `@abstractmethod` is not enforced.
- Type annotations like `log_stream` should not be left untyped just because they're optional plumbing.

## Tests

- Mock heavy 3rd-party deps in unit tests. Specifically called out: `lm_eval`, `vllm`, `anthropic`, `openai`, `transformers` model-loading.
- Use **`pytest.raises`** for exception assertions. `try / except / fail` and `assertRaises` (`unittest`-style) are out of style here.
- Repeated setup → shared `@pytest.fixture`. Three tests with identical four-line setup is a fixture, not three copies.
- One logical assertion per test. Three independent properties = three tests with descriptive names.
- A single test does not justify a new file. Colocate with the existing `test_<thing>.py` for that module/concept.
- Tests should cover **at least one edge or error case** in addition to the happy path: empty input, `None`, malformed config, missing dependency, etc.
- Don't mock in **integration** tests — that's what unit tests are for. Integration tests should hit the real path on real (small) data.
- Test file naming follows `test_<module>.py`; a test for a params dataclass goes in `test_<X>_params.py`.

## Refactor triggers

- A `>25-line if` block — invert the condition / early-return. Prevents ladders of indentation.
- A multi-line comment explaining a single line — extract that line into a named method whose name is the comment.
- A growing pile of helper classes inside one file (especially a large engine like `RemoteInferenceEngine`) — split into a sibling file (`<engine>_helpers.py` or `<engine>/<helper>.py`).
- A `for` loop where the first action does not depend on the loop variable — hoist it outside the loop.
- An `if foo: ... else: pass` — make it `if foo: ...` and drop the else.

## Side effects

- Pure functions preferred. A function that mutates an input arg and also returns the same arg is surprising — prefer a fruitful function that returns a new value.
- If mutation is genuinely necessary (perf, large data structure), say so loudly: in the docstring, in the type signature where possible, and in any review comment.

## HF / upstream code copying

- Copying non-trivial code from HuggingFace `transformers`, `trl`, `vllm`, or any Apache-2.0 project requires:
  - Apache 2.0 license header at the top of the file.
  - Attribution comment naming the source repo, file, and commit/version.
- Even if you "rewrote" it but the structure is recognizably the same, treat as a copy.
- Heuristic: if a reviewer would recognise the function from the upstream repo, attribute it.

## Tokenizer / chat templates

- The default behaviour should be to use the model's **built-in** chat template — don't set `model_params.chat_template` unless you're genuinely overriding.
- New model families (gpt-oss, qwen3, llama-4, etc.) often have non-standard boundary markers; masking and special-token handling must be **tested per family**.
- `pad_token` setup must be deliberate — silently setting it to `eos_token` can corrupt training labels.
- When in doubt, raise a "louder" error than fall through to wrong behaviour: bad template → fail fast with an actionable message.
- Calling the tokenizer with `add_special_tokens=False` is often the right default in custom collators — but verify per call site.

## CLI args

- Naming today is inconsistent (`--input_path` underscore vs Typer's hyphenated default). When adding a new flag, **match the closest existing CLI in the same module**, and surface the inconsistency to the maintainer rather than silently inventing a third style.

## Docs sweep

- A meaningful API or concept rename obligates a `rg`/`grep` across **`docs/`, `configs/examples/`, `configs/recipes/`, `configs/projects/`, `tests/`, `notebooks/`, `src/oumi/`**.
- Mention the sweep in the PR description ("ran `rg -n 'old_name'` across docs/configs/tests/notebooks/src; zero stale references"). Maintainers explicitly look for this — they will run the grep themselves if you didn't.
