# Verbatim Maintainer Quotes

Real review comments, organized by check ID. Use these when an author pushes back on a finding and you need to show "this is what oumi maintainers actually say, not just my opinion." Each quote includes PR number and reviewer.

Reviewers in this set: `wizeng23`, `oelachqar`, `kaisopos`, `nikg7`, `taenin`, `jgreer013`, `penfever`, `shanghongsim`. Together they author ~90% of substantive review feedback.

Historical note: these quotes are verbatim snapshots from older PRs. If a quote references an exception or module name that no longer exists in the current tree, keep the *principle* but map the concrete suggestion to the repo's current code.

## C2 — Docstrings

- **PR142, wizeng23:** *"```suggestion         \"\"\"Gets length of underlying dataset.\"\"\" ``` FYI, we've aligned on using descriptive style verbs instead of imperative in our codebase. Ditto for Add and Iterate further below"*
- **PR1484, taenin:** *"Please add a docstring comment explaining this class a bit more. It'd be great to understand what values we should expect in task_result and backend_config as the names are pretty opaque to me right now"*
- **PR1539, taenin:** *"Needs a proper docstring"*
- **PR1523, nikg7:** *"move 404 warning to class docstring"*
- **PR184, nikg7:** *"We could add docstring comment that these two params shouldn't be set at the same time."*
- **PR1484, taenin:** *"It would be great if this docstring could serve as more in-depth documentation for how our users can leverage evaluation. Also, I think the word \"Oumi\" in the description can be removed."*

## C3 — Logging instead of warn/print

- **PR142, nikg7:** *"warn() leads to \"deprecated method\" warning. Consider using \"logger.warning()\""*
- **PR151, nikg7:** *"how does \"warning.warn()\" interact with LeMa logger ? Can we use logger.warning() instead, or it's some convention specifically for Deprecations ?"*
- **PR1484, taenin:** *"Definitely add a logger.warning(...) here letting the user know that we're choosing a new output directory, and why."*

## C4 — Exception taxonomy

- **PR2319, oelachqar:** *"To avoid having too many exceptions we can probably remove `OumiConfigFileNotFoundError` and just use `OumiConfigError`"*
- **PR2319, oelachqar:** *"I don't think this is a config error -- saving could fail for many reasons. We can check if the parent forlder more explicitely and raise the error then"*
- **PR2325, oelachqar:** *"What's the difference between OumiConfigError and OumiConfigValueError? Should we just use one?"*
- **PR459, nikg7:** *"consider checking error messages as well (`ValueError` is very broad)"*

## C5 — Magic literals

- **PR1455, wizeng23:** *"Could you make 1234 a global constant? It's possible we may want to add this as a config param later, and it'll be more visible as a constant."*
- **PR1455, wizeng23:** *"Do you think users may want to toggle this? If so, consider making it an optional argument in the function, or making it a config value"*
- **PR1886, wizeng23:** *"What other value can this take besides \"auto\" (given it's a string field)? If it's not meant to be configurable by the user, could we remove these fields and just add a comment in this class that these fields are auto-set?"*

## C6 — Types and dataclasses over dict

- **PR1484, taenin:** *"Can you add a return type to this method? Perhaps `Union[LMHarnessTaskParams, AlpacaEvalTaskParams, CustomTaskParams]`"*
- **PR1951, wizeng23:** *"Add type for log_stream"*
- **PR2392, wizeng23:** *"Is it possible to have Tool calls be a dataclass instead of dict? If we expect certain keys (id, type, etc.), it's better to have these codified instead of having arbitrary keys."*
- **PR2392, jgreer013:** *"If this var is strictly a JSON Schema object, we should have the type match that instead of just a generic dict"*
- **PR151, nikg7:** *"Let's mark all abstract methods with `@abstractmethod` from abc ?"*
- **PR151, nikg7:** *"BaseModel is also defined in LeMA codebase. Would it be cleaner to use the fully-qualified name \"pydantic.BaseModel\" to reduce ambiguity?"*

## C7 — Invert if / early-return

- **PR1484, wizeng23:** *"A small tip to improve readability: To reduce the overall amount of indentation in the code and make it more readable, you can invert the if case to have the smaller code block first."*
- **PR1484, wizeng23:** *"ditto, but an even better example here, as there's 50 indented lines here in the if block"*
- **PR142, taenin:** *"This IF block will alway be true based on lines 102 - 105, correct? Consider removing the IF statement."*

## C8 — Helper extraction

- **PR2369, jgreer013** (×2 separate inline comments): *"extract this to its own method"*
- **PR2392, jgreer013:** *"If a single line of code needs a comment this long, it's probably worth it to move it out into its own method."*
- **PR864, nikg7:** *"Can we move all these new `Batch*` helper classes into a separate file to keep `RemoteInferenceEngine` less cluttered?"*
- **PR1455, wizeng23:** *"Move this line outside the for loop to the beginning of the fn?"*
- **PR1886, wizeng23:** *"Could we have the implementation of this test be in line with our other tests?"*

