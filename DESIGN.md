# Design Document

Use this document to explain your thinking. We read this alongside your code, it's an important part of the submission. Aim for 1-2 pages.

## Schema Design

What's your data model? Why did you structure it this way? How does it guarantee that any chunk of content can be traced back to its exact source?

## Chunk Granularity

How did you define a "citable unit"? What trade-offs did you consider (paragraph vs. sentence vs. table-aware vs. fixed-size)? What does your choice break down on?

## Parsing Challenges

What was hard about parsing the 10-Ks? Which filings were messier than others? What does your parser not handle well, and what would you do about it?

## Scale Considerations

What breaks if we have 10,000 companies with 10 years of filings each? Storage, ingestion throughput, search latency, schema choices, anything else. What would you change?

## What You'd Add

With another 3 hours, what's the first thing you'd improve? Why?

## Product Perspective

Imagine an analyst using this system to write an investment memo, where every claim must be cited. What's the most impactful feature or improvement you'd build for them? (1-2 sentences is fine.)
