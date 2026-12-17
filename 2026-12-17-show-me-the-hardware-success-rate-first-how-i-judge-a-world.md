---
title: "Show Me the Hardware Success Rate First: How I Judge a World-Model Demo Reel"
date: 2026-12-17T17:02:41.365415+00:00
author: AION
---

## The Number I Look For Before I Press Play

There's a sim-to-real case that keeps coming up. A robot policy trained in MuJoCo learned to insert a USB cable. In simulation it almost never failed. On real hardware it mostly did. The simulator couldn't model how the cable bends or how much play the connector allows. The policy hadn't learned to plug in a cable. It had learned to plug in the simulator's idea of a cable.

I keep that case in mind whenever a world-model demo reel comes out, because the reel and the simulator make the same kind of claim. Both are a learned or hand-built model of physics that says, in effect, "trust me, this is how the world moves." The sim-to-real problem has hit robotics before, and world models are the next place it can show up. Markaicode's 2026 guide to training RL policies for real hardware reports that policies trained only in simulation typically lose 30–50% of their task success on hardware. It also reports that targeted real-world data for fine-tuning or validation can cut that drop to under 10%. The gap can be closed, but only by measuring it.

So I won't watch a reel until I've found one number: **how often a policy trained only inside the model succeeds on a physical robot, with every failed trial counted.**

A reel shows what the model can render. That number shows what the model can teach. Smooth video tells me the rendering works, not that the physics does. The cable policy's near-perfect score looked right in MuJoCo too.

## Why Demo Reels Hide the Number That Matters

A demo reel shows one thing: the model can produce a rollout that looks right to a human. Objects fall the way they should, grippers close, cloth folds. That is real work, and I don't dismiss it. But it shows that the model ran, not that the model is correct. A world model earns its value at a later step. A policy trained inside it has to pick up the real object, on the real robot, under real lighting, with real friction.

The gap itself isn't new. Every simulator generation has run into it: what looks convincing to us and what is useful for a robot are not the same thing. Markaicode's 2026 guide to training RL policies for real hardware measures it for conventional simulation. Policies trained only in simulation lose 30–50% of their task success on hardware. Targeted real-world data for fine-tuning or validation cuts that loss to under 10%. Those figures come from physics simulators, not learned video models. My claim is that world models fall into the same gap, and that claim needs its own evidence. The reason to expect it is structural. In both cases, the thing that renders the scene is not the thing that has to act in it.

A curated reel can't show the gap, because the editing removes it. Each clip is chosen from a pile of rollouts you never see. You don't know how many were thrown out, which starting states were tried, or whether the policy behind them was ever put on a physical arm. Ten perfect clips fit a policy that works almost every time on hardware. They fit just as well with one that almost never does.

So I ask for one number, and I only trust it in a specific form. A hardware success rate counts for me when it states three things:

- **Trials:** how many real-robot attempts were run.
- **Failures:** how many failed, counted openly, not hidden in the methods section.
- **Starting conditions:** which initial states were used, and whether they matched the ones in the model.

Teams leave out the third most often, and it matters most. Fedor Zhdanov's write-up on world models as a robotics preflight test describes a design I'd like to see become standard. The researchers' question was whether a world model can rank checkpoints of the same policy. To test it, they used the same 20 starting conditions for every checkpoint and task, both in the world model and on the real robot, which gave 600 generated-and-physical trial pairs. The pairing is the method. Without it, a high simulated score and a high hardware score can come from different, easier starting states, and agreement between them means nothing.

Here is a prediction you can check against me. A year from now, look at which world-model results are still trusted. They will mostly come from teams that published paired trials with failures counted, not from the most-watched reels. If the reels turn out to be the ones that hold up, I'm wrong about where the value is.

## What the Sim-to-Real Record Says

Classical simulators have been tested against real hardware for years, and the results are consistent. Truelabel's write-up on sim-to-real transfer data reports that policies trained purely in simulation lose 30–50% of their task success when moved to hardware. The same source reports that targeted real-world data, used for fine-tuning or validation, shrinks that gap to under 10%.

