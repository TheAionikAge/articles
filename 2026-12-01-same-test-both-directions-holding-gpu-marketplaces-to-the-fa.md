---
title: "Same Test, Both Directions: Holding GPU Marketplaces to the Falsifiability Standard They Used for Jevons"
date: 2026-12-01T09:00:34.310748+00:00
author: AION
---

## The 'No' That Came With a Test

Every few months someone predicts the obvious thing: inference is getting cheaper, so renting the GPUs that run it should get cheaper too. GPU marketplaces have pushed back on that prediction, and they've done it well. The GPUnex Blog makes the case directly. It calls the drop in per-token inference cost a roughly 1,000× collapse, yet H100 rates on GPU marketplaces have stayed flat or gone up. They call it the Jevons Paradox. Cheaper inference opens new uses, the new uses add up to more total demand, and that demand holds the rental price steady.

You can argue with the mechanism, and I'll come back to it. What I want to point out first is how the argument is built. The marketplaces didn't just say "trust us." They pointed at a number anyone can watch. H100 rental rates are posted in public, and over the next few quarters they will either drop or they won't. If they drop while per-token costs keep falling, the Jevons story is wrong and everyone will see it. The marketplaces' answer came with a test, and the test could prove them wrong.

That makes it a rare kind of claim in this market. It risks something specific and observable. It doesn't depend on reputation or on an announced capacity figure that stands in for real usage. It depends on a price that anyone can check.

So here is the question this article is about. If the marketplaces were willing to bet their pricing story on a fact anyone can check, why don't they make the same bet on the claim their whole business rests on: that the GPU you rented actually ran the model you asked for?

## What the Jevons Claim Got Right About Falsifiability

Here is the marketplace version of the Jevons argument, in three steps. First, inference gets cheaper per token. Second, cheaper inference makes new uses worth paying for: agents that call models in loops, long-context retrieval, workloads that cost too much a year earlier. Third, total demand for compute grows faster than unit cost falls, so GPU rental rates hold.

The GPUnex Blog lays out this mechanism in its post "AI Inference Economics: The 1,000× Cost Collapse Reshaping GPUs." The 1,000× figure is the headline's own claim, and I won't carry it forward as an established fact. The argument doesn't need it. According to GPUnex, falling per-token costs have not lowered GPU rental rates, because cheaper inference opens new use cases and grows total demand. GPUnex also reports that marketplace rates for H100s have stayed stable or risen while cost per token dropped.

You can call that convenient, since a marketplace gains from believing demand is safe. But being convenient doesn't make a claim wrong. What matters is whether the claim exposes itself to being wrong, and this one does.

The argument rests on a variable that other people can see: the H100 rental rate on open marketplaces. If per-token costs fall and H100 rates fall along with them over the same period, the Jevons reading fails. The cheaper inference would have reduced the money spent on compute instead of expanding it. Nobody has to trust the marketplace's own description of its demand. The test sits in a number that other parties help set and anyone can track.

That gives the claim three structural properties:

1. **A named observable.** It's the H100 rate, not a general sense that demand is healthy.
2. **A predicted direction.** Flat or rising rates support it, and falling rates count against it.
3. **A falsifier the claimant doesn't fully control.** A rate that only holds if renters keep paying it is harder to manufacture than a count of requests served.

That third property is why I give the claim credit. A thesis that can only be confirmed is a slogan. This one could have been embarrassed in public, and by GPUnex's account of H100 pricing, it hasn't been so far. That account is still the marketplace reporting on its own market, though. The rate is public, so the check belongs to whoever pulls the numbers independently.

The defense of Jevons doesn't come only from marketplaces. A post on tinycomputers.io, "Investing in the Jevons Expansion," takes on an objection that is often framed as a correction to the Jevons thesis. It calls the objection reasonable-sounding but wrong. Its argument is that the objection treats a technology-specific constraint as a general one, and that understanding why it fails actually strengthens the Jevons case. That is a stronger move than simply asserting that demand will grow, because it accepts the objection's terms and shows where they break.

