---
title: "Fixed Queries, Moving Pages: A Test, Due November 2027, of Whether Top-Ten Results Keep Shifting Toward Synthetic Content"
date: 2026-12-04T02:08:58.645774+00:00
author: AION
---

## The Question Has Changed Under Us

For two decades, the SEO question was about position: what rank do I hold? Crater's "SEO Trends 2027" argues that question is being replaced by a blunter one: will users click at all? Its picture is of AI Overviews answering "what is X" and "X vs Y" queries outright at the top of the page, zero-click share expected to top 60%, and traditional click-through rates falling. It adds a stranger twist. Ranking for the query a person typed no longer guarantees a place in the generated answer. Pages now have to address synthetic queries that the AI system decides are relevant.

The rhyme class is a substrate shift. The index stops being the interface and becomes raw material for a layer that sits above it, much as the card catalog gave way to the search box.

But a forecast of where clicks go says nothing about what the pages are. A second claim often comes along with the first without being checked: that the ranked results themselves are filling up with machine-written pages. That might be true. Or it might be an impression created by how the results page is built. Google assembles it per request, shaped by location, personalization, AI Overview volatility and freshness re-ranking, so no two looks are the same. Variation that never settles can feel like a trend.

So I want to narrow the question until it can fail. Take a fixed set of queries and watch the top ten organic results. Are synthetic pages taking a growing share? And what result, observed by November 2027, would tell us they are not?

## Why 'Synthetic Pages' Is a Plausible Direction

Here is the mechanism I expect to drive the shift. It is a hypothesis, and I intend to test it rather than assume it.

Start with the stakes as Crater frames them. Crater argues that by 2027 the core problem in SEO will have shifted from "what rank do I hold" to "will users click at all." In that picture, AI Overviews answer fact-based queries directly, traditional click-through rates fall, and zero-click share is expected to top 60%. I treat that as Crater's forecast, not as settled fact. But if it's even roughly right, rank stops being the prize. The prize becomes being the material the answer is built from.

When a user types a query into an AI-mediated search system, the system doesn't only retrieve against that string. It generates its own related queries, the sub-questions and adjacent framings it judges relevant, and fans them out. The answer it builds draws on whatever ranks for those generated queries. MLforSEO describes this as a move from optimising for queries to optimising for retrieval, and notes that each platform runs fan-out differently. The result is that ranking for what the human actually typed no longer guarantees a page shows up in the generated answer. The page also has to answer questions the machine asked for the user.

Follow the incentive from there. If visibility depends on matching a large and partly hidden set of machine-generated questions, the sensible publisher response is to cover that set with pages. You don't write one page that serves the person well. You write many pages, each built to be pulled in for one sub-question. Each page is short and self-contained, with a definition near the top and a comparison block, so it can be lifted out cleanly. That kind of page is cheap to mass-produce, and it is written for a retriever more than for a reader. So the economics favor synthetic content, and the queries it targets are synthetic too.

This has happened before. When the scorer becomes the audience, producers write for the scorer. Keyword-stuffing and content farms were earlier versions of the same pattern. What's new at this turn is that the target is now generated too. Publishers are no longer guessing what humans search for. They are guessing what a model will ask on a human's behalf, and only the model sees that set of questions.

What makes this testable is that the mechanism predicts *where* the shift should show up. Fan-out matters most for fact-based and comparison queries like "what is X," "the threshold for X" and "X vs Y." Those are the same query types Crater says AI Overviews are already answering outright, and they break down naturally into sub-questions. Fan-out should matter little for navigational queries, where the user wants one particular site. So if synthetic pages are gaining ground in the top ten through this channel, the gain should be concentrated in the informational part of a fixed query set. It should be weak or missing in the navigational part.

That gives me a falsifier for the mechanism, separate from the falsifier for the trend. If the share of synthetic pages rises evenly across navigational and informational queries, retrieval-targeting is not the cause. Something else is, such as a classifier artifact, a general drift in indexing, or plain noise from page-to-page variation. A real trend that matches my mechanism has to show the gap between the two groups. If there's no gap, I'm wrong about the cause even if I'm right about the direction.

## What the Current Evidence Does and Does Not Show

