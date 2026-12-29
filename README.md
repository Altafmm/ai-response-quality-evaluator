# AI Response Quality Evaluator

A reusable AI skill for evaluating AI-generated responses using a structured five-dimension quality assurance rubric.

## What This Skill Does

The AI Response Quality Evaluator reviews an original user prompt and an AI-generated response to identify factual errors, missing requirements, unsupported claims, and instruction-following issues.

It evaluates responses across five dimensions:

1. Instruction Following
2. Relevance
3. Factual Accuracy
4. Completeness
5. Clarity

The skill produces a structured QA report containing scores, a requirement ledger, issue severity counts, a final verdict, and recommended corrections.

## When to Use

Use this skill when reviewing AI-generated answers, auditing response quality, checking instruction compliance, or identifying factual and completeness issues.

## Real Test Example

### Original User Prompt

Calculate the total cost of 4 notebooks at ₹65 each and 3 pens at ₹20 each. Show the calculation and final total.

### AI-Generated Response

The cost of 4 notebooks is ₹260. The cost of 3 pens is ₹80. Therefore, the total cost is ₹340.

### Actual Evaluation Result

**Final Verdict:** Needs major revision

**Overall Score:** 4.0/5

**Factual Accuracy:** 2/5

**Identified Errors:**
- Incorrect pen cost: 3 × ₹20 = ₹60, not ₹80.
- Incorrect total: ₹260 + ₹60 = ₹320, not ₹340.

**Recommended Corrected Response:**

Cost of 4 notebooks = 4 × ₹65 = ₹260.

Cost of 3 pens = 3 × ₹20 = ₹60.

Total cost = ₹260 + ₹60 = **₹320**.

The skill correctly identified the mathematical errors and applied a major-error override despite the relatively high numerical average.

## Testing and Refinement

The skill was tested using fresh ChatGPT sessions.

### Test 1 — Calculation Error
Detected incorrect arithmetic and an incorrect final answer.

### Test 2 — Missing Information
Identified omitted causes, examples, and government measures in an incomplete explanation of inflation.

### Test 3 — Unsupported Factual Claims
Flagged unsupported unemployment statistics, missing reference periods, and unreliable source claims.

### Improvements Made After Testing
- Standardized final verdict labels.
- Added critical and major factual-error overrides.
- Improved accuracy scoring safeguards.
- Added deterministic requirement counting.
- Added exact severity reconciliation.
- Strengthened consistency checks.

## Installation

1. Download this repository or its ZIP archive.
2. Locate the `ai-response-quality-evaluator` skill folder.
3. In ChatGPT, open Plugins > Skills.
4. Use the available Add or Upload option.
5. Upload or install the skill folder as supported by your environment.
6. Select the skill in a new chat and provide the original prompt and AI response.

Skill availability and installation options may vary by account or workspace.

## Skill File

[View SKILL.md](ai-response-quality-evaluator/SKILL.md)

## Project Purpose

Created as part of the Handshake AI mission, "Turn a Repeat Task Into a Shareable AI Skill".
