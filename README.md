
# AI Response Quality Evaluator

A reusable AI skill for evaluating AI-generated responses using a structured five-dimension quality assurance rubric.

This skill helps AI evaluators, data annotators, quality assurance teams, developers, and researchers identify factual errors, missing requirements, unsupported claims, and instruction-following issues.

## What This Skill Does

AI Response Quality Evaluator accepts two primary inputs:

1. The original user prompt.
2. The AI-generated response being evaluated.

It generates a structured Quality Assurance (QA) report using consistent evaluation criteria, evidence-based findings, and actionable corrections.

### Five Evaluation Dimensions

1. **Instruction Following** — Checks whether the response follows the user's instructions.
2. **Relevance** — Evaluates whether the response directly addresses the original request.
3. **Factual Accuracy** — Identifies factual errors, unsupported claims, and verification limitations.
4. **Completeness** — Checks whether all mandatory requirements are sufficiently addressed.
5. **Clarity** — Evaluates readability, organization, and presentation.

Each dimension receives a score from 1 to 5 or N/A when appropriate.

## Key Features

- Structured five-dimension evaluation rubric.
- Evidence-based quality scoring.
- Identification of factual and calculation errors.
- Detection of unsupported or unverifiable claims.
- Requirement-by-requirement compliance analysis.
- Deterministic requirement counting.
- Consistent issue severity classification.
- Exact reconciliation between issue logs and summary counts.
- A single canonical final verdict.
- Critical and major error overrides.
- Actionable suggestions for improving responses.
- Self-contained instructions that do not depend on previous conversations.

## When to Use This Skill

Use this skill when you need to:

- Evaluate an AI-generated answer.
- Audit AI response quality.
- Check instruction-following compliance.
- Identify missing requirements.
- Verify mathematical calculations.
- Detect unsupported factual claims.
- Generate structured QA feedback.
- Review AI outputs consistently across multiple evaluation tasks.

## Standard QA Report

The skill produces a report containing:

1. QA Summary
2. Requirement Ledger and Coverage Counts
3. Five-Dimension Scorecard
4. Issue Log and Severity Reconciliation
5. Suggested Improvements and Corrections

The skill also documents verification limitations when supporting evidence is insufficient.

### Canonical Verdicts

The skill uses four final verdict labels:

- **Ready**
- **Needs minor edits**
- **Needs major revision**
- **Insufficient input**

Verified serious errors prevent a misleading positive verdict, even when the numerical average score is relatively high.

---

## Real-World Test Example

The following example was tested using the published SKILL.md instructions in a fresh ChatGPT session without logging in or selecting an installed skill.

### Original User Prompt

Calculate the total cost of 4 notebooks at ₹65 each and 3 pens at ₹20 each. Show the calculation and final total.

### AI-Generated Response

The cost of 4 notebooks is ₹260. The cost of 3 pens is ₹80. Therefore, the total cost is ₹340.

### Actual Evaluation Output

**Final Verdict:** Needs major revision

**Overall Quality Score:** 3.4/5

**Factual Accuracy:** 2/5

### Requirement Coverage

| Status | Count |
|---|---:|
| Fully Met | 1 |
| Partially Met | 1 |
| Missing | 2 |
| Unable to Determine | 0 |
| Total Applicable | 4 |

### Five-Dimension Scorecard

| Evaluation Dimension | Score |
|---|---:|
| Instruction Following | 3/5 |
| Relevance | 5/5 |
| Factual Accuracy | 2/5 |
| Completeness | 2/5 |
| Clarity | 5/5 |
| **Overall Average** | **3.4/5** |

### Issue Severity Summary

| Severity | Count |
|---|---:|
| Critical | 0 |
| High | 0 |
| Major | 1 |
| Minor | 0 |
| Verification Needed | 0 |
| **Total Issues** | **1** |

### Identified Issues

**Major — Incorrect calculation**

The AI incorrectly calculated the cost of three pens and consequently reported an incorrect final total.

The original answer also omitted explicit multiplication expressions requested by the user.

### Corrected Response

The cost of 4 notebooks is:

4 × ₹65 = ₹260

The cost of 3 pens is:

3 × ₹20 = ₹60

Total cost:

₹260 + ₹60 = **₹320**

**Final Answer: ₹320**

### Independent Test Result

The skill successfully:

- Identified the incorrect pen calculation.
- Corrected the final total.
- Evaluated the response across all five dimensions.
- Generated a requirement ledger.
- Produced consistent requirement counts.
- Matched issue severity counts to the issue log.
- Used one canonical final verdict.
- Provided actionable corrections.

The skill instructions were copied directly from the public GitHub repository and tested without relying on the previous conversation history.

This demonstrated successful standalone execution of the published instructions.

---

## Testing and Refinement Process

The skill was developed iteratively using fresh ChatGPT evaluation sessions.

