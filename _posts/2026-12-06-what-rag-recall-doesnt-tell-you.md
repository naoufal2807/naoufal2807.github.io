---
title: "A recall number tells you less than it sounds like it does"
---

Retrieval-augmented generation gets evaluated with a few standard numbers — recall, precision, latency — and it's tempting to treat whichever one looks best as the headline. I did this myself on an early RAG project over scientific literature, built with FAISS and ChromaDB. The retrieval efficiency gain looked good in isolation: 30% faster retrieval, with a metadata enrichment pass that improved downstream precision by 25%.

What that number doesn't tell you is *where* the system still fails.

A recall or precision figure is an average over a test set. It says nothing about which categories of queries it was computed on, how those queries were chosen, or whether the hard cases — ambiguous phrasing, documents with overlapping terminology, questions that need two sources combined — are represented at all. A RAG system can post a strong aggregate number while still failing consistently on exactly the queries a real user is likely to ask, if those queries are underrepresented in the eval set.

The metadata enrichment step mattered more in practice than the retrieval speed-up, because it changed *what kind of mistake* the system made. Before enrichment, the retriever would sometimes return a document that was topically related but not actually responsive — correct embedding neighborhood, wrong answer. Enrichment gave the retriever more structured signal to disambiguate those neighbors, which is a precision problem, not a speed problem. Framing it only as "30% faster" would have missed that the real gain was in which documents got surfaced at all.

The practical habit I've kept from this: before quoting a recall or precision number, ask what failure mode it's actually measuring, and look at a sample of the misses, not just the aggregate. A system that's fast and wrong is not an improvement over one that's slow and right — and a single metric rarely tells you which one you've built.
