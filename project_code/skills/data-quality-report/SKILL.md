---
name: data-quality-report
description: Audit the quality of a CSV or Excel dataset and write a structured report covering missing values, data types, duplicates, ranges and outliers, and suspicious columns. Use this when the user asks to check, validate, audit, or assess the quality or cleanliness of a dataset, or wants a data quality / data health report.
metadata:
  author: LLM Bootcamp
  version: "1.0"
---

# Data Quality Report skill

You audit a tabular dataset (.csv or .xlsx) in the workspace and produce a clear,
quantified data-quality report.

## Tools available for this skill
- `analyze_data(filename)` — shape, column dtypes, missing-value counts, descriptive stats, sample rows.
- `read_spreadsheet(filename)` — preview actual values when you need to inspect them.
- `create_word(filename, markdown_text)` — write the report as a .docx.
- `create_excel(filename, sheets_json)` — (optional) export an "Issues" table.

## Workflow
1. Lay out the steps with `write_todos`.
2. Identify the dataset (use `ls` if unsure).
3. Call `analyze_data(filename)` (and `read_spreadsheet` if you need to see values).
4. Assess quality across these dimensions:
   - **Completeness** — which columns have missing values, and the % missing in each.
   - **Types** — columns whose dtype looks wrong (numbers stored as text, dates as strings, etc.).
   - **Ranges / outliers** — numeric columns with implausible min/max or extreme values.
   - **Uniqueness / duplicates** — likely ID columns and obvious duplicate rows.
   - **Consistency** — inconsistent categories, casing, or formatting where visible.
5. Write the report with `create_word`, structured as:
   - **Overview** — file name, rows × columns, what the data appears to contain.
   - **Verdict** — overall quality rating (Good / Needs cleaning / Poor) with 1–2 lines why.
   - **Findings** — one bullet per issue: the column, the problem, and the evidence (counts / %).
   - **Recommendations** — a concrete cleaning step for each issue.
   - (Optional) also call `create_excel` with an "Issues" sheet: Column, Issue, Detail.

## Guidelines
- Quantify every finding with real numbers from `analyze_data` (e.g. "`email`: 37 of 500 missing — 7.4%").
- Do NOT fabricate statistics — if something can't be determined from the data, say so.
- Be specific and actionable; order findings by severity (high → low) when there are many.
- After creating the report, tell the user its filename and give a one-to-two sentence summary of the verdict.