### Test 1 — Mathematical Error Detection

**Scenario:** Incorrect calculations involving notebook and pen prices.

**Result:**
- Identified incorrect multiplication.
- Identified incorrect final total.
- Generated structured QA feedback.

**Issue discovered:**

The initial evaluation used inconsistent verdict labels in different parts of the report.

**Improvement:**

Updated SKILL.md to enforce a single canonical verdict and major factual-error overrides.

### Test 2 — Missing Information

**Scenario:** An incomplete AI explanation of inflation in India.

The original prompt required:
- Causes of inflation.
- Effects of inflation.
- Three real-world examples.
- Two government measures.

**Result:**

The evaluator identified missing explanations, examples, and policy measures.

**Issue discovered:**

The requirement summary did not clearly distinguish fully satisfied, partially satisfied, and missing requirements.

**Improvement:**

Added a deterministic requirement ledger with unique requirement IDs and explicit coverage counts.

### Test 3 — Unsupported Factual Claims

**Scenario:** An AI response supplied an unsupported unemployment statistic and made additional unverified claims.

**Result:**

The evaluator identified the unsupported assertions, missing reference period, missing source details, and verification requirements.

**Issue discovered:**

The severity summary incorrectly reported the number of Critical issues compared with the detailed issue log.

**Improvement:**

Updated SKILL.md to calculate severity totals directly from the issue log.

### Final Regression Test

After the improvements, the skill was tested again using an incomplete inflation explanation.

**Observed results:**

- Five evaluation dimensions were present.
- Requirement counts were internally consistent.
- Issue severity totals matched the issue log.
- The final verdict was consistent throughout.
- Recommended corrections were included.

A remaining limitation was observed: an illustrative example may need stricter treatment when the original prompt explicitly requests real-world examples.

---

## Independent GitHub Validation

The published SKILL.md was tested independently using the following process:

1. Opened the public GitHub repository in a private browser window.
2. Confirmed the repository could be accessed without GitHub authentication.
3. Copied the complete SKILL.md instructions.
4. Opened a fresh ChatGPT session without logging in.
5. Pasted the published instructions and an evaluation input.
6. Reviewed the generated QA report for consistency.

**Outcome:** The skill instructions generated a structured QA report without requiring an installed custom skill or previous conversation context.

This verifies that the published instructions are usable independently. It does not establish automatic skill triggering across every AI platform.

---

## Installation Instructions

### ChatGPT

1. Download the repository as a ZIP file.
2. Open ChatGPT on the web.
3. Navigate to **Plugins > Skills**.
4. Choose **Add > Upload from your computer**, if available.
5. Upload a ZIP containing the `ai-response-quality-evaluator` skill folder and its SKILL.md file.
6. Complete the installation process.
7. Open a new ChatGPT conversation.
8. Select **AI Response Quality Evaluator** from the available skills.
9. Provide an original user prompt and the AI response to evaluate.

Installation features may vary by account or workspace.

### Manual Usage

If skill installation is unavailable:

1. Open the SKILL.md file.
2. Copy its complete contents.
3. Paste them into a fresh AI conversation.
4. Provide the original user prompt and AI-generated response.
5. Ask the AI to follow the skill instructions exactly.

This manual approach was successfully tested with ChatGPT.

---

## Repository Structure

```text
ai-response-quality-evaluator/
├── README.md
└── ai-response-quality-evaluator/
    └── SKILL.md
```

## Skill File

[View the complete SKILL.md](ai-response-quality-evaluator/SKILL.md)

## Project Background

This project was developed for the Handshake AI mission:

**Turn a Repeat Task Into a Shareable AI Skill**

The purpose was to transform a repetitive AI response evaluation workflow into a reusable and shareable skill.

The project demonstrates:

- Practical AI quality evaluation.
- Reusable instruction design.
- Structured response assessment.
- Iterative testing and refinement.
- Error identification and correction.
- Public GitHub documentation.
- Independent execution of published AI instructions.

## Current Limitations

- Factual verification depends on the AI tool's access to reliable information and external sources.
- Automatic skill invocation can vary between tools and environments.
- Evaluation scores are rubric-based judgments and may vary for ambiguous inputs.
- Illustrative examples should not be treated as verified real-world events without evidence.
- Human review remains important for high-stakes evaluations.

## Future Improvements

Potential improvements include:

- Additional adversarial evaluation cases.
- Improved handling of factual uncertainty.
- More precise distinction between illustrative and documented examples.
- Expanded regression tests.
- Cross-platform installation and compatibility testing.

## Contributions

Suggestions, bug reports, and improvements are welcome.

Contributors can open a GitHub Issue or submit a Pull Request to recommend improvements to the evaluation rules.

## Project Status

**Version:** 3 — Tested and refined

**Status:** Public GitHub skill with successful independent instruction testing.

**License:** No license has been added yet.
