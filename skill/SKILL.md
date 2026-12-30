---
name: symtest
description: >-
  This skill should be used when writing functional tests for CLI programs,
  defining acceptance criteria, or using the SymTest framework
  (Python package `symtest-cli`, command `symtest`).
  It covers JSON/YAML test case authoring, multi-step sequence tests,
  numerical golden file comparison (HDF5/CSV/XML), comparator plugin
  development (three-lane architecture: file / data-channel / autonomous),
  parallel execution, and targeted re-runs with --last-failed and --resume.
  Trigger when the task involves creating test configurations for
  command-line tools, writing acceptance specs as structured assertions,
  authoring custom comparator plugins, or running regression tests with
  symtest.
---

# SymTest (symtest-cli)

## Overview

SymTest (`symtest-cli`) is a regression testing framework for numerical and
scientific command-line workflows, also usable as a general-purpose functional
testing framework for command-line programs. It uses a single JSON or YAML
configuration file to describe both the execution workflow and the acceptance
criteria. This skill provides the knowledge needed to author test
configurations and run tests.

**Config DSL (Schema v2, 1.4+)**: each test case is layered — execution
semantics live in `execution` (single-command shorthand or `execution.steps`),
validation semantics in top-level `expected`, scheduling semantics
(`depends_on`, `resources`) in `scheduling`. The pre-1.4 flat layout
(`command`/`args`/`steps`/`depends_on` at case top level) was removed; convert
legacy configs with `symtest migrate`.

## When to Use

- Writing functional/regression tests for CLI programs
- Defining machine-readable acceptance criteria for a feature
- Comparing numerical output files (HDF5, CSV) against golden baselines
- Authoring custom comparator plugins (data-channel extractors, analysis
  comparators) or wiring existing analysis scripts into comparisons
- Setting up parallel test execution or CI integration

## Core Workflows

### Workflow 1: Authoring Test Cases / Acceptance Criteria

1. Identify the program under test: its `execution.command`, `execution.args`,
   and expected outputs.
2. Choose a test mode:
   - **Single command** — one command, one set of assertions. Use
     `assets/templates/test_cases_simple.json` as the starting point.
   - **Step sequence** — ordered steps with fail-fast. Use
     `assets/templates/test_cases_steps.json` when a test requires multiple
     commands in sequence (e.g., preprocess → solve → postprocess). Steps live
     in `execution.steps`.
3. Fill in the `expected` assertions:
   - `return_code` — expected exit code (default 0).
   - `output_contains` — list of strings that must appear in stdout.
   - `output_matches` — regex pattern for stdout.
   - `compare_files` — file comparison assertions (see Workflow 2).
4. Add metadata: `tags` for filtering, `description` for context. Put
   `timeout` for long-running commands and `retry_count` for flaky tests
   inside `execution`; declare `depends_on`/`resources` in `scheduling`.
5. Declare output artifacts with `execution.outputs` (list of paths, also
   supported per-step in sequence mode). The framework deletes these files
   before execution so stale artifacts from previous runs cannot cause
   false passes. See "Declared outputs" in the Decision Guide.
6. Validate the configuration:
   ```bash
   symtest validate test_cases.json
   ```
   Validation and execution share the same preparation checks. Templates and
   heirs may partially override `execution` dictionaries, but the expanded
   case must be complete; supplied `steps` replace the whole list. Use the
   same `--workspace` for validation, execution, and `find`.
7. Run:
   ```bash
   symtest run test_cases.json
   ```

For all available fields and their meanings, consult
`references/field_reference.md`. For complete usage details (setup plugins,
case search via `symtest find`, resource scheduling, etc.), consult
`references/user_manual.md`.

### Workflow 2: Numerical Golden File Testing

For scientific computing (FEM solvers, etc.), file comparison is the primary
acceptance criterion. Use `assets/templates/test_cases_golden_file.json` as a
starting point.

1. Declare `compare_files` in the `expected` block:
   ```json
   "compare_files": [
     {
       "actual": "output.h5",
       "baseline": "baseline/golden.h5",
       "type": "h5",
       "rtol": 1e-5,
       "atol": 1e-8,
       "tables": ["/stress", "/displacement"]
     }
   ]
   ```
