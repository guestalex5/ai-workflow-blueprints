# ai-workflow-blueprints 

# Applied AI Workflow Blueprints

Sanitized workflow designs showing how I use LLMs (Claude, Gemini, ChatGPT) to automate repetitive operational work with clear guardrails and human-in-the-loop review.

---

## Blueprint 1: Automated Account & Escalation Triage Brief

**Problem**  
Analysts spent 15–20 minutes per case manually pulling ticket notes, CRM context, and recent activity before a weekly leadership review or escalation call.

**Workflow Design**
1. **Input:** Structured export of account metadata, last 5 ticket notes, and current SLA status (PII stripped).
2. **Model Step (Claude):** Summarize root cause, flag policy/SLA risk, and categorize into one of five standardized escalation buckets using a strict JSON output schema.
3. **Guardrail:** If confidence is low or required fields are missing, output `needs_manual_review: true` rather than guessing.
4. **Human-in-the-Loop:** Analyst scans the 3-bullet brief in under 60 seconds before approving the escalation summary.

**Impact**  
Cut prep time per case from ~15 minutes to under 2 minutes while standardizing how root causes are tagged across teams.

---

## Blueprint 2: Weekly Operating Review (WOR) Narrative Draft

**Problem**  
Preparing executive commentary every week meant manually scanning 6–8 dashboard tabs to explain WoW variance.

**Workflow Design**
1. **Input:** Weekly Snowflake rollup table exported as CSV (channel/queue, WoW delta, 4-week rolling average, SLA attainment).
2. **Model Step (Claude):** Identify the top 3 statistically meaningful shifts, flag outliers against the 4-week baseline, and draft concise executive bullets.
3. **Guardrail:** Model is restricted to referencing numbers present in the CSV—no external assumptions or speculative causes.
4. **Human-in-the-Loop:** Ops lead adds operator context (e.g., staffing shifts or product releases) and finalizes the review doc.

**Impact**  
Reduced weekly review prep time by more than half and shifted meeting time from reading numbers to solving bottlenecks.
