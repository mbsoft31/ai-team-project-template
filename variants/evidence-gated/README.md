# Evidence-Gated Variant

Use this variant for research, regulated, financial, medical, legal, security, academic, or high-stakes product work.

## When To Use

Use this when:

- claims must be defensible;
- data provenance matters;
- failures can cause real harm;
- releases need explicit approval;
- you need a clear audit trail.

## How It Differs From Core

This variant adds:

- evidence logging;
- risk register;
- quality gates;
- release checklist;
- stricter definition of done;
- conservative claim boundaries.

## Required Extra Files

Copy these into `.ai-team/`:

```text
QUALITY_GATES.md
RISK_REGISTER.md
EVIDENCE_LOG.md
RELEASE_CHECKLIST.md
```

## Evidence Rule

If a claim matters, it needs a source, test, artifact, or explicit owner-approved assumption.

## Release Rule

No release should happen until every required gate in `QUALITY_GATES.md` is either passed, waived by the owner, or documented as not applicable.

