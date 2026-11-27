# AI Lead Qualification & CRM Automation (Make.com)

An automated lead-qualification pipeline built in **Make.com**. Every time someone submits a Google Form, the scenario uses **Google Gemini AI** to summarise the lead, detect intent, score it from 1–10 and suggest a next action. The lead is then logged to Google Sheets and routed by score: hot leads trigger an instant email alert, medium and low leads are filed into their own CRM sheets.

---

## Table of Contents

1. [Overview](#overview)
2. [Workflow Diagram](#workflow-diagram)
3. [Tech Stack](#tech-stack)
4. [Module-by-Module Breakdown](#module-by-module-breakdown)
5. [AI Prompt & Output Schema](#ai-prompt--output-schema)
6. [Routing Logic](#routing-logic)
7. [Error Handling](#error-handling)
8. [Google Sheets Structure](#google-sheets-structure)
9. [Setup Guide](#setup-guide)
10. [Testing](#testing)
11. [Known Limitations & Improvements](#known-limitations--improvements)

---

## Overview

| Item | Detail |
|---|---|
| **Scenario name** | AI Lead Qualification & CRM Automation |
| **Platform** | Make.com |
| **Trigger** | Google Forms, *Watch Responses* |
| **AI model** | Google Gemini AI, *Generate a response* |
| **Data store / CRM** | Google Sheets |
| **Notification** | Gmail, *Send an email* |
| **Purpose** | Qualify inbound leads automatically and alert the sales team only when a lead is worth their time |

**Problem it solves:** manually reading and prioritising every form submission is slow and inconsistent. This scenario scores every lead in seconds, keeps a complete log, and puts high-value leads in front of a human immediately.

---

## Workflow Diagram

```
                                                  ┌─► [Gmail 8] Send an email ............ High Lead (score ≥ 8)
                                                  │
[Google Forms 1] ─► [Gemini AI 3] ─► [JSON 4] ─► [Google Sheets 5] ─► [Router 7] ─┼─► [Google Sheets 9] Add a Row ........ Medium Lead (score 5–7)
   Watch              Generate        Parse         Add a Row            │         │
   Responses          a response      JSON          (log all leads)      │         └─► [Google Sheets 10] Add a Row ....... Low Lead (score < 5)
                          │
                          └─(on error)─► [Resume 11]
```

---

## Tech Stack

- **Make.com**: scenario builder and orchestrator
- **Google Forms**: lead capture
- **Google Gemini AI**: summary, intent detection, scoring, next-action suggestion
- **JSON module (Parse JSON)**: converts the AI's text output into mappable fields
- **Google Sheets**: master lead log and CRM tabs
- **Gmail**: instant alert for high-priority leads

---

## Module-by-Module Breakdown

| # | Module | Action | What it does |
|---|---|---|---|
| 1 | **Google Forms** | Watch Responses | Triggers the scenario on every new form submission (scheduled polling). Returns Name, Email, Company, Job Title, Budget, Message. |
| 3 | **Google Gemini AI** | Generate a response | Sends the lead data with a structured prompt and receives a summary, intent, score and next action. |
| 4 | **JSON** | Parse JSON | Parses Gemini's JSON text into individual, mappable fields. |
| 5 | **Google Sheets** | Add a Row | Logs **every** lead (original data + AI results) to the master sheet before routing. |
| 7 | **Router** | n/a | Splits the flow into three branches by `score`. |
| 8 | **Gmail** | Send an email | **High Lead** branch: emails the sales team with the lead summary and recommended action. |
| 9 | **Google Sheets** | Add a Row | **Medium Lead** branch: adds the lead to the nurture / follow-up sheet. |
| 10 | **Google Sheets** | Add a Row | **Low Lead** branch: archives the lead in the low-priority sheet. |
| 11 | **Resume** | Error handler | Attached to the Gemini module. Lets the scenario continue if the AI call fails. |

---

## AI Prompt & Output Schema

### Suggested prompt (Gemini module)

```text
You are a B2B sales qualification assistant.
Analyse the lead below and respond with ONLY a valid JSON object.
No markdown, no code fences, no explanation.

Lead details:
- Name: {{1.name}}
- Email: {{1.email}}
- Company: {{1.company}}
- Job Title: {{1.job_title}}
- Budget: {{1.budget}}
- Message: {{1.message}}

Scoring guidance:
- Decision-making job title (Founder, CEO, Director, Head of, Manager): higher score
- Clear, stated budget: higher score
- Message shows specific need and urgency: higher score
- Vague message, no budget, or student/personal use: lower score

Return exactly this structure:
{
  "summary": "<one or two sentence summary of the lead>",
  "intent": "<buying | researching | partnership | support | spam>",
  "score": <integer 1-10>,
  "next_action": "<one concrete recommended next step>"
}
```

> Adjust the `{{1.xxx}}` mappings to match the exact field names returned by your Google Forms module.

### Expected output

```json
{
  "summary": "Operations Director at a mid-size manufacturer looking to automate order processing, budget confirmed.",
  "intent": "buying",
  "score": 9,
  "next_action": "Call within 24 hours and book a discovery meeting."
}
```

### Parsed fields available to later modules

| Field | Type | Used for |
|---|---|---|
| `summary` | text | Sheet column, email body |
| `intent` | text | Sheet column |
| `score` | number | Router conditions |
| `next_action` | text | Sheet column, email body |

---

## Routing Logic

The Router evaluates the parsed `score` and sends each lead down exactly one branch.

| Route | Label | Condition | Action |
|---|---|---|---|
| 1st | **High Lead** | `score` ≥ 8 | Send alert email through **Gmail** |
| 2nd | **Medium Lead** | `score` ≥ 5 **and** `score` ≤ 7 | Add row to the **Medium Leads** sheet |
| 3rd | **Low Lead** | `score` < 5 | Add row to the **Low / Archive** sheet |

**Important:** set the filter operators to **numeric** comparisons (*Numeric operators: Greater than or equal to*). A text comparison will mis-sort values such as `10` vs `9`.

---

## Error Handling

- A **Resume** error handler is attached to the **Google Gemini AI** module.
- If the AI call fails (rate limit, timeout, safety block, bad response), Make.com resumes the scenario instead of stopping it, so one failure does not block the lead queue.
- **Recommended:** the Resume handler should supply a fallback output (for example `score: 0`, `summary: "AI scoring failed, manual review needed"`) so failed leads are still logged and not silently lost. See [Known Limitations](#known-limitations--improvements).

---

## Google Sheets Structure

Create a spreadsheet with these tabs and a header row in each:

| Tab | Written by | Purpose |
|---|---|---|
| **All Leads** | Module 5 | Complete log of every lead |
| **Medium Leads** | Module 9 | Follow-up / nurture list |
| **Low Leads** | Module 10 | Archive of low-priority leads |

**Recommended columns (all tabs):**

| Timestamp | Name | Email | Company | Job Title | Budget | Message | Summary | Intent | Score | Next Action |
|---|---|---|---|---|---|---|---|---|---|---|

---

## Setup Guide

### Prerequisites

- A Make.com account
- A Google account with access to Google Forms, Sheets and Gmail
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Steps

1. **Create the Google Form** with these fields: Name, Email, Company, Job Title, Budget, Message.
2. **Create the Google Sheet** with the three tabs and column headers listed above.
3. **Create a new scenario** in Make.com and name it `AI Lead Qualification & CRM Automation`.
4. **Add Google Forms → Watch Responses.** Connect your Google account and select the form. Set the polling interval.
5. **Add Google Gemini AI → Generate a response.** Add your API key, pick a model and paste the prompt from above, mapping the form fields.
6. **Add JSON → Parse JSON.** Create a data structure (or generate one from the sample output) with `summary`, `intent`, `score`, `next_action`. Map the input to Gemini's text result.
7. **Add Google Sheets → Add a Row** (log all leads). Select the **All Leads** tab and map every column.
8. **Add a Router** and create three routes with the filters from [Routing Logic](#routing-logic). Label them *High Lead*, *Medium Lead*, *Low Lead*.
9. **Route 1:** add **Gmail → Send an email** to your sales address, with name, company, score, summary and next action in the body.
10. **Route 2:** add **Google Sheets → Add a Row** targeting **Medium Leads**.
11. **Route 3:** add **Google Sheets → Add a Row** targeting **Low Leads**.
12. **Right-click the Gemini module → Add error handler → Resume**, and map a fallback output.
13. **Save**, run once, then switch scheduling to **ON**.

---

## Testing

Submit at least one form entry per scenario and verify the outcome:

| Test case | Example input | Expected result |
|---|---|---|
| High-value lead | Director, stated budget, urgent specific need | Score ≥ 8, row in All Leads, **email received** |
| Medium lead | Manager, vague budget, general interest | Score 5–7, row in All Leads **and** Medium Leads |
| Low lead | Student, no budget, vague message | Score < 5, row in All Leads **and** Low Leads |
| AI failure | Temporarily use an invalid API key | Error handler triggers, scenario does not crash, lead is still recorded |
| Malformed AI output | Force a non-JSON reply | Parse JSON fails gracefully, lead is flagged for manual review |

Use Make's **Run once** and inspect each module's input/output bubbles to confirm the data flows correctly.

---

## Known Limitations & Improvements

Honest list of weaknesses and what to do about them:

- **Only one branch is proven.** Execution counts show the Low Lead route has run, while High and Medium have not. Test all three before calling this done.
- **Resume can hide failures.** A bare Resume handler without fallback values means a failed AI call can produce empty fields or a lead that is never routed. Supply fallback data, or switch to a handler that logs failures and alerts you.
- **Duplicate rows by design.** Module 5 logs every lead, and Modules 9/10 write again. This is fine if the master log and CRM tabs have different purposes. If not, remove the redundancy.
- **No dedupe.** The same person submitting twice creates two rows and two emails. Add a lookup on email before writing.
- **No validation of AI output.** If Gemini returns a score outside 1–10 or wraps JSON in markdown fences, Parse JSON will break. Enforce JSON output in the prompt and strip fences if needed.
- **Polling delay.** Google Forms *Watch Responses* is polling-based, so "instant" alerts are delayed by the scheduling interval.
- **High-lead alert is email-only.** Add Slack or WhatsApp for faster response, and a real CRM (HubSpot, Pipedrive) in place of Sheets if volume grows.
- **Personal data.** The sheet holds names, emails and messages. Restrict sharing and follow your privacy obligations.

---

## Author

**ZS ROYAL ENGINEERING**: AI Automation