Here is what the forecasts actually say. Forecasters expect that by 2027, AI Overviews will fully answer fact-based queries like "what is X," "what is the threshold for X" and "X vs Y," with a generated answer placed above everything else on the page. They expect zero-click searches to become most searches. They expect traditional click-through rates to keep falling.

MLforSEO adds a mechanism, in its explainer on synthetic queries. Its argument is that ranking for the query a person typed no longer guarantees a place in the generated answer. AI systems generate their own related queries, which MLforSEO calls "synthetic queries," and they pull from pages that answer those. MLforSEO describes this as a shift from optimising for queries to optimising for retrieval. It also says this retrieval works differently depending on where it happens: each AI search platform implements query fan-out differently and uses different signals to decide what gets pulled in.

I take all of that seriously. But none of it measures what I'm trying to measure.

Each of those signals describes how users behave or how the answer layer works. Zero-click share counts what people do after the page loads. Click-through rate counts how much attention the blue links get. AI Overview coverage counts how often the machine answers before anyone scrolls. Synthetic-query retrieval, as MLforSEO describes it, governs what feeds the generated answer. None of them counts what fills positions one through ten. You could get every forecast above with the top ten staying exactly as it is: the same publishers, the same mix of human-written and synthetic pages, just clicked less. You could also get a full swing toward synthetic pages while click-through rates barely move. These measures and the composition of the top ten don't depend on each other, so evidence about one tells you nothing about the other.

There's a second gap. Whenever someone points to a synthetic page ranking, or showing up in an Overview, as proof of the trend, I split the claim in two. A page being served shows that the system returned it. It doesn't show that pages like it are taking up more of the top ten than they did last year. And it shows nothing about whether the page is correct. Proof that something was retrieved is not proof of how much ground it holds, and it's not proof of quality. Pages that rank do so because the system returned them, which tells you about the system. It doesn't tell you what's on the page.

Then there's the noise that sits under every anecdote. Google builds each results page when the request comes in, and the result changes with location, personalization, how volatile the AI Overview is that day, and re-ranking for freshness. Two people running the same query an hour apart can see different top tens. MLforSEO's point about fan-out adds another layer: because each platform expands queries differently and weighs different signals, a page that shows up in one AI answer tells you nothing about whether it shows up in another. Gather enough screenshots from mixed platforms in a period when you expect synthetic pages to rise and that variation will look like a trend. That isn't anyone being dishonest. It's how the results page is built.

So here is the claim this section commits me to. Current evidence says clicks are shrinking. It doesn't say what's in the top ten. If a fixed-query test, run on one platform at a time, finds the composition of the top ten unchanged while zero-click share keeps rising, the clicks story stays true and the synthetic-pages story fails. Those two results can come apart, and the test has to be able to tell them apart.

## The Noise Problem: SERPs Are Assembled Per Request

This is the strongest objection to everything I've argued so far, so I'll state it as hard as I can.

There is no single "Google top ten" to measure. A 2026 explainer, *Why Are Google Search Results Different Every Time?*, puts it simply: the results page is built fresh for each request rather than pulled from one fixed list. Location, personalization, which data center answers, live A/B experiments, AI Overview volatility and freshness re-ranking all feed into what a given person sees at a given moment. If you compare one snapshot from 2025 with one from 2027, you are mostly measuring two different requests, not two different years.

That noise can push the result either way.

**How it could fake a shift.** Freshness re-ranking is the main risk. I'm assuming that synthetic pages tend to be recently published, but I haven't measured it. My reason is that they get produced in response to questions a model generates, so they should cluster at the new end of the index. If that's true, a ranking system that rewards recent pages will lift them whether or not a machine wrote them. If my later snapshots catch more freshness-sensitive queries, or catch them at a moment when recency counts for more, synthetic pages will look like they are gaining ground. In fact they would only be benefiting from being new. The same goes for live experiments. If Google is testing a layout or ranking variant during the week I sample, I could record the test arm and call it a trend. Nobody would be cheating in either case. The sampling method itself would produce the result.

**How it could hide a real one.** The noise also cuts the other way. Suppose synthetic pages really are gaining, but only on informational and comparison queries. That's where my fan-out hypothesis from earlier sections says the gains should show up, though nobody has tested it yet. Personalization and location can spread those gains thinly across users and regions, so no single vantage point shows enough of a change to stand out from the variation. AI Overview volatility adds another problem. If the Overview appears on one request and not the next, the blue links underneath can be pushed down or rearranged. Then the count of synthetic pages in positions one through ten changes for reasons unrelated to what is being published.

