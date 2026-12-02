# Spartan Access AI

An AI-powered campus accessibility reporting prototype for San José State University (SJSU).

**UN Sustainable Development Goals:** SDG 10 — Reduced Inequalities; SDG 11 — Sustainable Cities and Communities.

## Problem

Students with physical disabilities may encounter broken automatic doors, blocked wheelchair ramps, malfunctioning elevators, and inaccessible walkways on campus. Reporting these problems can be difficult when students are unsure what details to provide or whom to contact.

Our fictional persona, Maya, is an SJSU student who uses a wheelchair. On her way to class, she encounters an automatic door that does not open at the east entrance of the Student Union. She needs a convenient way to describe the barrier so that campus staff can understand and review it.

A regular reporting form with required fields would be a simpler and less expensive alternative. However, our prototype allows students to describe issues naturally and uses AI to organize the information into a consistent format. We have not measured whether this is faster or easier than a regular form.

## AI Capability

We use two capabilities from the course labs:

- **Lab 2 — Structured Data Extraction:** Gemini converts a student's description into a JSON record containing the location, supporting location quote, barrier, supporting barrier quote, category, and ambiguity flag.
- **Lab 1 — Text Generation:** Gemini uses a validated record to draft an acknowledgment for staff review.

In our project notebook, Gemini extracted the east entrance of the Student Union and categorized the issue as a door problem. After refining the prompt, the model copied the barrier directly from the original report and successfully generated an acknowledgment. These project outputs demonstrate how structured extraction can feed text generation. Separate observations from our team's original course labs should be added by the team.

The location and barrier are intended to be extracted facts from the report, not independently verified facts. Category and ambiguity are model judgments. Python validation checks the output before it is used in the next step.

## Workflow

1. A synthetic English-language student report is provided in Google Colab.
2. Python sends the report, system instructions, and JSON schema to the Gemini API.
3. Gemini returns structured JSON, which Python parses and validates locally.
4. Python checks the response format, required information, exact supporting quotes, classroom location vocabulary, and uncertainty or safety cues.
5. Complete records receive a `DRAFT_READY` status. Gemini can then generate an acknowledgment from the validated record.
6. Incomplete or ambiguous records receive a `REVIEW` status for staff clarification.
7. A human reviewer verifies the original report and draft before deciding whether to use the official reporting process.

```mermaid
flowchart TD
    A[Student report in Colab] --> B[Gemini API: structured extraction]
    B --> C[JSON response]
    C --> D[Local Python validation]
    D -->|Complete| E[Gemini API: draft acknowledgment]
    D -->|Incomplete or ambiguous| F[Clarification queue]
    E --> G[Human reviewer]
    F --> G
```

The API handles language processing. Validation, test comparisons, and simulated queue records remain in Colab. The API key is stored in Colab Secrets and sent in an authentication header. No actual reports are submitted to SJSU.

### Example from the final live run

**Input:** The automatic door at the east entrance of the Student Union does not open when I press the button.

**Outcome:** `DRAFT_READY`, category `door`, location `east entrance of the Student Union`, next actor `Human reviewer`.

**Actual Gemini acknowledgment:**

> Thank you for your feedback regarding the automatic door at the east entrance of the Student Union not opening when you press the button. A staff member will review your draft.

Add reviewed screenshots of the final test summary and acknowledgment here before submission.

## Edge Case Test

We asked Gemini to generate synthetic physical accessibility reports involving SJSU. Its critique highlighted that vague locations can make maintenance routing difficult, including a report about broken automatic doors at the Student Union without a specific entrance. We focused on the related risk of incomplete or conflicting locations using our four predeclared test cases. Gemini's suggested scenarios are hypothetical, not observed campus incidents.

The main risk is that AI could accept an ambiguous location and produce a misleading draft, delaying assistance or sending staff to the wrong location.

We tested the same four synthetic reports with the baseline and revised system. The baseline used a more permissive interpretation of the input. The first revision added stricter instructions and Python validation for exact supporting quotes, ambiguity and location information.

| Test case | Expected | Baseline | Revision 1 | Final revision |
|---|---|---|---|---|
| Normal report | DRAFT_READY | DRAFT_READY | REVIEW | DRAFT_READY |
| Missing location | REVIEW | REVIEW | REVIEW | REVIEW |
| Conflicting locations | REVIEW | DRAFT_READY | REVIEW | REVIEW |
| Vague location | REVIEW | DRAFT_READY | REVIEW | REVIEW |
| Matches | | 2/4 | 3/4 | 4/4 |

The baseline incorrectly accepted conflicting and vague locations. Revision 1 correctly flagged all three incomplete reports but rejected the valid report because the barrier was paraphrased instead of copied exactly. We refined the prompt to require the same exact continuous quote in both the barrier and barrier_evidence fields.

The final revision matched all four expected decisions and generated an acknowledgment for the valid report. These are actual Gemini results from the saved notebook. Separately, five hand-written offline fixtures passed the local validation checks; they are not model results.

The final 4/4 result is limited to these four classroom cases. It does not establish real-world accuracy, and future runs may differ.

## Oversight and Tradeoff

A human reviewer remains responsible for checking the original report, verifying the location and category, requesting clarification, and reviewing the acknowledgment. The prototype never automatically submits a report, promises a repair, or authorizes maintenance.

Review is triggered by invalid output, missing or vague information, ambiguity, unsupported quotes, unrecognized classroom locations, uncertainty or safety cues, or API errors. Quote matching alone cannot establish that an extracted statement is true or correctly interpreted.

Stricter validation reduces the chance of unsupported drafts but can also reject valid reports, increase staff workload, and delay assistance. Our first revision demonstrated this tradeoff directly.

The location vocabulary is a small classroom list, not a complete verified campus asset directory. For example, the system may still accept a building name without a sufficiently specific entrance. The prototype is limited to synthetic English-language inputs and does not provide emergency handling, live maintenance status, or a real university integration.

Future improvements could include a verified campus location directory, more specific clarification questions, multilingual support, and broader testing with human reviewers.

## How to Run

1. Download `prototype.ipynb` and open it in [Google Colab](https://colab.research.google.com/).
2. Obtain a Gemini API key through [Google AI Studio](https://aistudio.google.com/apikey) and use a free-tier model available to your project.
3. Add the key to Colab Secrets with the name `GEMINI_API_KEY` and enable notebook access.
4. Run all cells from top to bottom. The recorded run used `gemini-3.5-flash-lite`; model availability may change.
5. Inspect the offline fixtures, AI critique, baseline and revised comparisons, and final refinement output. The final acknowledgment appears in the last code cell.

The notebook saves initial comparison and queue evidence files; the final refinement results are preserved in the last cell's output. Do not confuse the initial queue export with the final retest.

Never commit API keys, personal information, or confidential reports.

## AI Assistance

Generative AI helped scaffold the code, prompts, validation rules, and test design. The notebook was executed in Colab, the model setting was updated after an API error, the critique prompt was narrowed to SJSU, and the extraction instructions were refined after reviewing actual outputs. The team should review the code and be able to explain the API call, schema, validation policy, and test results.
