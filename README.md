# Ivete de Amorim

I build AI systems and full-stack products. My open-source work focuses on testing agent behavior, making retrieval reliable under output constraints, and integrating LLM backends.

Based in Spain and available immediately for remote full-time and part-time work. [LinkedIn](https://www.linkedin.com/in/ivete-de-amorim-ai/)

## Technical Consulting

Available for paid consulting and fixed-scope engagements in:

- AI agent reliability and context engineering
- LLM infrastructure and integration
- Bug reproduction and regression testing
- Technical architecture reviews

Remote, worldwide · Async-first collaboration

For consulting inquiries, please contact me by email.

## Selected engineering work

- **Agent session compaction · OpenAI Agents SDK for JavaScript** — Reported and reproduced an issue where retained user messages were omitted from the next API request. [Issue #2851](https://github.com/openai/openai-agents-js/issues/2851) · [Merged change #2855](https://github.com/openai/openai-agents-js/pull/2855)
- [Pydantic AI #16161](https://github.com/pydantic/pydantic-ai/issues/16161) — Reported a race condition in conversation branch restoration and reproduced it deterministically with the in-memory and SQLite backends. [Merged change #16190](https://github.com/pydantic/pydantic-ai/pull/16190)

## Open-source contributions & upstream fixes

| Project | Contribution |
| --- | --- |
| **[OpenAI Agents SDK](https://github.com/openai/openai-agents-js/pull/2855)** | Reported and reproduced an agent session compaction bug. Upstream fix merged with public acknowledgment from the maintainer. |
| **[Pydantic AI](https://github.com/pydantic/pydantic-ai/pull/16190)** | Identified and reproduced a conversation-store race condition. Upstream fix merged with public acknowledgment. |
| [GENesis-AGI](https://github.com/WingedGuardian/GENesis-AGI/pull/3246) | Added property-based tests for agent hook output. |
| [MEX](https://github.com/mex-memory/mex/pull/239) | Fixed code-graph retrieval so matched nodes are preserved when source content exceeds the output budget. |
| [Unlimited-Context-LLM](https://github.com/AetherAi4/Unlimited-Context-LLM/pull/83) | Added LM Studio backend support using the existing OpenAI-compatible streaming transport, with offline HTTP coverage. |
| [Xinity AI](https://github.com/xinity-ai/xinity-ai/pull/143) | Added SLSA build provenance to release workflows while preserving existing artifact and container signing paths. |
| [Obsidian LLM Wiki](https://github.com/GD4AI/obsidian-llm-wiki/pull/786) | Migrated the LLM integration to AI SDK v7, including changes to provider compatibility and reasoning result handling. |
| [iCalendar](https://github.com/PyCalendar/icalendar/pull/1861) | Added the WKST accessor to vRecur, with validation, documentation, and tests. |

## Products in production

- [Avança](https://www.avancacv.com/) is a CV tailoring application. Users compare versions and review suggested edits against their experience before exporting.
- [PotiLar](https://potilar.com.br/) is a real estate marketplace for Rio Grande do Norte, Brazil. I built the listing, moderation, map, and publishing workflows. [Source code](https://github.com/iveteamorim/Potilar)

## Engineering demos

- [NOVUA Decision Room](https://github.com/iveteamorim/decision-room) demonstrates AI-assisted approvals with deterministic policies, human review, simulation, and an audit trail. [Live demo](https://decision-room-six.vercel.app/dashboard)
- [NOVUA Control](https://github.com/iveteamorim/novua-control) surfaces blocked work, ownership gaps, and operational risk. [Live demo](https://novua-control.vercel.app/)
- [NOVUA Inbox](https://ai-ops-inbox-one.vercel.app/demo/mock) demonstrates conversation triage by urgency, response timing, and business impact.
