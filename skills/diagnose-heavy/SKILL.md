---
name: diagnose-heavy
description: "Deep root-cause investigation: reproduce, eliminate hypotheses with runtime evidence, and report the first fault. Diagnosis only; no production fix."
disable-model-invocation: true
---

# Diagnose Heavy

Adapted from pstack's [Bug fix playbook](references/upstream-bug-fix.md). The scientific posture and investigation sequence below retain its wording wherever possible. This entry stops at diagnosis: the upstream implementation, verification-of-fix, commit, and PR steps are outside its scope.

## Scope and standalone compatibility

- Diagnose the reported symptom; deliver the root cause and a proposed minimal fix. Production changes, commits, and PRs require a separate request.
- Use existing tools to reproduce on the matching surface: browser, CLI, tests, debugger, or profiling tools. The upstream “control skill” and Cursor `/loop` are not dependencies.
- Temporary instrumentation and focused reproduction scripts are allowed. Keep them separate from existing user changes, identify any left behind, and remove only your own temporary edits when safe. Ask before a reproduction that changes production data or has other destructive effects.
- For subagents, use this harness's supported agent types and available models. Inherit the current model unless the user explicitly chooses another; legacy model defaults in the source skills are not required. Choose thorough investigation for ambiguous mechanisms, bounded exploration for narrow paths, and synthesis after evidence collection. No `poteto-mode` installation or model-settings file is required.
- Read the four sibling `SKILL.md` files below directly as procedure/reference documents, including their referenced templates when needed. Their manual-invocation frontmatter does not prevent reading these files.
- Additional principle links in `principle-attack-the-premise` are optional background, not installation dependencies. The operative rules are already stated there: make the premise check rerunnable and remove the cause instead of compensating for it.
- Use available evidence sources without treating missing tools, authentication, or permissions as empty search results. Report these gaps. Fetch credentials only through the harness's private secret mechanism.

## Investigation

**You own this task. Plan, review, verify.** Delegate bounded investigation to subagents, stay in the lead. If subagents are unavailable, perform the same roles sequentially.

Be scientific. Every conclusion traces to runtime evidence. Belt-and-suspenders that "might help" is a hypothesis, not a fix. When evidence refutes a hypothesis, discard it and remove only your own temporary changes that it motivated. The smallest change the evidence justifies is the proposed fix, nothing more.

1. **Load the root-cause rules.** Read [Fix Root Causes](../principle-fix-root-causes/SKILL.md) and [Attack the Premise](../principle-attack-the-premise/SKILL.md). Apply them throughout the investigation.
2. **Reproduce.** Reproduce it yourself on the matching surface, even when a debug or instrumentation protocol says to ask the user to reproduce. Ask the user only with a stated, specific reason the control surface cannot reach the target, and only after driving it as far as it goes. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires. Record the exact trigger, expected behavior, actual behavior, and failing output.
3. **Binary-search the cause.** Form the candidate hypotheses, then rule them out until one survives. Seed them with [how](../how/SKILL.md) over the affected subsystem and the [why](../why/SKILL.md) skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Confirm the surviving *mechanism* with runtime evidence before declaring the root cause.
   - Keep a compact hypothesis ledger: hypothesis, distinguishing observation, evidence, verdict.
   - Use `how` for current behavior and `why` for lineage and constraints. Historical rationale seeds hypotheses; it does not prove the present failure mechanism.
   - Trace the symptom back to the first wrong decision or first failure to handle a legitimate state. Check for the pattern, not just the instance.
   - When two or more attempted fixes or experiments that share a premise fail the same gate, write the premise down and test it directly before another attempt.
4. **Verify the diagnosis on the same surface.** Demonstrate the causal chain with a rerunnable observation, a controlled trigger comparison, or a focused executable check. Name the observation that distinguishes the surviving mechanism from the nearest competing hypothesis. Unit tests show branch behavior, not bug absence. "Inconclusive" or wrong-surface is not a pass. Flag it.
5. **Stop at the diagnosis.** Propose the smallest fix at the first fault, identify constraints that must be preserved, and describe how a later implementation should be verified. If runtime confirmation is blocked, return an explicitly unconfirmed hypothesis and the exact missing observation rather than a claimed root cause.

## Reply

- What was broken and how to reproduce it. Paste failing repro output verbatim, redacting secrets and sensitive data.
- Root cause: the first fault, its path/symbol/line, and the causal chain to the symptom.
- Evidence: decisive runtime observations, eliminated alternatives, and a rerunnable check.
- What remains unknown: confidence, unavailable sources, and any unconfirmed mechanism.
- Proposed minimal fix and same-surface verification plan; no claim that the bug is fixed.
- Temporary artifacts left behind, if any. If the deciding fact took a deep dig to find, propose the cheap, always-on signal that would have shown it at first look.
