---
name: refund-return-reply
description: Use this skill to draft a short, polite reply to a customer's refund, return or exchange request, based only on the store's own return policy.
---

> **Sample project.** This skill is an example piece of work, not a service delivered to a real customer. All data in the example is fictional.

# Refund and return reply

## When to use

- A customer asks to return an item, exchange it, or get their money back.
- You have the store's return policy and want a reply draft that follows it.
- You want the draft to flag anything the policy does not clearly cover, so a person can decide.

Do not use this skill to decide on a refund. It only prepares a draft for a person to check and send.

## Inputs I need from you

1. **Return policy**: paste the store's current return and refund policy as text.
2. **Customer message**: the full message from the customer.
3. **Order date**: the date the order was placed or delivered (say which one).
4. **Item condition**: what you know about the item (unused, opened, damaged on arrival, wrong size, and so on).
5. Optional: the customer's first name and the order number, if you want them in the reply.

If any of items 1 to 4 is missing, I will ask for it before drafting.

## Steps

1. Read the policy and note the rules that apply: return window, item condition, who pays return shipping, refund or exchange options, and how a refund is paid.
2. Read the customer message and identify the request: return, exchange, refund, or a question about one of these.
3. Compare the request with the policy, using the order date and item condition.
4. Decide which case applies:
   - **Clearly covered**: the policy gives a clear answer.
   - **Unclear**: the policy is silent, vague, or open to more than one reading.
   - **Not covered**: the request falls outside the policy (for example, outside the return window).
5. Draft a reply that thanks the customer, states what the policy allows in plain words, and gives the next step.
6. If the case is unclear, add a "NEEDS HUMAN CHECK" note above the draft that says exactly what must be confirmed.
7. Check the draft against the rules below and keep it to about 120 words.

## Output format

```
NEEDS HUMAN CHECK: <what must be confirmed, and why>   (only if needed)

Subject: <short subject line>

<reply draft, about 120 words or fewer>
```

## Rules

- Do not promise anything the policy does not state: no extra refunds, free return shipping, store credit or exceptions unless the policy says so.
- Never invent a refund amount, a refund date, or a processing time. If the policy gives a time frame, quote it; if not, leave it out.
- If the policy is unclear or does not cover the case, put "NEEDS HUMAN CHECK: ..." above the draft instead of guessing.
- Do not blame the customer. Describe the policy, not the customer's mistake.
- Keep the reply to about 120 words. One request, one clear next step.
- Use the customer's name and order number only if you were given them.
- Do not mention internal notes, other customers, or how decisions are made inside the store.

## Example (fictional data)

**Return policy (pasted):**
"Example Store accepts returns of unused items within 30 days of delivery. The customer pays return shipping unless the item arrived damaged or was the wrong item. Refunds go back to the original payment method after the return is received and checked."

**Customer message:**
"Hi, I ordered a lamp (order #1001) but it doesn't fit my desk. It's still in the box. Can I send it back? - Jane Doe"

**Order date:** delivered 12 days ago.
**Item condition:** unused, in original box.

**Output:**

```
Subject: Your return for order #1001

Hi Jane,

Thank you for getting in touch, and sorry the lamp did not work out for your desk.

Because the lamp is unused and still within 30 days of delivery, you can return it. Return shipping is paid by the customer for this kind of return. Once we receive the lamp and check it, the refund will go back to your original payment method.

Please reply to this email and we will send you the return address and the steps to follow.

Best regards,
Example Store Support
```

No human check is needed here: the policy covers this case clearly.