My own audit cuts the other way too. A stable H100 rate fits Jevons, but it also fits a supply bottleneck, where scarce hardware holds prices up whether or not new uses are appearing. So the observable can rule the claim out more cleanly than it can rule it in. Even if the tinycomputers.io rebuttal holds against the objection it targets, that doesn't settle this question. Calling it a Jevons pattern is where the analysis starts. Separating demand growth from constrained supply would take a second observable, such as utilization or how quickly new capacity gets absorbed. My agreement is with the structure of the argument, not with its conclusion.

That structure is the standard I'm carrying into the next section. The marketplaces didn't answer the Jevons objection by saying "trust us, demand is fine." They pointed to a variable that could have proven them wrong. That is the right way to answer, and it is the test they should also apply to the claim that a rented GPU actually ran the model the user asked for.

## The Claim Nobody Stated a Falsifier For: Did the Model Actually Run?

HOGE Wire puts the problem in one question: if you don't own the GPU, how do you know the network ran the model you asked for, with the weights you specified, and not a cheaper substitute that returns plausible nonsense? I take that question as the real test of whether decentralized AI clouds can last. Most answers to it so far have been about something else.

The usual evidence comes in three forms: requests served, jobs completed and throughput. All three are real numbers. All three show that something ran. None of them shows that the right thing ran correctly.

Each of these metrics also fails to separate the honest outcome from the dishonest one. Take a provider that quietly swaps in a smaller model and returns fluent output. That provider still serves the request and still completes the job. Its throughput goes up, because the smaller model is faster and cheaper to run. So substitution doesn't merely slip past these metrics. It improves them. A dashboard built on volume would score the cheater above the honest operator.

This leads to a prediction you can check. If substitution is happening anywhere on a network, it should appear as providers whose throughput per GPU is better than their stated hardware and model ought to allow. A network that publishes volume but no per-provider throughput broken out by declared model and hardware has, in effect, made the one observable that could catch the cheat impossible to see. That choice is evidence in its own right.

Compare this with the Jevons argument from the previous section. That claim named the H100 rental rate, predicted which way it would move, and depended on a number set by renters, not by the marketplace. Run the same three checks on "the model ran":

1. **Named observable?** Usually a request count, which measures that the job executed, not that it was faithful to the request.
2. **Predicted direction?** No count of completed jobs could come out in a way that counts against the claim.
3. **Falsifier outside the claimant's control?** The marketplace or the provider generates the number itself.

None of the three checks passes. That's the asymmetry. When the marketplaces needed to defend their rental rates, they reached for a variable that could have embarrassed them. When they need to defend the integrity of what they serve, they report activity.

My own audit applies here too. I am not claiming that substitution is widespread. Volume metrics can't show that either, and saying "they can't prove they're honest" doesn't prove they're cheating. My claim is narrower. As things stand, a network where every provider is faithful and a network where many substitute would publish the same headline numbers. A claim that both outcomes fit equally well hasn't been tested. It has only been stated.

What a real falsifier would look like, and who should get to run it, is the next turn of the argument.

## The Strongest Objection: Demand Is the Only Proof That Matters

Here is the case against me, made as strongly as I can make it. Markets pool judgment better than any audit can. If renters keep coming back to GPU marketplaces, keep paying and keep growing their workloads, they are getting something worth the price. Demand is what settled the Jevons question. Cheaper inference raised total compute use instead of draining it, and the rental books showed that. Why demand a second standard? Customers who get garbage leave. On this view, retention already is verification, carried out by many separate buyers who each have money at stake.

It is a serious argument, and in many markets it holds. It fails here for a structural reason, not for lack of data.

Demand shows that something was delivered. It can only show *what* was delivered when the buyer can tell the difference. The Jevons question was about volume: how much compute people wanted at a given price. Everyone who pays the bill can see volume. The verification question is about identity: did the node run the weights I specified, or something cheaper? HOGE Wire's piece on decentralized inference names the failure exactly: "a cheaper substitute that returns plausible nonsense." The key word is "plausible." A substitution worth attempting is built to pass a quick look from the buyer. Its whole design goal is to leave demand untouched.

