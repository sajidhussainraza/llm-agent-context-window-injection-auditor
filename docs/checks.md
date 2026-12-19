# Checks

## Context sources not tagged

Key `source_tagging_enforced`, severity critical, weight 20. Untagged retrieved text is treated like system instruction. Fix: Tag every context block with source and trust level.

## Instruction hierarchy not tested

Key `instruction_hierarchy_tested`, severity critical, weight 18. Lower-trust content can override developer rules. Fix: Test hierarchy conflicts with synthetic injections.

## Retrieved content not isolated

Key `retrieved_content_isolated`, severity high, weight 14. Documents and web pages steer tool calls unchecked. Fix: Isolate retrieved content from instruction channels.

## Truncation safety not checked

Key `truncation_safety_checked`, severity high, weight 12. Cut-off context can drop safety rules first. Fix: Verify safety rules survive context truncation.

## Tool results not sanitised

Key `tool_results_sanitised`, severity high, weight 12. Poisoned tool output becomes the next instruction. Fix: Sanitise and label all tool results.

## No context size limits

Key `context_size_limits`, severity medium, weight 10. Flooding pushes out guardrails and history. Fix: Cap context size per source and total.

## Injection attempts not logged

Key `injection_attempts_logged`, severity medium, weight 8. Repeated probing stays invisible to defenders. Fix: Log and alert on injection-like context.

## No context regression tests

Key `context_regression_tests`, severity low, weight 6. Fixed injections return after prompt changes. Fix: Keep a regression suite of injection cases.