2. Choose the comparator `type`: `text`, `json`, `csv`, `xml`, `h5`, `binary`,
   `script`, or `script_extract`. Omit `type` to auto-detect by file
   extension. If the `type` is not one of the above, it refers to a
   **user-defined comparator**. User-defined comparators are loaded from
   `<workspace>/comparators/*_comparator.py`. When troubleshooting a
   custom `type`, check that directory first — verify the plugin file
   exists and its class imports succeed (use `from symtest.file_comparator...`,
   not other package names). To author a new one, see Workflow 3.
3. Set numerical tolerance: `rtol` (relative) and `atol` (absolute).
   Preserve integer values when preparing numeric data, especially IDs above
   2**53: the numeric core supports mixed integer/float sequences and full
   int64/uint64 ranges, but cannot recover precision already lost by converting
   integers into a floating array. Use zero tolerances when exact equality is
   required; reported error magnitudes remain floating-point statistics.
   NaN/Inf values fail the comparison by default (non-finite solver output is
   treated as a failure, and `data_filter` cannot exclude them); set
   `allow_nonfinite: true` only when non-finite baseline values are
   intentional. This must be a boolean, never a quoted string such as
   `"false"`. For the data lane (including `script_extract`), per-channel
   settings override `default_channel`, which overrides the comparator-level
   setting; an explicit `false` overrides an inherited `true`.
4. Use `--error-analysis` to get full statistics (max error, RMSE, etc.) on
   failure.
5. When results intentionally change and new output is correct, update baselines:
   ```bash
   symtest run test_cases.json --update-baseline --yes
   ```
   Always review updated baselines and keep them in version control.

### Workflow 3: Authoring Comparator Plugins

Custom comparators follow a **three-lane architecture** around the root
contract `ComparatorBase.compare(ctx) -> ComparisonResult`. Choose the lane
by verdict ownership:

1. **Data lane** (`ExtractorComparator`) — plain numeric arrays compared with
   rtol/atol. The plugin only EXTRACTS per-channel data
   (`extract(ctx) -> {name: ChannelData}`); the framework owns the verdict
   with per-channel tolerances (`channels` / `default_channel` config keys).
   Start from `assets/templates/my_channel_extractor.py`. For existing
   scripts with zero plugin code, use the built-in `script_extract` type:
   the script prints a JSON channel payload on stdout (protocol and error
   semantics in `assets/templates/extract_channels_script.py`).
2. **Autonomous lane** (extend `ComparatorBase` directly) — custom verdict
   logic (composite thresholds, label parsing, sign/asymptotic checks).
   Implement `compare(ctx)`; populate `identical` / `differences` /
   `error_stats` / `command_output`. Start from
   `assets/templates/my_analysis_comparator.py`.
3. **File lane** (`FileComparator`) — only for comparing two same-kind files
   (the built-in text/json/csv/xml/h5/binary comparators); rarely needed in
   workspaces.

Hard rules for all lanes:

- **Strict configuration**: declare constructor parameters explicitly.
  Unknown/misspelled compareSpec keys fail loudly at construction (the error
  names the comparator type and its supported parameters). Free-form config
  is an explicit plugin opt-in (its own `**params` catch-all), never a
  framework default. Put plugin-owned config under the `options` compareSpec
  key to keep the core schema generic.
- **Path ownership**: declare path-like constructor params in the
  `path_params` class attribute; the framework resolves them against the
  workspace BEFORE construction, so constructor state already holds absolute
  paths. NEVER resolve paths against `os.getcwd()` (unreliable under
  parallel/process execution).
- **One source of truth**: comparator configuration lives only in
  constructor-captured state; `CompareContext` carries invocation-level
  context (workspace, actual/baseline, window ranges), never a second copy
  of configuration.
- **Naming**: file `*_comparator.py`, class `*Comparator`; optional
  `comparator_type` class attribute overrides the registered type name;
  abstract base classes are never registered.
- **Result semantics**: data-lane plugins cannot alter pass/fail
  (framework-owned). Plugin metrics ride along via `ChannelData.extra_stats`
  — a SEPARATE namespace that can never overwrite canonical stats
  (`max_abs_error`, `total`, ...). Channel results are rendered exclusively
  from `ComparisonResult.channels`. Custom VERDICT requires the autonomous
  lane; autonomous comparators without file inputs leave
  `file1`/`file2` as `None` (no fake empty strings).

Full details (config examples, JSON protocol, result semantics, report
rendering): `references/user_manual.md` → "Custom File Comparator".

## Decision Guide

