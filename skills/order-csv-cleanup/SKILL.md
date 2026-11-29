---
name: order-csv-cleanup
description: Use this skill to check and clean a messy order or product CSV, producing a cleaned copy, a change log of every edit, and a list of cells that need human review.
---

> **Sample project.** This skill is an example piece of work, not a service delivered to a real customer. All data in the example is fictional.

# Order CSV cleanup

## When to use

- You have an order or product export in CSV format with inconsistent formatting.
- You want it cleaned in a careful, traceable way before importing it into your store or helpdesk, or before reporting on it.
- You need to see every change that was made, not only the final result.

**Privacy warning:** do not paste real customer data (names, emails, phone numbers, addresses) into any public place, shared chat, or tool you are not allowed to use for customer data. Use a test copy or remove personal data first if you are not sure.

## Inputs I need from you

1. **The CSV file or its contents.**
2. **Required fields**: which columns must never be empty (for example order ID, date, email, total).
3. **Target formats**: for example date as YYYY-MM-DD, amounts with two decimals and a dot as decimal separator, one currency code per row.
4. **Rules for doubtful cases**, if you have any (for example "dates like 03/04/2026 are day first").

If target formats are not given, I will propose them and ask you to confirm before changing anything.

## Steps

Work on a copy. Never change the original file.

1. **Leading and trailing spaces**: trim them in every cell.
2. **Letter case**: make case consistent where the meaning does not change (for example emails in lowercase, country names in one spelling). Do not change case inside product names or codes unless asked.
3. **Dates**: convert all dates to the target format. If a date can be read in more than one way and no rule was given, mark it REVIEW.
4. **Amounts and currency**: use one decimal separator and two decimals; move currency symbols or codes into a separate currency column. If the currency cannot be determined, mark it REVIEW.
5. **Emails**: check the basic format (one "@", a domain with a dot, no spaces). Do not guess a fix for an invalid email; mark it REVIEW.
6. **Phone numbers**: check that they use one consistent format. Do not add or guess country codes; mark unclear numbers REVIEW.
7. **Empty required fields**: do not fill them in. List each one in the REVIEW list.
8. **Duplicate order IDs**: if two rows are exactly the same, keep the first and log the removal. If they share an order ID but differ in any other field, keep both and mark them REVIEW.
9. Record every change in the change log as you make it.

## Output format

1. **Cleaned CSV**, delivered as a separate copy (for example `orders_cleaned.csv`), with the same columns plus any new column (such as `currency`).
2. **Change log** as a table:

| Row | Column | Old value | New value | Reason |
|---|---|---|---|---|

3. **REVIEW list**: every cell or row that was not changed because it needs a person to decide, with the reason.

## Rules

- Never change data silently. Every change appears in the change log.
- If you are not sure about a value, do not change it. Mark it REVIEW and explain why.
- Never overwrite the original file. Always deliver the cleaned data as a separate copy.
- Do not invent missing values (emails, dates, amounts, phone numbers).
- Do not delete rows except exact duplicates, and log each deletion.
- Row numbers in the change log refer to the original file (header = row 1).
- Remind the user not to paste real customer data into public places.

## Example (fictional data)

**Input (`orders.csv`, fictional):**

```
order_id,customer,email,date,total
#1001, jane doe ,JANE.DOE@EXAMPLE.COM,2026-03-02,"$49,90"
#1002,John Smith,john.smith@example,02.03.2026,120.00 EUR
#1001, jane doe ,JANE.DOE@EXAMPLE.COM,2026-03-02,"$49,90"
#1003,Alex Roe,,03/04/2026,15
```

**Rules given:** dates as YYYY-MM-DD; dates with dots are day first; amounts with a dot and two decimals; email and date are required. No rule was given for dates with slashes.

**Cleaned CSV (`orders_cleaned.csv`):**

```
order_id,customer,email,date,total,currency
#1001,Jane Doe,jane.doe@example.com,2026-03-02,49.90,USD
#1002,John Smith,john.smith@example,2026-03-02,120.00,EUR
#1003,Alex Roe,,03/04/2026,15.00,
```

**Change log:**

| Row | Column | Old value | New value | Reason |
|---|---|---|---|---|
| 2 | customer | " jane doe " | Jane Doe | Trimmed spaces, consistent case |
| 2 | email | JANE.DOE@EXAMPLE.COM | jane.doe@example.com | Emails in lowercase |
| 2 | total | $49,90 | 49.90 (currency USD) | One decimal format; currency in its own column |
| 3 | date | 02.03.2026 | 2026-03-02 | Target date format (rule given: dotted dates are day first) |
| 3 | total | 120.00 EUR | 120.00 (currency EUR) | Currency in its own column |
| 4 | (row) | duplicate of row 2 | removed | Exact duplicate of order #1001 |
| 5 | total | 15 | 15.00 | Two decimals |

**REVIEW list:**

- Row 3, email "john.smith@example": domain has no dot, so the address looks invalid. Not changed.
- Row 5, email: required field is empty. Not filled in.
- Row 5, date "03/04/2026": could be 3 April or 4 March. No rule given, so not changed.
- Row 5, currency: no currency shown in the original value. Left empty.
