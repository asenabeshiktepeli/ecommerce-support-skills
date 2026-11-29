---
name: order-status-reply
description: Use this skill to draft a reply to a "Where is my order?" message, using only the order status, tracking details and delivery estimate you provide.
---

> **Sample project.** This skill is an example piece of work, not a service delivered to a real customer. All data in the example is fictional.

# Order status reply

## When to use

- A customer asks where their order is, when it will arrive, or why it has not arrived yet.
- You have the order status from your store and the tracking information from the carrier.
- You want a short, factual reply draft that a person can check and send.

## Inputs I need from you

1. **Order status**: for example "paid, not shipped yet", "shipped", "out for delivery", "delivered", "returned to sender".
2. **Tracking details**: carrier name, tracking number and tracking link, and the latest tracking event with its date, if available.
3. **Estimated delivery date**: the estimate you have, and where it comes from (your store or the carrier).
4. **Customer message**: the full message from the customer.
5. Optional: the customer's first name, the order number, and the date the order was placed.
6. **Next step you can offer:** what the store will actually do next (for example, contact the carrier), if you want it in the reply.

I only use the information you give me. Anything missing goes into the "missing info" list instead of the reply.

## Steps

1. Read the customer message and note what they are asking: location, date, or a delay.
2. Compare the order status and tracking details with the estimated delivery date.
3. Decide whether the order is on time or delayed, based only on the dates you gave me.
4. Draft the reply:
   - **On time**: confirm the status, share the tracking link, and give the estimate you provided.
   - **Delayed**: first apologise, then state the known facts (latest tracking event and date), then give the next step (what you will do, or when the customer should contact you again).
5. List any information that is missing for a complete reply.
6. Check the draft against the rules below and keep it to about 100 words.

## Output format

```
<reply draft, about 100 words or fewer>

Missing info:   (only if something is missing)
- <item that is missing and why it matters>
```

## Rules

- Never invent a delivery date, a tracking number, a tracking link, or a carrier event. If you do not have it, leave it out of the reply and list it under "Missing info".
- For a delay: apology first, then the known facts, then the next step. Do not guess the cause of the delay.
- Do not promise a refund, a replacement, or compensation unless you were told the store offers it in this case.
- Keep the reply to about 100 words and in plain language.
- Use the customer's name and order number only if you were given them.
- Do not blame the carrier or the customer; describe what the tracking shows.

## Example (fictional data)

**Order status:** shipped.
**Tracking details:** Example Post, tracking number EX123456789, latest event "in transit, arrived at regional hub" on 3 March.
**Estimated delivery date:** 4 March (from the carrier). Today is 7 March.
**Customer message:** "Hello, my order #1001 was supposed to arrive on the 4th and it's still not here. Where is it? - Jane Doe"
**Next step you can offer:** the store will contact the carrier and update the customer by email.

**Output:**

```
Hi Jane,

I'm sorry your order #1001 has not arrived yet, and thank you for your patience.

The tracking shows that your parcel (Example Post, EX123456789) arrived at the regional hub on 3 March and is still in transit. The original estimate was 4 March, so it is running late.

We will contact the carrier about your parcel and update you by email.

Best regards,
Example Store Support
```

```
Missing info:
- Tracking link: not provided, so it is not included in the reply.
- New delivery estimate: the carrier has not given one; confirm before promising a date.
```