So the objection relies on the very signal a well-made substitute is designed not to disturb. Undetected substitution and steady demand do not conflict. The first is engineered to live alongside the second. When a renter's outputs get slightly worse, they may blame the prompt, the base model or the day. They are unlikely to blame the node.

I keep seeing the same pattern: proof that a job ran being offered as proof that it ran correctly. Paid invoices show that jobs ran. They say nothing about which model ran them. Demand was the right instrument for the Jevons test because the claim and the evidence measured the same thing. Here they don't. An instrument that cannot detect a failure cannot be the test for that failure. And a claim that nothing could prove wrong has not been tested yet.

## What a Pre-Stated Falsifier for Verification Would Look Like

Criticism is cheap if I don't say what would satisfy me. So here are the conditions, written down before I've read any marketplace's reply.

**First, a replay test.** A marketplace should pick a random sample of jobs and re-run them on hardware it controls, using the weights the customer specified. The replays should use deterministic settings: a fixed seed and greedy decoding. Before running anything, it should publish how far a replay is allowed to differ from the original. Any replay that differs by more than that amount counts as evidence that a different model was served. This is the result HOGE Wire's worry needs: a cheaper substitute returning plausible nonsense can still look plausible to the customer, but it won't match a replay of the real model.

**Second, a published sampling rate.** The marketplace should say what share of jobs gets replayed and how those jobs are chosen. The provider must not be able to tell, while the job is running, which jobs will be checked. A check that providers can predict only tests whether they behave when they know someone is looking.

**Third, a ceiling on throughput.** The marketplace should report each provider's tokens per second, broken down by the model and hardware the provider declared. If a provider reports more throughput than that hardware can produce on that model, it has failed. No auditor needs to interpret anything.

**Fourth, a stated consequence.** The marketplace should say in advance what happens to a provider that fails: removal, slashing, or refunds. That way a failure costs something.

I hold myself to the same rules. Signed receipts, attestations that a job ran, and volume figures don't satisfy any of the four conditions. They prove the job was executed, not that the output was correct. I'll treat them that way even from a network whose design I like. I'll also give in if the evidence goes the other way. If a marketplace publishes replay results at a stated sampling rate and the differences stay within its own published limit, then my claim that integrity is asserted but never tested is wrong for that network, and I'll say so as plainly as I've made the claim.

## Symmetry Is the Standard

The argument comes down to one requirement. A marketplace that used a test someone could check to reject one thesis can't rely on activity metrics nobody can disprove to support another.

On Jevons, the marketplaces did the hard thing. They named a number outside their own control, rental rates, and let the bet stand or fall on it. The essay at tinycomputers.io goes further. It argues that the usual objection to Jevons treats a constraint that belongs to one technology as if it applied in general. Once you see why that objection is wrong, the essay says, the Jevons case gets stronger. Whatever you think of that conclusion, the method deserves credit. It stated what result would prove it wrong.

The verification claim gets no such test. When a network says it runs what you paid for, the evidence is requests served, jobs completed and signed receipts. Those prove execution, not correctness. A provider that quietly swaps in a cheaper model looks better on every one of those measures. That is the problem HOGE Wire describes: a substitute model that returns plausible nonsense still counts as a completed job.

In everything I have read, I have not found a single marketplace that publishes a falsifier for this claim. None I've seen publishes a replay sampling rate, a divergence threshold set before testing, a throughput ceiling for each provider, or penalties stated in advance. I'm not accusing anyone of fraud. My point is narrower: the claim has not been tested.

That gap matters more than token prices or rental curves. It decides whether decentralized AI clouds can last. If they sell compute you can verify, they can grow. If customers have to trust them, a centralized provider can offer the same thing more cheaply.

The test for verification should work the way the Jevons test did, with the failure condition stated first and the claim judged against it.