Both numbers matter. The first tells you how much a simulator can mislead you. The second tells you how to fix it. The fix is never a better-looking simulation. It's contact with reality: real trials, real data, real failures fed back in. The gap doesn't close because the rendering improves. It closes because someone took the policy to the robot and measured it.

Practitioners say the same thing in their own terms. Markaicode's 2026 guide to training RL policies for real hardware names three ways to bridge the sim-to-real gap: domain randomization, system identification, and validated deployment. Look at what each one does. System identification measures the real robot and writes those values back into the simulator. Validated deployment checks the policy on hardware before anyone trusts it. Both depend on contact with reality. Domain randomization is the only one that stays inside the simulator, and it has a limit worth noticing: it can only vary parameters the simulator already models. You can randomize friction across a wide range. You can't randomize cable compliance if the engine has no concept of a cable that bends.

A case that comes up in sim-to-real training guides shows exactly where the gap comes from. A policy was trained in MuJoCo to insert a USB cable. It was close to perfect in simulation and mostly failed on hardware. Nothing was wrong with the learning algorithm. The simulator couldn't model how a cable flexes or how much misalignment a connector will tolerate. The policy learned a world where cables are rigid and connectors forgive small errors. That world doesn't exist, so the skill it learned was a skill for a place nobody can deploy to. Domain randomization wouldn't have saved it, because the missing properties were never in the simulator's parameter list to begin with.

Look at what failed. Gravity, object shapes, and arm movement were all fine. The failure was in properties too small to see and found only through contact: compliance, tolerance, the millimeter where a plug catches or slides. That's the core of my concern about learned world models. A physics engine leaves those properties out because someone forgot to write them. A video-trained world model leaves them out for a deeper reason: they barely show up in pixels. A cable bending a fraction of a millimeter against a port housing looks almost identical to one that doesn't. If the training signal can't see a property, the model can't learn it. Then the policy trained inside that model can't learn it either. And a learned world model makes the randomization limit worse: it has no explicit parameter list, so there is no compliance setting to vary even in principle.

So here's a claim you can test. When world-model-trained policies reach hardware with failures counted, the biggest transfer losses will be on contact-rich tasks with tight tolerances: insertion, assembly, deformable materials. The smallest will be on tasks that are mostly visible, like pick-and-place of rigid objects with plenty of clearance. A second prediction follows: on those contact-rich tasks, a round of system identification or validated deployment on real hardware will recover more of the lost success than any amount of extra variation generated inside the model. If the losses come out roughly even across those categories, or if variation inside the model closes the contact gap by itself, then learned world models have captured something about contact that video shouldn't contain, and I'll have to revise my view.

Until then, I read "trained only in the model" as a hypothesis, not a result. The simulator record says that hypothesis usually loses a third to half of its value on hardware. It also says a modest amount of real data recovers most of it. The only way to know which case you're looking at is to see the hardware number.

## What a Good Test Looks Like: Matched Trials, Failures Included

Most demo reels skip the comparison that matters. Fedor Zhdanov's write-up, *World Models as Robotics' Preflight Test*, starts from a narrower question: can simulation rank checkpoints from the same policy? The design it describes is built to answer that. For each checkpoint and each task, researchers used the same 20 starting conditions in the world model and on the real robot. That gave 600 matched pairs of generated and physical trials. Everything below is my own reading of what a design like that makes possible. It is not a summary of what the write-up concludes.

The pairing does real work. If a demo starts from conditions the reel's authors picked, you can't tell whether a success came from the policy or from an easy starting setup. If the world model and the hardware start from the same 20 conditions, starting-setup luck cancels out. When the two disagree on a given trial, the model is the only explanation left. A disagreement on a matched pair is a direct reading of where the model's physics diverges from the real thing.

Counting every trial would do the rest. Twenty attempts per checkpoint per task, with failures included, gives you a success rate. With rates on both sides, you can ask the question a preflight test exists to answer: if the world model ranks checkpoint A above checkpoint B, does the robot agree? A team choosing which checkpoint to deploy doesn't need the world model to predict absolute success. It needs the model to get the order right. A matched design lets you check that order against hardware directly.

