---
name: excel-finance
description: Excel 数据整理、费用汇总、财务测算、表格核算、分类统计与金额核对技能。Use when the user asks to “汇总这个表”, “重新计算”, “生成费用明细”, “核对金额”, “做财务分析”, or otherwise needs Excel or spreadsheet-based financial cleanup, reconciliation, categorization, subtotaling, total checking, or analysis.
---

# Excel Finance

Use this skill to process Excel or spreadsheet data for financial summaries, expense details, recalculation, reconciliation, categorized statistics, and finance-oriented analysis.

## Core Rules

- Protect the source file first. Before editing, either create a backup copy or explicitly state that the original file will not be modified and that results will be written to a new file.
- Prefer reproducible calculations over manual arithmetic. When files are available, use structured tools such as Python, pandas, and openpyxl when possible.
- Treat all amounts as auditable financial data. Do not silently drop, round, merge, or reinterpret numbers.
- Preserve the original rows and key fields unless the user explicitly asks to clean or remove them.
- Do not invent missing amounts, dates, categories, invoice numbers, departments, or counterparties.
- If required columns or business rules are unclear, infer cautiously from headers and sample rows, then state the assumption or ask a concise question if the risk is material.

## Workflow

1. Confirm file safety.
   - If modifying a workbook, save a backup copy before writing changes.
   - Prefer creating a new output workbook containing the processed results.
   - Tell the user which approach is used.

2. Inspect the workbook structure.
   - Identify sheets, header rows, merged cells, hidden rows or columns when relevant, formulas, and existing totals.
   - Locate and verify the header row before reading data.
   - Check for duplicate headers, blank headers, multi-line headers, and subtotal rows mixed into detail data.

3. Identify required columns.
   - Check amount columns, including names such as `金额`, `费用`, `支出`, `收入`, `单价`, `数量`, `税额`, `含税金额`, `未税金额`, `合计`.
   - Check date columns, including names such as `日期`, `发生日期`, `报销日期`, `付款日期`, `入账日期`.
   - Check category columns, including names such as `分类`, `费用类别`, `科目`, `部门`, `项目`, `供应商`, `客户`, `用途`.
   - Normalize obvious header variants only after preserving the original field names in the output or notes.

4. Clean and prepare data.
   - Convert amount fields to numeric values carefully, handling commas, currency symbols, blanks, negative numbers, parentheses, and text-formatted numbers.
   - Parse dates without changing the user's intended date format in final presentation.
   - Flag blank categories, invalid dates, non-numeric amounts, duplicated records, and rows excluded from calculations.
   - Keep a row-level trace back to the original sheet and row number whenever possible.

5. Recalculate and reconcile amounts.
   - For any task involving money, verify row-level amounts and recompute totals from detail rows.
   - Compare computed totals with existing workbook totals or user-provided totals when available.
   - Check category subtotals against the grand total.
   - If formulas exist, compare displayed formula results with recalculated values when practical.
   - Use exact or currency-appropriate precision. State the rounding rule when rounding is applied.

6. Produce required outputs.
   - Include a detail table with cleaned rows, original key fields, normalized amount/date/category fields, and notes for anomalies.
   - Include a categorized summary table grouped by the relevant category fields.
   - Include a grand total.
   - For finance analysis requests, add concise observations on major categories, unusually large items, missing data, and reconciliation status.

7. Explain differences.
   - If numbers do not match, report the difference amount and likely reason.
   - Common reasons include excluded subtotal rows, blank or invalid amount cells, duplicate records, negative adjustments, hidden rows, filtered-out rows, formula errors, rounding differences, or inconsistent category mapping.
   - Do not force totals to match by changing source values.

## Output Format

When returning results in chat, include:

- Source protection note: backup created or original not modified.
- Inspection summary: sheets processed, detected header row, amount/date/category columns.
- Detail table: enough rows or a saved workbook location when the table is large.
- Categorized summary table.
- Grand total.
- Reconciliation result: matched or mismatched, with difference and reason.
- Data quality notes: missing categories, invalid dates, non-numeric amounts, duplicates, excluded rows.

When producing an Excel workbook, use clear sheet names such as:

- `明细表`
- `分类汇总表`
- `总计`
- `差异说明`

## Tool Guidance

- Use pandas for reading, cleaning, grouping, subtotaling, and reconciliation when the environment supports it.
- Use openpyxl when preserving workbook formatting, formulas, multiple sheets, or writing styled output workbooks matters.
- Use Excel formulas only when the user needs formulas visible in the workbook; otherwise prefer computed values with an audit note.
- If Python is unavailable, use any reliable spreadsheet-capable tool available in the environment, but keep the same validation and reconciliation steps.

## Cautions

- Do not overwrite the only copy of a user workbook.
- Do not assume the first row is the header if the sheet contains titles, notes, or merged cells above the table.
- Do not include existing subtotal or total rows in detail-level aggregation unless explicitly intended.
- Do not treat text that looks like a number as valid until conversion succeeds.
- Do not hide mismatches. Surface them clearly and explain the most likely cause.
