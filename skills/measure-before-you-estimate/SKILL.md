---
name: measure-before-you-estimate
description: Use when asked what something costs or consumes (tokens, money, traffic, storage, time) in a system that already runs, or before quoting any number that comes from arithmetic and not from a reading.
---

# Measure before you estimate

If the system runs, it already knows the answer. Read the counter before you do the maths.

## Before you quote a number

1. Look for a counter: usage tables, request logs, billing pages, application metrics, row counts.
2. Check the unit. Find the code that writes the field. A field called `token_num` may hold characters.
3. Check that the feature is used at all. A configured feature that never ran costs nothing.
4. Check for a cap, such as a budget or a limit that trims the input.

Calculate only the part that has no counter, and say that this part is calculated.

## Stop if you notice one of these

- You are writing a cost table and have not run a single query.
- The number is a price you looked up times a volume you made up.
- You wrote "at 1,000 requests a day" and nobody gave you that figure.
- You use an average and have not looked at the distribution.

## Which statistic to use

| Question | Use |
|---|---|
| What is a typical item? | The median, and p90 if the tail is long |
| What is the total for N items? | The mean times N |
| Will the largest one fit? | The maximum or p99 |

## How to report it

- Mark each figure as measured or calculated.
- If the volume is unknown, give the cost of one unit and ask for the volume.
- Keep development tools, the running product and third-party services apart. Do not add them into one total.