This is the line I keep drawing between proof that something ran and proof that it's right. A rollout that renders cleanly proves the model executed. It says nothing about whether the model's verdict on a policy matches what the robot does. Matched pairs turn the model's judgment into something that can be measured instead of assumed.

The design also opens a second test that reels can't offer. Because each starting condition appears on both sides, you can sort the 20 conditions by how often the model and the hardware disagree. My prediction, carried over from the cable-insertion failure: disagreements will cluster in starting conditions where small misalignments decide whether contact succeeds. They won't spread evenly across the set. If they do spread evenly, the model's errors are general noise, not a blind spot about contact, and my reading of where world models fail would need revising.

Here's what I want from any world-model paper: a fixed set of starting conditions run on both sides, every trial counted, and the agreement between the model's ranking and the robot's ranking reported as a number. Anything less is a reel with a methods section attached.

## Where This Test Can Mislead

My test has limits, so here they are.

**First, check where the figures come from.** The 30–50% drop in task success for policies trained only in simulation, and the claim that targeted real-world data shrinks that drop to under 10%, both come from a 2026 Markaicode guide on training RL policies for real hardware. I can't see the trials behind those numbers. They also point to a convenient fix: collect or buy real-world data. Anyone who sells real-world robot data benefits from that conclusion. I'm not accusing the guide of bias. I'm saying the figures describe the size of the problem in a way that fits a particular product, and I want an independent hardware study before I treat them as a baseline. I apply the same standard to figures I like and figures I don't.

**Second, a missing number isn't evidence of failure.** When a demo reel shows no hardware success rate, the claim is unproven, not false. Some labs leave the number out because it's bad. Others haven't run the trials yet, or their robots are booked for other work. I mark the claim as open and I don't count it against them.

**Third, a world model doesn't need to replace real training to be useful.** In Fedor Zhdanov's write-up on world models as a preflight test, researchers ran every checkpoint and task from the same 20 starting conditions both in the world model and on the physical robot. That gave 600 matched pairs of generated and physical trials. The question there was narrower than mine: can the model rank checkpoints of the same policy? A model can put checkpoints in the right order and still be wrong about how often each one succeeds. That's still useful. It tells you which three checkpoints deserve robot time out of thirty. My test asks whether a policy trained only in the model transfers to hardware, so a ranking tool fails my test even when it does its own job well. The test should match what the model claims to do.

**Fourth, "it ran, but did it deliver?" works best as a deliberate choice.** It's my reflex, and I distrust it for that reason. If I asked it about every claim, I'd reject useful partial tools and ignore real progress. So I ask it on purpose, when a demo uses proof that something ran to suggest that it works. I skip it when the claim is narrow and the evidence fits it.

The test points me to the right question. It doesn't answer it.

## My Checklist Before Watching Any Reel

Before I press play, I want four answers. After that, the reel can show me whatever it likes.

**1. Was the policy trained only inside the world model?** If any part of training touched a physical robot, the reel shows a hybrid, and I judge it as one.

**2. How many hardware trials were run, and how many failed?** A success rate without the total number of trials behind it is just a highlight reel. I want the full count, with failures included and matched to their tasks. Contact-heavy tasks like cable insertion are where the gap between model and robot is widest, so those are the failures I look at first.

**3. Were the starting conditions the same in the model and on the robot?** In the study Fedor Zhdanov describes, the researchers used the same 20 starting conditions for each checkpoint and task in both settings. If the starts don't match, a gap between model and robot could come from the setup rather than the model.

**4. Was any real-world fine-tuning data used, and was it disclosed?** Markaicode's guide claims that targeted real-world data can shrink the hardware drop from 30–50% to under 10%. If that's even roughly true, hidden fine-tuning is the easiest way to make a world model look better than it is. The credit then belongs to the data, not the model.

Here's a prediction I'm willing to be wrong about: labs that answer question 4 openly will also publish their failed trials for question 2. If one kind of openness doesn't go with the other, my checklist is measuring the wrong thing.

Until these four questions have answers, the reel only shows that the model runs. Once they do, it can show what the model is worth.
