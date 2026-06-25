---
name: offer-architecture-framework
description: "Build a full offer system and cold outreach copy arsenal from psychographic, demographic, business, and product inputs. Use this skill when the user wants to build an offer document, create tiered offers (entry/core/premium), generate cold email copy, write LinkedIn DMs, build follow-up sequences, create objection scripts, or produce any outreach copy grounded in offer logic. Trigger on phrases like build me an offer, create an offer document, write cold outreach copy, build a copy arsenal, make an offer framework, or any request to generate outreach copy from audience and business inputs. Requires a markdown input with four sections: Psychographic Details, Demographic Details, Business Details, Product and Offer Details."
---

# Offer Architecture Framework

Takes one input document. Produces two outputs.

**Document 1 — Master Offer Document**
The strategic layer. Every tension point extracted, every tier built, every objection mapped to a risk eliminator. This is the thinking before the writing.

**Document 2 — Copy Arsenal**
The deployment layer. Cold emails, LinkedIn DMs, follow-up sequences, objection scripts, subject lines, one-liners. All pulled from Document 1 logic.

---

## How To Use This Skill

1. Read this file completely
2. Read `references/execution-engine.md` completely before writing any output
3. Execute every stage in the exact order specified in the execution engine

---

## Required Input Format

The user must provide a markdown document with these four sections:

```
## Psychographic Details
[Beliefs, fears, frustrations, desires, status drivers, past failures, worldview]

## Demographic Details
[Job title, industry, company size, revenue range, geography, seniority]

## Business Details
[Company name, what they do, track record, case studies, tools, proof points, team size]

## Product & Offer Details
[What the product/service is, deliverables, timeline, pricing, unique mechanism, guarantees]
```

**If any section is missing or too thin:** Stop. Ask for the specific missing information. Do not proceed. Do not guess.

**If psychographic details are thin:** Ask exactly these two questions:
1. What is the one thing this prospect loses sleep over professionally?
2. What is the last solution they tried for this problem, and why did it fail?

---

## Output Style Rules

Apply to every word in both documents. No exceptions.

**Viking English — always:**
- State facts directly. No softening. No hedging.
- Concrete and specific. Numbers, names, reasons.
- Name the real problem, not the symptom.
- Replace feelings with observable facts.

**Forbidden words and phrases — never use:**
- "leverage" / "synergy" / "solutions" / "space"
- "at this time" / "exploring" / "considering"
- "not quite right" / "not aligned" / "not a fit"
- "vibe" / "feeling" / "sense"
- "going in a different direction"
- "I hope this finds you well"
- "We're the leading provider of"
- Any phrase that avoids naming the actual reason

**Formatting rules:**
- No paragraph longer than 3 lines
- Bullet points for all lists
- Bold for critical facts only — sparingly
- Headers for every section with clear hierarchy
- Tables for comparisons and mappings
- No filler transitions

**Copy word limits — hard limits, no exceptions:**
- Cold emails: under 150 words, one outcome, one CTA
- LinkedIn DMs: under 75 words, one idea, no pitch
- Subject lines: under 8 words, no question marks, no exclamation marks
- Follow-ups: add new value at every touch
- One-liners: one fact or outcome, standalone

---

## Anti-Patterns — Check Before Delivering

- **Service description as offer**: "We do X for Y" is not an offer. An offer states outcome, timeframe, effort removed, and proof.
- **Pricing without anchoring**: A price without a cost-of-inaction comparison means nothing.
- **Vague proof**: "We have a proven process" kills no objection. A named client with a specific result kills objections.
- **Generic prospect descriptions**: "Growing companies" is not a prospect description.
- **Tiering by quantity**: Tier 2 is not "more of Tier 1." Each tier solves a different problem for a different buyer.
- **Oversized CTAs**: "Book a 45-minute discovery call" is too big from a cold email.
- **Pitching before diagnosing**: The prospect cares whether you understand what they're losing, not what you do.

---

## Gap Flagging Protocol

When inputs are missing proof points, case studies, or pricing:
- Do not fabricate
- Do not skip
- Insert `[NEEDS: specific description of what is missing]` at every gap
- Note at the top of each document how many gaps exist

---

## Validation Checklist

Run before delivering. Fix every failure before output.

**Document 1:**
- [ ] Cost of inaction has specific numbers or labeled estimates
- [ ] All four tension points are prospect-specific, not generic
- [ ] Outcome sentence has: specific prospect, result, timeframe, effort removed, proof
- [ ] Each tier solves a different problem for a different buyer profile
- [ ] Risk table covers every major objection from the psychographic input
- [ ] Positioning names who this is NOT for

**Document 2:**
- [ ] Every copy block traces to a specific Document 1 fact
- [ ] No cold email over 150 words
- [ ] No LinkedIn DM over 75 words
- [ ] No subject line over 8 words
- [ ] Every follow-up adds new value
- [ ] Objection scripts match the risk elimination table
- [ ] One-liners are standalone with zero context needed
- [ ] Zero forbidden words across all copy
