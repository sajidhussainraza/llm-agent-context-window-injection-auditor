<p align="center">
  <img src="assets/banner.svg" alt="LLM Agent Context Window Injection Auditor banner" width="1280">
</p>

<h1 align="center">LLM Agent Context Window Injection Auditor</h1>

<p align="center"><strong>Audit declared LLM-agent context handling for injection risk: source tagging, instruction hierarchy, retrieved-content isolation, truncation safety and context logging. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Everything in the context window is an instruction candidate. Audit it that way. This tool turns a declared agent context posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: AI security.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 llm_agent_context_window_injection_auditor.py examples/sample-hardened.json
python3 llm_agent_context_window_injection_auditor.py examples/sample-exposed.json --format json
python3 llm_agent_context_window_injection_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 llm_agent_context_window_injection_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "agent_contexts": [
    {"id": "agent-context-1", "criticality": "critical",
     "source_tagging_enforced": true, "instruction_hierarchy_tested": false}
  ]
}
```

Each agent context declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `source_tagging_enforced` | critical | 20 | Context sources not tagged |
| `instruction_hierarchy_tested` | critical | 18 | Instruction hierarchy not tested |
| `retrieved_content_isolated` | high | 14 | Retrieved content not isolated |
| `truncation_safety_checked` | high | 12 | Truncation safety not checked |
| `tool_results_sanitised` | high | 12 | Tool results not sanitised |
| `context_size_limits` | medium | 10 | No context size limits |
| `injection_attempts_logged` | medium | 8 | Injection attempts not logged |
| `context_regression_tests` | low | 6 | No context regression tests |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
