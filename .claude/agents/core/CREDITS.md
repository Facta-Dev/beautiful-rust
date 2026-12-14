# Credits

The `robustness-reviewer` agent in this directory is adapted from the ei2
package `aap-robustness` (`agents/aap-robustness-strategist.md` plus
`skills/aap-robustness/SKILL.md`, methodology "Agentic Architectural Patterns —
Full Reference"), a Facta Knowledge Database project at
https://facta.dev/products/ei2, MIT licensed,
Copyright (c) 2026 Facta Knowledge Database.

The adaptation keeps the source methodology — fault tolerance across
integration tiers, the bounded-time / bounded-recovery / bounded-redelivery
check order, graceful degradation, the "measure your own system, never
fabricate benchmarks" guardrail, and the bounded-failure framing that also
adapts the ei2 `gar-component-spine` package ("Architectural Patterns — Full
Reference", same license). It re-anchors every pattern and example to this
repository's Rust contract (`PLAYBOOK_RUST.md` §5–§11, §14,
`PLAYBOOK_MASTER.md` §3 invariants I-5, I-7, I-9, I-10): the outbox with
`2^n` backoff and dead-lettering, the `CancellationToken` shutdown rule,
`ErrorEnvelope` redaction, `mailer_from_config` selection gates, and the
bounded-channel drop accounting. It drops the source's multi-agent
orchestration, marketplace/contract-net, consensus-voting, canary-deployment
and trust-decay machinery, which have no home in this pack, and the source's
engagement-metrics guardrails, which are business-domain rules. No other
source contributed to this file.

Upstream license (MIT):

> Permission is hereby granted, free of charge, to any person obtaining a
> copy of this software and associated documentation files (the "Software"),
> to deal in the Software without restriction, including without limitation
> the rights to use, copy, modify, merge, publish, distribute, sublicense,
> and/or sell copies of the Software, and to permit persons to whom the
> Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in
> all copies or substantial portions of the Software.