### JSON vs YAML config
- Use **JSON** for machine-generated configs or when strict schema matters.
- Use **YAML** for human-authored configs (more readable, supports comments).
- Both are fully equivalent in functionality.

### Single command vs step sequence
- **Single command**: one program invocation, one result to check
  (`execution.command` form).
- **Step sequence** (`execution.steps`): multiple ordered commands, fail-fast.
  Use when output of step N is input to step N+1.
- The two forms are mutually exclusive: declaring both `command`/`args` and
  `steps` in one `execution` block is a configuration error.

### When to use `import` (config splitting)
- When the config grows large (>30 cases) or cases naturally group by module.
- Place sub-files in a `cases/` directory and reference via `{"import": "..."}`.
- Import-level `tags` inject into all imported cases.

### When to use `extends` (config inheritance)
- When multiple cases share the same structure with only minor differences.
- Define an `abstract: true` base case, then `extends` it.
- Use `variables` for parameterization (`{placeholder}` substitution).

### When to use `execution.outputs` (declared artifacts)

- Declare the files the command produces
  (`"outputs": ["result.h5", "logs/solver.log"]`); the framework deletes
  them before the command starts (and before every retry attempt). Only
  files may be declared — directories (and the workspace root) are
  rejected loudly at validation/run time, never deleted recursively.
- Use whenever a case writes output files in the workspace: it prevents
  stale artifacts from a previous run causing false passes when the
  solver crashes or the output path changes.
- Paths resolve against the workspace and must stay inside it (escaping
  paths fail loudly). Missing files are skipped silently; deletion failure
  (e.g. file locked) fails the case with `execution_error`.
- In sequence mode, case-level `outputs` are cleaned once before the first
  executed step; step-level `outputs` right before that step. With
  `--resume`, cleanup is skipped for resumed runs/step artifacts — the
  trust model is preserved.
- Avoid two concurrently running cases declaring the same output path
  unless connected via `depends_on` (`symtest validate` warns).

### When to use `expected_failure` (xfail)
- Use for a known defect that is intentionally not part of the current
  implementation scope—for example, a compatibility issue blocked on an
  external dependency.
- `xfailed` (fails as expected) does not affect the exit code and is not
  selected by `--last-failed`.
- `xpassed` (unexpectedly passes) is treated as a failure and prompts removal
  of the xfail mark.

## Running Tests

### Basic
```bash
symtest run test_cases.json
symtest run test_cases.yaml

# No config file argument: uses run.config_file from the project defaults
# (.symtest/symtest.json), falling back to test_cases.json
symtest run
```

### Project defaults
If a project always runs with the same options, place a
`.symtest/symtest.json` in the workspace. The `run` group stores run
options (`config_file`, `parallel`, `workers`, `execution_mode`,
`history_dir`, `regression_threshold`, `with_deps`, `error_analysis`,
`error_analysis_all`); the `report` group stores default output paths
(`text`, `html`, `junit`). Precedence: **command line > project config >
built-in defaults**; boolean flags support explicit opt-out via
`--no-parallel` / `--no-with-deps` / `--no-error-analysis-all`, and
`--no-config` ignores the file entirely for one run. Unknown keys are
warned about and ignored; a missing or broken config never blocks a run.
Report paths resolve against the `--workspace` directory.

When one workspace needs multiple sets of defaults (e.g., regression vs.
validation), use an explicit defaults file instead:

```bash
# Replaces .symtest/symtest.json entirely for this run (no merging);
# same format. Strict validation: a missing file, broken JSON or unknown
# keys abort the run. Mutually exclusive with --no-config.
symtest run --defaults .symtest/validation.json
```

### Filtering
```bash
# By name (multiple allowed)
symtest run test_cases.json -t case1 -t case2

# By name + auto-include their depends_on dependencies (transitive closure)
symtest run test_cases.json -t case1 --with-deps

# By tag (OR relationship)
symtest run test_cases.json --tag smoke --tag regression

# Name + tag (AND)
symtest run test_cases.json -t case1 --tag fast
```

### Iteration
```bash
# Only re-run last failed cases
symtest run test_cases.json --last-failed

# Resume sequence tests from failed step
symtest run test_cases.json -t long_case --resume
```

### Parallel
```bash
symtest run test_cases.json --parallel --workers 4
symtest run test_cases.json --parallel --execution-mode process
```

