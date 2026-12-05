# Neil Criscuolo

I turn complex healthcare revenue-cycle and data problems into efficient workflows and tools.

## Featured

**[ERA denial explainer](https://github.com/SeeNeilWork/era-denial-explainer)** — A Streamlit app that reads a synthetic X12 835 remittance file and explains denials and next steps in plain English. Sample data only; not a production billing system.

**[Go-live risk monitor](https://github.com/SeeNeilWork/go-live-risk-monitor)** — A daily, exception-only check for a fictional healthcare software go-live. It reads readiness data, flags what crossed a line with a reason and next step, and gives a go, go with conditions, or hold call before go/no-go. Prefect, Apprise, and Streamlit; synthetic data only.

**[Human-gated agents](https://github.com/SeeNeilWork/human-gated-agents)** — A CrewAI workflow that triages synthetic denied claims (intake, policy research with citations, a drafted appeal, and a QA check), then holds everything for a person to approve before anything leaves the outbox. Mock LLM by default; synthetic data only.

**[Implementation playbook generator](https://github.com/SeeNeilWork/implementation-playbook-generator)** — A Python CLI that turns messy, synthetic go-live meeting notes into an implementation playbook. Every extracted item cites the note and lines it came from, conflicts like a moved go-live date are flagged with both sources, and gaps say "confirm with client" instead of guessing. Offline by default; synthetic data only.

**[Reliability kit](https://github.com/SeeNeilWork/reliability-kit)** — A small Python library and CLI that adds a heartbeat, a watchdog and exception-only alerts to scheduled jobs, so a job that stops running, hangs or writes bad output gets flagged instead of failing silently. Demoed on a fake nightly batch job; single machine, v1.

**[IDR case workflow](https://github.com/SeeNeilWork/idr-case-workflow)** — A Python library and CLI that models how a provider group's out-of-network payment disputes move through the federal No Surprises Act independent dispute resolution process: eligibility, business-day deadlines, batching and offer packets. Synthetic data, federal process only, v1.

## Other projects

[kalshi-remora](https://github.com/SeeNeilWork/kalshi-remora) and [wheel-bot](https://github.com/SeeNeilWork/wheel-bot) are personal trading-automation experiments.