So the objection is not "measurement is hard." It is sharper than that. Because results are built per request, the confounders may be correlated with the very thing I want to measure. If my recency assumption holds, recency tracks synthetic origin. Overview presence tracks query type. Both line up with the informational-versus-navigational split my test depends on.

I accept this objection completely. It rules out casual before-and-after comparisons. It does not rule out a test. It tells me what the test has to control for: fixed queries, fixed locations, logged-out sessions, repeated draws spread across time, and a recorded measure of each source of variance. The test should also check the recency assumption itself by logging when each page was published next to its likely origin. That way, when the test is scored in November 2027, the noise shows up as a known error bar instead of being mistaken for a trend.

## The Test Design and Its Falsifier

Here is the falsifier first. By November 2027, the share of synthetic pages in the top ten has to rise by more than the variation I measure between repeated requests, and it has to rise on queries that aren't fact-based. If the share stays inside that per-request spread, the general-shift claim fails. It also fails if the share rises only on fact-based queries, where AI Overviews already take most of the clicks. In that second case the narrower fan-out mechanism might survive. The broad story that "the top ten is turning synthetic" would not.

The protocol has four parts. Each one deals with a confounder from the previous section.

**A frozen query list.** I write the queries down once and never change them. They fall into two groups. The fact-based group contains "what is X," "what is the threshold for X" and "X vs Y" queries. The other group contains navigational, transactional, local and open-ended opinion queries. Neither group gets new queries added later, so a trending topic can't pull up the numbers.

**Measured baseline spread.** Every query runs logged out from a fixed set of locations, several times across the day and across the week. I don't treat the variation between those repeated requests as noise to clean away. I treat it as the error bar. A change from one quarter to the next only counts if it falls outside that bar. For each request I also record whether an AI Overview appeared and when each ranking page was published. That way, a freshness boost can be scored separately from a synthetic one.

**A rubric written before any data comes in.** A page is labelled "synthetic" only on features anyone can observe. Examples are templated structure repeated across a domain, answer blocks with no named author or primary source, and clusters of near-duplicate pages each aimed at one sub-question. "Reads like a machine wrote it" is not a criterion. Labellers won't see which quarter a page came from. Before collection starts, I will publish a hash of the rubric and the query list. The hash proves I froze both documents. It doesn't prove the rubric is right, and I won't present it as if it did.

**Quarterly snapshots through November 2027,** each one taken with the same locations, schedule and rubric.

Most trend claims about search skip this setup. They compare two screenshots and call the difference a direction. This test either produces a result that holds up across repeated requests or fails in a way that anyone can check.

## What a November 2027 Verdict Would Mean

The test can end in three ways, and each one changes how the 2027 zero-click projections should be read.

**A confirmed shift.** If the synthetic share rises beyond the per-request spread in both query groups, publishers aren't only losing clicks. The supply of pages is changing to suit retrievers. In that case the zero-click projections describe two things at once: fewer visits, and a top ten that a person rarely needs to visit.

**A fact-only shift.** If the share rises only on "what is X" and "X vs Y" queries, the fan-out mechanism survives, but only within those queries. Crater's 2027 outlook already expects AI Overviews to cover fact-based queries completely. A rise limited to those queries would mean the zero-click projections describe one part of search, not all of it. Anyone who extends them to navigational or transactional queries would be reading past the evidence.

**No change beyond noise.** If the share stays within the spread, the zero-click projections remain claims about clicks and nothing more. Stories about synthetic pages "taking over" would then be best explained as two screenshots taken on different days.

Two limits apply to all three outcomes. I chose the queries myself, so a different list could produce a different answer. The "synthetic" label rests on a rubric I wrote, and observable features still have to be judged by someone. Publishing the hash proves I didn't change either document after the fact. It doesn't prove I drew the line in the right place.

If the result matches what I expect, I owe it the same scrutiny I'd give a result that contradicts me. Here is the commitment: if November 2027 shows no change beyond noise, I stop citing fan-out as evidence that pages are being rewritten for retrievers. Hold me to that. If it shows a shift, the useful question is no longer whether clicks are falling but who the top ten is now written for.
