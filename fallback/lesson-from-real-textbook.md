---
title: "2.1 Why JOINs Matter"
---

# M2I1: Why JOINs Matter

*Real questions cross tables*

Module 2, lesson 1; the video runs about 6 min. This is the instructor's script for the recorded concept video, so the video is the primary version and this page is its text.

This video is the framing for our work on JOINs. Before we touch the syntax, I want to spend five minutes telling you why JOINs are probably the single most important SQL skill you'll learn in this entire course.


## One Sentence, Many Tables

Real analyst questions have a shape. The question is one sentence. The data lives across many tables. That gap — between the question your stakeholder asks and the tables your answer comes from — is what we're going to close this week.


## The Question Your Stakeholder Asks

Here's an example. A regional category manager at a national retailer comes to you with a question:

"Why is this product selling well in Atlanta but not in Phoenix?"

Take a moment. That's one sentence. Sounds like one query, right?

But unpack it. The question touches products. Stores. Sales. Dates. Regions. Five pieces of data.

And in any real data warehouse — those five pieces are almost never in one table. They're in five. Sometimes more.


## Real-World Example

Let me make this concrete. Walmart is one of the biggest data shops on the planet — they've been doing analytics on this kind of question for over thirty years. A category buyer at Walmart manages thousands of products across thousands of stores.

A question about one product's regional performance touches five tables. A question about a whole category — your query is touching, essentially, the entire warehouse.

This is what working analyst questions actually look like. It's not the textbook one-table [SELECT](../../glossary.md#select "SELECT names which columns come back in the result, and is the shortcut for all of them.") you started with. It's combining tables, every day, all day.

When a Walmart job posting says "strong SQL required" — what they actually mean is JOINs. That's the load-bearing skill.


## The Skill That Gets You Hired

So here's what I want you to internalize. A working analyst spends most of their day doing one thing.

Combining tables. Every dashboard you've ever seen — built on JOINs. Every report. Every KPI. Every retention chart your CFO watches. The data was always in the system. The information your stakeholder wants — it exists. JOINs are what make it answerable.

The gap between "I can write a SELECT" and "I can actually do this job" — that gap is JOINs.


## The Pitfall

Now here's the part that catches people off guard.

JOINs come in flavors. INNER. LEFT. RIGHT. FULL. They look almost identical in the code — a few different keywords. But they produce very different answers. And that's a trap I see junior analysts fall into all the time.


## Same Query, Different Answers

Let me show you a real scenario. A loyalty-program team — same retailer — comes to you with a simple question:

"On average, how many orders did each of our members place last month?" Sounds simple. You'd JOIN your members table to your orders table and average it out.

But — reach for the wrong JOIN type, an [INNER JOIN](../../glossary.md#inner-join "INNER JOIN keeps only the rows that match on both sides and drops the unmatched rows without a warning."), and you silently drop every member who didn't order at all. Now your average is taken only over the members who did order. It comes out way too high.

The query runs. A number comes back — and it's believable.

And then the team builds next quarter's offers around that inflated number — before anyone catches that the JOIN quietly dropped every inactive member. That's the actual pattern. Bad JOINs don't crash the query — they ship a wrong number that someone makes a decision on.


## Where SQL Bugs Come From

So I want to reframe what "good SQL" actually means.

When learners start, they think SQL bugs are syntax errors. Typos. Missing semicolons. The compiler complains, they fix it, they move on.

In real work, that's almost never where queries break. They break on JOIN type. They break on the wrong [join key](../../glossary.md#shared-key "The one column two tables have in common, such as the member id, which a JOIN uses to line the tables up and stitch matching rows into one wider row."). They break on missing data you didn't know was missing — because the JOIN silently dropped rows that didn't have a match.

So the skill we're building this week — it's not about memorizing JOIN syntax. The syntax is the easy part. It's about developing the instinct, every time you write a JOIN, to ask: "Am I getting back what I think I'm getting back?"

And here's why that instinct matters more now, not less. Ask an AI to write that loyalty-program query and it'll hand you a JOIN in one second — clean, confident, and it runs. But the AI doesn't know whether you needed those inactive members in the average or not. It can't tell you the number is inflated. Producing the query stopped being the hard part. Knowing whether you can trust it — that's the part that's yours.

You'll hear this same idea in every module: AI helps you generate. You decide.


## By the End of This Week

Here's what you'll have by the end of this work block.

Multi-table queries running on your team's chosen dataset. The instinct to pick the right JOIN type for the question you're asking. A habit of [sanity-checking the row count](../../glossary.md#habit-count-rows "Check the row count before and after every JOIN, because a count that drops or balloons when you did not expect it means the join excluded or duplicated rows.") before you trust the answer. And — this is the bigger deal — you'll be ready for your first project pitch, where you tell your stakeholder which 3 to 5 questions your team is going to spend the rest of the course answering.

Remember — the questions you frame in that pitch are the questions you'll spend the rest of the course answering. Look back at those questions. Almost every one of them is going to cross multiple tables. JOINs are how you get there.


## A SELECT Answers a Question About One Table

So — the headline for the week:

A SELECT answers a question about one table. A JOIN answers a question about your business.

Next video — the Core Concept piece on this topic — we'll walk through the JOIN anatomy. INNER, LEFT, RIGHT, FULL — visualized. And we'll talk about [GROUP BY](../../glossary.md#group-by "GROUP BY collapses rows that share a value into one row per group, and every column you select must be either the grouped column or an aggregate.") and [aggregate functions](../../glossary.md#aggregate-functions "An aggregate function turns each group of rows into one number: COUNT how many, SUM the total, AVG the average, and MIN and MAX the smallest and largest."), because once you can combine tables, you're going to want to summarize them. See you there.

