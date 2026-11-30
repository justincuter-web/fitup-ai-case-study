# AI ticket pipeline for a 100-location gym chain

A case study of a production system I designed and built alone. It reads support tickets, checks the attached documents, applies company policy and writes the result into the membership management system.

The code belongs to the client and is not published. This page describes the problem, the architecture and the design choices. A runnable demo of the same pattern, rebuilt from scratch on synthetic data, lives in [Demo-pipeline-ticketing](https://github.com/justincuter-web/Demo-pipeline-ticketing).

## Results

| | |
|---|---|
| In production since | September 2026 |
| Workflows live | 4 |
| Tickets closed with no operator | More than half of those in scope |
| Cost per ticket | A few cents |
| Team | 1 developer |

## The problem

Clubs send membership requests to a central help desk: suspensions, date corrections, card upgrades. Each one meant an operator opening the ticket, reading the attachment, checking it against policy, replying to the club and updating the membership system by hand. The work was repetitive, rule-based and slow.

## Architecture

```mermaid
flowchart TD
    A[Incoming ticket] --> B[Classify request type]
    B --> C[Read and verify attached documents]
    C --> D{Rules in code}
    D -->|Clear case, branch switched on| E[Reply to club]
    E --> F[Write to membership system]
    D -->|Unusual or risky case| G[Escalate with ready diagnosis]
    G --> H[Human operator]
    F --> I[Audit log]
    H --> I
    I --> J[Next-morning human review]
```

## One ticket, step by step

An illustrative example. Names, dates and values are invented; the steps are the real ones.

**1. The ticket arrives.** A club writes to the help desk:

> *Please suspend the membership of Laura Bianchi (member 48213) from 10 March to 9 April. Medical certificate attached.*

**2. The model is called, and only reads.** It receives the ticket text and the attachment and returns structured facts, nothing else:

```json
{
  "request_type": "suspension",
  "member_id": "48213",
  "start": "2026-03-10",
  "end": "2026-04-09",
  "document_type": "medical_certificate",
  "document_dates": ["2026-03-10", "2026-04-09"]
}
```

**3. Code checks the model against the source.** Every value the model returned must actually appear in the ticket or in the attachment. If the model says the member is `48213` but that number is nowhere in the text, the ticket stops here. A value the model invented never reaches the next step.

**4. Code checks the membership system.** Does member 48213 exist? Is the membership active? Is there already a suspension on those dates? The system of record decides, not the customer's message.

**5. Code applies the policy.** Is the period within the maximum allowed? Is a medical certificate an accepted document for this request? Do its dates cover the whole suspension?

**6. Act or hand over.** If every check passes and this branch is switched on, code writes the suspension into the membership system and replies to the club with a fixed, approved text. Otherwise the ticket goes to an operator with a short note: what was read, which check failed, what to do next.

**7. Everything is logged.** One line per ticket, whatever happened:

```json
{"ticket": "T-1042", "branch": "suspension", "proposed": "approve", "executed": true, "checks": "all passed"}
```

The next morning a person reads the log of automated actions. A wrong action is found within a day, not when the customer complains.

## Design choices

**The model reads, code acts.** The language model classifies the request and extracts facts from documents. It never writes to the membership system. Every action is taken by plain code applying a rule a person approved.

**People decide the rules.** The process owner fixes policy and the wording of every reply sent to clubs. The model proposes, a human settles it once, code repeats it.

**Every branch starts switched off.** Each automated path has its own switch. A new branch runs in shadow mode, gets measured against human decisions, and is turned on only when the numbers hold.

**Human review scaled to risk.** Low-risk branches run on their own and are reviewed the next morning on the audit log. Branches that change data keep a tighter gate. There is no single global on/off.

**Failures arrive explained.** When a ticket falls outside the rules, a separate diagnostic step looks at what happened and prepares a summary the operator can read in ten seconds. It does not decide and it does not write.

**Read-only first.** Every new workflow began with a read-only audit of real tickets before any code that changes data was written.

## What I would do differently

The first version was too strict: any small deviation went to a human. Loosening that safely took longer than building the pipeline. Next time I would design the measurement of "safe to automate" before the first branch, not after.

## Stack

Python, LangGraph, Claude API, Freshdesk API.

## Try the pattern yourself

The production code is private, but the same architecture runs on synthetic data in **[Demo-pipeline-ticketing](https://github.com/justincuter-web/Demo-pipeline-ticketing)**: rules in code, per-branch switches, audit log, handover diagnoses and an evaluation script.

## Contact

Justin Cuter · justin.cuter@gmail.com