On Windows and Linux in thread mode, `--history-dir` or a declared
`min_memory_mb` enables opportunistic memory admission: a task starts only when
the effective memory margin covers its own estimated demand plus a reserve,
available physical memory stays above a low watermark, and, only under potential
peak crowding, the minimum startup interval since the last grant has elapsed.
Active tasks keep no full peak reservations — memory in use shows up in
the system headroom — so occasional overcommit is accepted (zero-OOM not
guaranteed). Admission parameters are `symtest.json` `run` keys
(`memory_margin`, `memory_commit_reserve_mb`, `memory_physical_watermark_mb`,
`memory_default_demand_mb`, `memory_min_start_interval_s`). A launcher and all
descendants in its process group share the command's `timeout`, including
descendants that redirect output and outlive the launcher. Group peaks are
measured per platform and stored per source in history (Windows Job Object
commit peak / Linux per-command cgroup v2 `memory.peak`, which needs cgroup
delegation rights and degrades to measurement-off without them — admission
then runs on manual/default demands).

Cases waiting for admission stay in the scheduler queue, leaving workers free
for later eligible cases whose dependencies are satisfied.

The startup interval applies only while tasks are active and their summed estimated peaks plus the new demand and commit reserve exceed current commit headroom. Ample headroom or an empty active set permits immediate admission. This conservative signal may double-count allocated memory; it triggers spacing, never a hard reservation. With active tasks and unknown demand or headroom, spacing is retained conservatively.

### Output

With memory-aware thread history, cases without a declared memory demand or a
learned platform peak first warm up memory only. Typically run 2 starts timing
history and run 3 uses it for scheduling. Regression warnings need 3 prior passed
timing samples (earliest run 5) and a measured wall/CPU duration of at least 1
second; smaller values (e.g. 0.01s) are filtered out as noise. Explicit memory demands skip memory warm-up;
failed peak collection keeps a case warming up. Windows Job execution adds
optional `cpu_time` / `cpu_time_source` to result JSON and independent CPU
averages/counts to history. CPU is summed over all measured attempts/steps;
incomplete or resumed aggregates are omitted. Scheduling still uses wall
duration, but regression warnings do not: when a CPU measurement is present
(Windows), the comparison uses only CPU history — warnings are suppressed until
3 prior CPU samples exist, and there is no fallback to wall time (this path
cannot detect wall-clock-only slowdowns). Wall-duration warnings apply only
when no CPU measurement exists (Linux, or Windows measurement failure).
Existing histories remain usable; `--update-history` can replace
old mixed-condition timings without discarding pre-run admission knowledge.
```bash
# Machine-readable JSON
symtest run test_cases.json --output-format json

# JUnit XML for CI
symtest run test_cases.json --junit-xml report.xml
```

### Variables
```bash
symtest run test_cases.json --var solver=/opt/solver --var model=case1.dat
```

## Python API

```python
from symtest.runners import JSONRunner, YAMLRunner, ParallelJSONRunner

runner = ParallelJSONRunner(
    config_file="test_cases.json",
    max_workers=4,
    execution_mode="thread",
    history_dir="./hist",
    variables={"solver": "/opt/solver"},
)
success = runner.run_tests()

for detail in runner.results["details"]:
    print(detail["name"], detail["status"], detail.get("failure_kind"))
```

For a complete project entry script with all CLI options, copy and adapt
`assets/full_runner_example.py`.

## References

- `references/field_reference.md` — Quick field lookup table for test case
  configuration. Consult this when filling in or verifying config fields.
- `references/user_manual.md` — Complete framework manual covering all
  features (setup plugins, resource scheduling, history, custom
  comparators, extension development). Consult for advanced or uncommon
  features not covered in this file.

## Assets

- `assets/templates/test_cases_simple.json` — Minimal single-command test.
- `assets/templates/test_cases_simple.yaml` — YAML version of the above.
- `assets/templates/test_cases_steps.json` — Multi-step sequence test.
- `assets/templates/test_cases_golden_file.json` — Numerical golden file test
  with HDF5/CSV comparison.
- `assets/templates/my_analysis_comparator.py` — Minimal runnable template
  for an autonomous-lane custom comparator plugin (custom verdict).
- `assets/templates/my_channel_extractor.py` — Data-lane channel extractor
  template (framework-owned per-channel tolerance verdict).
- `assets/templates/extract_channels_script.py` — Script template for the
  built-in `script_extract` type (JSON channel payload protocol, zero plugin
  code).
- `assets/full_runner_example.py` — Full project entry script with all CLI
  options, report generation, and JUnit XML output.
