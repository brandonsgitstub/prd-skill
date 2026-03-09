# PRD Generator — Claude Skill

A Claude skill for producing clear, actionable Product Requirements Documents. Give it a feature idea, a rough initiative description, or a brain dump — it asks just enough questions to fill in the gaps, then generates a complete PRD as a formatted `.docx` your engineering and design teams can act on immediately.

---

## What It Does

This skill routes your input into one of two modes based on complexity:

**Tier 1 — Single-surface features** (a new notification system, a redesigned onboarding flow, a search bar)
Claude drafts the full PRD immediately, flags unknowns with `[TBD]`, and offers a review loop. No interrogation — a draft is faster.

**Tier 2 — Cross-functional or business-model initiatives** (feature gating, pricing changes, permissions systems, billing integrations)
Claude asks 2–4 targeted questions before drafting — only the decisions that would break the doc if assumed wrong. Then writes the full PRD with explicit `[ASSUMED]` callouts for any business decisions you need to verify before sharing.

---

## How to Use It

### 1. Add the skill to Claude

Upload `SKILL.md` to your Claude project. Claude will classify your initiative and route accordingly.

### 2. What to tell Claude

You don't need to provide a complete brief. The skill is designed to work with whatever you have.

**Minimal prompt:**
```
Write a PRD for adding in-app notifications to our project management tool.
```

**Richer prompt (gets you a better first draft):**
```
We're building a feature gating system for our SaaS. We have three tiers: 
Starter, Growth, Pro. Engineering wants the spec by end of week. 
I don't have the exact feature-to-tier mapping finalized yet — you can 
make reasonable assumptions but flag them clearly.
```

**What Claude gathers before writing (if not already provided):**
- What's being built and why now
- Who it's for (specific persona, not just "users")
- What success looks like — metrics, not vibes
- What's in scope and explicitly out of scope
- Key constraints: timeline, team size, technical dependencies

---

## What You Get

A complete `.docx` PRD structured for engineering and design handoff:

| Section | What's in it |
|---|---|
| **Metadata** | Owner, status, last updated, stakeholders |
| **Problem Statement** | What's broken or missing, and for whom |
| **Goals & Success Metrics** | Specific metrics with targets and timeframes |
| **Personas** | Who this is for, with enough context to make decisions |
| **Scope** | In-scope / out-of-scope, explicit and enumerated |
| **Requirements** | Functional requirements, organized and prioritized |
| **UX Notes** | Key flows, edge cases, and design considerations |
| **Technical Notes** | Dependencies, constraints, known risks |
| **Open Questions** | Unresolved decisions with owners |
| **Milestones** | Key dates or phase gates if timeline is known |

For Tier 2 initiatives, the doc also includes:

> ⚠️ **Assumptions to Verify**
> A callout box listing every business decision Claude made that needs confirmation before the doc is shared with stakeholders. Marked `[ASSUMED — confirm with Revenue/CS/Legal]` throughout.

---

## Example Output (excerpt)

> **Problem Statement**
> Today, account admins have no way to limit which features are accessible by plan tier — everything is available to all customers regardless of their subscription. This creates two problems: (1) customers on lower tiers are accessing features we intend to monetize, and (2) our CS team cannot confidently communicate what's included in each plan.
>
> **Success Metrics**
> - Feature access correctly gated for 100% of accounts within 30 days of launch
> - CS ticket volume related to "what's included in my plan" decreases by 40% in Q2
> - Zero reported cases of Starter-tier customers accessing Growth-only features post-launch
>
> **Out of Scope**
> - Grandfathering logic for existing customers on deprecated legacy plans `[ASSUMED — confirm with CS before sharing]`
> - Self-serve plan upgrade flow (separate initiative)
> - Usage-based billing (Q3 initiative)

---

## File Structure

```
prd-generator/
├── SKILL.md                   # The Claude skill — upload this to your project
└── references/
    └── prd-template.md        # Full PRD template with section-by-section guidance
```

---

## Design Notes

The key principle driving this skill: **write for the reader who wasn't in the room.** A senior engineer picking up the PRD cold should be able to understand the problem, the constraints, and the decisions — without a follow-up meeting.

The `[TBD]` vs `[ASSUMED]` distinction is intentional. `[TBD]` means a decision hasn't been made yet. `[ASSUMED]` means Claude invented a specific value (a pricing limit, a threshold, a timeline) that looks like a real decision but isn't — and needs verification before the doc is shared. The difference matters when stakeholders are reading.

PRD depth scales to initiative size. A 3-week feature doesn't need the same doc as a 6-month platform change. The skill matches output length to what the initiative actually requires.