## C1 — Personal-fork references

- **PR1523, nikg7:** *"the config shouldn't be using your repo: `https://github.com/jrwana/oumi.git`"*
- **PR1539, taenin:** *"We may consider starting to prefix these scripts with `oumi://` so they can use this example without having the github repo downloaded locally."*

## C9 — Dead / commented-out code

- **PR1523, nikg7:** *"why this line is commented out? If supported by Lambda let's enable it. Otherwise, let's just remove it"*
- **PR1920, wizeng23:** *"Can delete this line, it's actually not used for vLLM inference"*
- **PR1951, wizeng23:** *"Do we need this field if it's unused and has the same value as stdout?"*

## C10 — Tiny dataset slices in examples

- **PR1523, nikg7:** *"`[10:20]` is too little - just 10 examples. Can we drop `[10:20]`?"*

## C11 — Tokenizer / chat templates

- **PR1920, wizeng23:** *"As long as we don't set model_params.chat_template, don't register anything in the internal config, it'll use the model's built-in chat template if it has one."*
- **PR2369, lefft:** *"Has this been tested with gpt-oss models? They use a non-standard system for marking boundaries within responses"*
- **PR2369, jgreer013:** *"This description scares me, I wonder if we could have a better workaround or a louder error"*

## C12 — HF code copying / Apache 2.0 attribution

- **PR142, taenin:** *"Be careful with copying too much HF code here. If we're blatantly copying and pasting we may need to adopt their Apache 2.0 license for these files."*

## C13 — Test discipline

- **PR1455, taenin:** *"Is there a reason you're mocking in an integration test? This looks more like something you'd use in a unit test to me."*
- **PR1455, taenin:** *"Most methods that are imported from `lm_eval` should be mocked out via fixtures in your unit tests."*
- **PR1455, taenin:** *"Are there any failure cases / edge cases we need to consider? This test looks like it cover the happy path."*
- **PR1455, taenin:** *"If multiple tests need these it's likely better to make them a shared fixture."*
- **PR1539, taenin:** *"Even though each test is only one line, I'd recommend breaking them up into multiple tests. This way your test name can be descriptive…"*
- **PR1886, wizeng23:** *"Could you use pytest.raises for this instead?"*
- **PR1886, wizeng23:** *"IMO if this is just one test, it doesn't need to be in its own file. Consider merging the two test files into `test_ds_params.py` to be in line with other param tests"*

## C14 — Concept rename / docs sweep

- **PR1484, wizeng23:** *"If you haven't, could you do a quick ctrl+f throughout the repo for any other mentions of \"platform\", \"evaluation platform\", \"evaluation_platform\", etc.?"*

## C15 — Mutating an input arg

- **PR1484, taenin:** *"The fact that we're mutating one of the input arguments is a bit counterintuitive to me here. I'd prefer if this was just a fruitful function with no side-effects."*

## C16 — Naming

- **PR142, oelachqar:** *"Maybe this needs a more specific name given the labels are hardcoded? E.g. `PretrainingAsyncTextDataset` ?"*
- **PR142, oelachqar:** *"nit: could you give this a more descriptive name? e.g. `sequence_buffer_size` ?"*
- **PR184, nikg7:** *"nit: how about \"disable_dropout\"? \"Remove\" suggests it removes layers."*
- **PR1886, wizeng23:** *"Thanks! Could you also rename the file to deepspeed_params.py?"*
- **PR1920, wizeng23:** *"nit: Could you rename to 20b_lora_single_gpu_train.yaml?"*
- **PR1484, taenin:** *"Per the description this should be called `get_evaluation_function`"*

## C17 — Actionable error messages / louder warnings

- **PR2369, jgreer013:** *"This description scares me, I wonder if we could have a better workaround or a louder error"*

## Source PRs

The reviews above were drawn from these PRs (use `gh pr view <N> --repo oumi-ai/oumi --comments` to read in full):

- High-volume: #463 (FSDP), #1886 (DeepSpeed), #95 (dataset mixtures), #42 (custom-model registry), #548 (Judge MVP), #899 (MT Bench), #864 (batch inference), #1920 (gpt-oss + vLLM), #78 (next-logit prob), #151 (Dataset base class), #2204 (analyze framework), #1951 (launcher logs), #67 (MMLU eval), #1484 (Evaluation modularization), #142 (async dataset), #1455 (LM-Harness), #184 (disable dropout), #1523 (Pixmo VL), #459 (vision-language MVP), #880 (Alpaca Eval), #1539 (GRPO), #409 (TrainingParams docstrings)
- Recent activity: #2358, #2369, #2392, #2319, #2325, #2293, #2347, #2375, #2376, #2421
