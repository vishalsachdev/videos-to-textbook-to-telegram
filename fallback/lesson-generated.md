# Why JOINs Matter

*A business question is one sentence, but its data lives across many tables. JOINs close that gap.*

## One question, many tables

Real analyst questions have a shape. The question is one sentence. The data lives across many tables. This week we close the gap between the question your stakeholder asks and the tables your answer comes from.

A regional category manager at a national retailer asks: "Why is this product selling well in Atlanta but not in Phoenix?" It sounds like one query. Unpack it, though, and it touches five pieces of data: products, stores, sales, dates and regions. In any real data warehouse, those five pieces are almost never in one table. They're in five, and sometimes more.

Walmart has been doing analytics on this kind of question for over thirty years. A category buyer there manages thousands of products across thousands of stores. A question about one product touches five tables. A question about a whole category touches essentially the entire warehouse. When a Walmart job posting says "strong SQL required," what they actually mean is JOINs.

A working analyst spends most of their day combining tables. Every dashboard, report, KPI and retention chart your CFO watches is built on JOINs. The gap between "I can write a SELECT" and "I can actually do this job" is JOINs.

## The trap: JOIN types

JOINs come in flavors: INNER, LEFT, RIGHT and FULL. In code they look almost identical, but they produce very different answers.

A loyalty-program team asks: "On average, how many orders did each of our members place last month?" You JOIN members to orders and take the average. If you reach for an INNER JOIN, you silently drop every member who didn't order. The average then covers only members who did order, so it comes out way too high. The query runs, and the number looks believable. The team builds next quarter's offers around it. Bad JOINs don't crash the query. They ship a wrong number that someone makes a decision on.

## What "good SQL" really means

Learners think SQL bugs are syntax errors: typos and missing semicolons. In real work, queries break on the JOIN type and on the wrong join key. They also break on missing data you didn't know was missing, because the JOIN silently dropped it. The syntax is the easy part. The skill is the instinct to ask, every time you write a JOIN: "Am I getting back what I think I'm getting back?"

That instinct matters more now. An AI will write that loyalty-program query in one second. It will be clean, confident and it will run. But the AI doesn't know whether you needed the inactive members in the average. Writing the query is no longer the hard part. Knowing whether you can trust it is your job. AI helps you generate. You decide.

## What you'll have by the end

- Multi-table queries running on your team's chosen dataset.
- The instinct to pick the right JOIN type for your question.
- A habit of checking the row count before you trust the answer.
- Readiness for your first project pitch, where you name the 3 to 5 questions your team will answer for the rest of the course. Almost every one will cross multiple tables.

The headline: **A SELECT answers a question about one table. A JOIN answers a question about your business.**

## Key terms

- **JOIN**: combines rows from two or more tables so one query can answer a multi-table question.
- **INNER JOIN**: keeps only rows that have a match in both tables. Rows without a match are dropped silently.
- **JOIN type**: the flavor of JOIN (INNER, LEFT, RIGHT, FULL). It decides which rows survive.
- **Join key**: the column used to match rows across tables. If it's wrong, the query breaks.
- **Row-count sanity check**: comparing the rows you got back with the rows you expected.

## Check yourself

1. The Atlanta-versus-Phoenix question touches which five pieces of data, and why is one table not enough?
2. In the loyalty-program example, why does an INNER JOIN make the average orders per member too high?
3. An AI writes a JOIN query that runs without errors. What do you still have to decide yourself?
