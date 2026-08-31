# Outbound Engine Wiki

Welcome to Outbound Engine — an open-source framework for building research-driven, buyer-centric B2B outbound campaigns.

## What is Outbound Engine?

Most AI cold-email systems start with the email.

Outbound Engine starts with the prospect.

The framework works backwards from the buyer:

**Research → Evidence → Hypothesis → Message → QA**

The objective is not to generate more emails.

The objective is to create messages that give a specific prospect a credible reason to respond.

## The Core Framework

Outbound Engine moves through:

**Prospect → Business Trigger → Current State → Problem → Consequence → Future State → Credible Path → Conversation**

Every message should establish a meaningful transition from the prospect's current situation to a more desirable future state.

## What the Framework Covers

- Prospect and account research
- Evidence classification
- Business problem hypotheses
- Buyer-centric cold email
- Personalized 6-touch sequences
- Subject and preview strategy
- Multi-channel outbound planning
- 50-point message QA
- Human-in-the-loop approval
- Verified proof and anti-hallucination controls

## The Six-Touch Sequence

1. **Relevance** — establish why the prospect should care now
2. **Reframe** — introduce another perspective on the problem
3. **Proof** — establish credible evidence
4. **Insight** — provide a useful observation
5. **Objection Removal** — address likely resistance
6. **Decision** — make the next step easy

The sequence is designed so that every touch adds something new rather than simply following up.

## The Quality Standard

Every email is evaluated against a 50-point framework covering:

- Trigger relevance
- Problem specificity
- Customer centricity
- Future-state clarity
- Proof relevance
- Personalization
- CTA quality
- Brevity
- Human tone
- Factual confidence

The target threshold is **40/50**.

Emails that fail mandatory quality or factual-confidence checks should not proceed automatically.

## Explore the Framework

The repository is organized into three core layers:

### Strategy

`context/cold-email-context.md`

The strategic principles behind research-driven outbound.

### Skill

`skills/cold-email-copywriter.md`

The execution rules, generation process, anti-patterns and QA framework.

### Architecture

`docs/architecture.md`

The technical blueprint for turning the framework into an application.

### Database Design

`docs/database-schema.md`

The V1 data model supporting leads, research, campaigns, sequences, emails, QA, approvals and outreach activity.

## Why Open Source?

Outbound Engine is being developed in the open so sales teams, founders, marketers and developers can:

- study the methodology
- adapt the framework
- experiment with different models
- contribute improvements
- build their own outbound workflows
- share what works and what doesn't

If you find the framework useful, consider starring the repository and sharing how you are using or adapting it.

---

**Start here:** Read the repository README, then explore the Strategy and Skill documents to understand how Outbound Engine thinks about outbound.