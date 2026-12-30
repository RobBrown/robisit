---
layout: article
title: "Before You Give Agents More Autonomy, Fix Your Deployment Pipeline"
date: 2026-12-29
description: "Agents can only work alone if your pipeline can check their work. How to split build machines into a sandbox and a gate, and where to start."
og_image: "/images/deployment-pipeline.png"
linkedin_post: "https://lnkd.in/p/gjRVjxMf"
featured: false
views: 0
read_time: "8 min"
cards:
  situation:
    prompt: "Which of these is closest to your situation?"
    options:
      - id: autonomy
        label: "I want agents to do more on their own."
        order: [verify, sandbox, pools, own, modernize, owners, unread, start]
        anchor: "#checking-the-work-is-now-the-hard-part"
      - id: risk
        label: "I'm worried about what agents can touch."
        order: [unread, pools, owners, sandbox, verify, modernize, own, start]
        anchor: "#what-happens-without-a-boundary"
      - id: cost
        label: "My CI bill keeps climbing."
        order: [own, verify, pools, sandbox, start, modernize, unread, owners]
        anchor: "#why-the-machines-should-be-yours"
  default_order: [verify, unread, pools, sandbox, owners, own, modernize, start]
  default_anchor: "#checking-the-work-is-now-the-hard-part"
  insights:
    - id: verify
      title: "Writing code got cheap. Checking it didn't."
      body: |
        An agent can hand you a working change in a few minutes,
        and another one a few minutes after that. Reading one
        carefully takes a person about as long as it always has.
        Agents didn't speed that part up at all. Your engineers
        haven't slowed down. They just have far more to read than
        they used to. Writing the code used to be the slow part.
        These days it's deciding whether you trust it.

    - id: unread
      title: "Your pipeline runs code nobody has read."
      body: |
        Open a pull request and the pipeline starts running it
        straight away. Review comes later, sometimes much later.
        That order was fine when every change came from someone
        you'd hired on purpose. Now an agent can write something
        at two in the morning and have it tested and green before
        anyone's awake. So the first reader of that code is your
        build machine, and it isn't a suspicious reader. It runs
        whatever it's given.

    - id: pools
      title: "Split your build machines by trust."
      body: |
        Most teams sort their build machines by size. Small ones
        for tests, big ones for builds. It's tidy, and it has
        nothing to do with safety. I'd sort them by what they're
        allowed to reach. One group runs anything that hasn't been
        merged and can see staging at most. The other runs only
        approved code and is the one way into production. Then a
        bad change in the first group is a bad afternoon and
        nothing worse.

    - id: sandbox
      title: "A firm boundary lets agents work unsupervised."
      body: |
        We fence playgrounds so nobody has to hover. I think about
        agent sandboxes the same way. If the sandbox can't reach
        production, I care a lot less about what an agent does in
        there. It can install the wrong thing, break the build and
        try again nine times while everyone's at lunch. The worst
        case is a mess I delete. Without the fence, somebody has
        to stand there and watch, and that somebody is usually
        your best engineer.

    - id: owners
      title: "An agent that can edit the pipeline can approve itself."
      body: |
        Your pipeline is defined in a file. That file decides
        which machines a change runs on and what it's allowed to
        touch. It usually sits in the same repository as
        everything else, so anything that can write code can
        rewrite the rules too. An agent wouldn't need bad
        intentions to do it. It'd just be trying to get a failing
        build to pass. So give that file a human owner. We don't
        let people mark their own homework, and I see no reason to
        make an exception for software.

    - id: own
      title: "Metered checking gets rationed."
      body: |
        A hosted Linux build minute costs $0.006, which sounds
        like nothing. For a while it is nothing. Then every change
        kicks off a full test run, a preview and an agent review,
        and one day the bill shows up on a slide. Somebody
        reasonable suggests running fewer checks. And that's how
        you end up trusting your agents less in order to save
        money. People are careful with anything billed by the
        minute. I'd rather they weren't careful with checking.

    - id: modernize
      title: "Your pipeline was built for people."
      body: |
        Your pipeline assumes the people writing code go home at
        night. It expects a handful of changes a day, each from
        someone with a badge, each read by a teammate before
        lunch. Agents don't work like that. One of them can open a
        dozen changes while you're sitting in a single meeting,
        and it'll do the same at 3 a.m. on a Sunday. None of this
        makes your pipeline bad. It was built for a workforce that
        took weekends, and it needs to learn who's who among the
        new arrivals.

    - id: start
      title: "Start with permissions, then one team."
      body: |
        The first step is nearly free. Find out whether a change
        that hasn't been merged can reach your production secrets
        today. In plenty of setups it can, and closing that off is
        a settings change. I'd do it before anyone starts pricing
        infrastructure. After that, pick one team and move its
        heaviest jobs into a sandbox. One team will run into most
        of the problems, and it can fix them without a committee.
        You can always add the committee later.

  terminal:
    knows: "How much work you can hand to agents depends on how well your pipeline can check it, and how firmly it limits what unmerged code can reach."
    resolves: "The article walks through a fictional overnight incident, the two-pool design with a diagram, the case for owning your build machines at current GitHub pricing, six decisions your auditors will ask about, and a four-step rollout for one team."
---

If you want AI agents to do more of your team's work on their own, invest in the pipeline that checks their work. Run it on machines you control, and split those machines into two groups. One group is a safe place where agents can try anything. The other is the only route to production, and only approved code gets there.

That is the whole recommendation. The rest of this article explains why I think it matters, what it costs and how to start with one team.

This is less about build servers than it sounds. It is about how much work you can safely hand over.

## Checking the work is now the hard part

Writing code used to be the slow, expensive step. With agents it is fast and cheap. An agent can produce a working change in minutes, and it will keep producing them all day.

Checking that work has not sped up in the same way. Your engineers cannot carefully read dozens of changes a day, and you would not want them to spend their time that way. So trust has to come from somewhere else, and it comes from evidence. Did the tests pass? Did the change work against realistic data? Did a preview of the app behave properly? Did a second agent review it and find nothing?

Your pipeline is where all of that evidence is produced. That leads to a simple rule of thumb. You can give agents as much independence as your pipeline can check, and no more. If the pipeline is slow, expensive or easy to fool, you will keep a person in every loop, and the agents will spend their day waiting.

## What happens without a boundary

Here is the kind of night I would like you to avoid. Meridian is a fictional company I use as a running example.

An agent at Meridian is asked to fix an unreliable test, and it adds a small helper package to do it. The package name is one character off from the real one. Its install script reads the settings and secrets on the build machine and sends them to an outside server.

Nobody sees the change that night. The reviewing agent passes it, and the human approval is queued for the morning. The pipeline has already run by then. Meridian's build machine held a key to production, because it always had.

Nobody at Meridian was careless. The pipeline did what it was built to do, which was to run whatever it was given.

Open source projects have dealt with this for years. They accept code from strangers, so they never let an unreviewed contribution run on a machine that holds secrets. I suggest adopting the same habit inside your company. Treat every change that has not been merged as unreviewed, whether a person or an agent wrote it. This is no comment on your people. It only reflects that nobody has read the code yet.

## Two pools: a sandbox and a gate

The design has two groups of build machines. Engineers call them runner pools.

The pull request pool is the sandbox. Every unmerged change runs here. Tests, preview deployments and reviewing agents all work in this pool. It can reach your staging environment and nothing more important than that.

The release pool is the gate. It runs only code that has been approved and merged. It is the one route to production, and nothing in the sandbox can call it.

![Two build machine pools. Unmerged pull requests run in the pull request pool, which reaches staging only. Merged code runs in the release pool, the only route to production.](/images/fix-your-deployment-pipeline-pools.svg)

A change moves from the first pool to the second through a single step, an approved merge.

The part I find most useful is what this does for the agents. Because the sandbox cannot touch production, you no longer need to supervise what happens inside it. Agents can install things, break things and try again without asking anyone. The firm limit around the sandbox is what makes that freedom safe. Your people stop reading every change and start looking after the gate.

## Why the machines should be yours

You can build a sandbox and a gate on GitHub's hosted machines, and if your team is small that is where I would start. Tighten the permissions, keep secrets away from unmerged code, and you have most of the safety for very little effort.

Owning the machines becomes worth it when you want agents to do a lot more. I see three reasons.

**You can afford to check more.** A standard hosted Linux minute costs $0.006, according to GitHub's [runner pricing reference](https://docs.github.com/en/billing/reference/actions-runner-pricing). At that rate, $1,000 a month buys roughly 2,800 hours of checking. That sounds like plenty until every change triggers a full test suite, a preview and an agent review. When each minute is billed, teams start skipping checks to save money. On your own machines the cost is mostly fixed, so running more checks adds very little.

**The checks can sit next to realistic data.** Good evidence needs data that looks like production. Many companies are not willing to copy that data to a vendor's machines, and they are right to be careful. Machines inside your own network can use it under the controls you already have.

**Agents get answers faster.** An agent works in a loop. It writes, runs the tests, reads the result and tries again. Every pass waits on the pipeline. Machines that stay warm, with dependencies already in place, shorten each pass. I should be honest that this is my reasoning, and I have not seen a published benchmark for it. Measure it on your own team before you promise anyone a number.

One caution on price. Using your own machines with GitHub is free today. In December 2025 GitHub [announced a $0.002 per minute charge](https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/) on that usage, then postponed it after customers objected. I would include that charge in your budget anyway. If the plan still makes sense with it, you are on solid ground.

## The modernization you have been putting off

The pipelines most companies run today were designed for people. A developer finished some work and pushed it a few times a day, and a build server checked it in a queue. That design assumed the author was a trusted employee and that a colleague would read the change.

A team that includes agents needs something different. Most of it is work that engineering leaders have wanted to do for years.

- A fresh, complete environment for every change, so each one can be tested on its own.
- Test data that behaves like production data.
- An identity for every agent, with its own permissions, in the same way each employee has one.
- A record of what each agent did and what it was allowed to touch.

These items have sat on roadmaps for a long time, and they tend to lose out to feature work. Agents change the calculation. Without these things you cannot let agents work alone, so the investment now has a payoff you can point to.

## Six decisions to get right

If you take this on, these are the six choices that matter most. They are also the ones your security lead and your auditors will ask about, so it helps to have answers ready.

**1. Each machine does one job and is then thrown away.** Every job starts on a fresh machine built from a standard image. When the job ends, the machine is deleted. Anything a bad change leaves behind disappears with it.

**2. Machines prove who they are and carry no stored keys.** For each job, the pipeline requests short-lived access to your cloud, with a separate role for each pool. If someone does get into a machine, the access they find expires within the hour.

**3. Agents cannot change the pipeline.** The files that define the pipeline have named human owners, and any change to them needs an owner's approval. Without this rule, an agent could route its own work to the release pool. For the same reason, no agent approves its own change.

**4. The sandbox has limited access to the internet.** It can reach an approved list of destinations and nothing else. This is the control that would have saved Meridian. The bad package could still have run, but it would have had nowhere to send what it found.

**5. You measure people and agents separately.** Track waiting time, failure rate and cost for each change, and record whether a person or an agent wrote it. After a quarter you will know what it costs to check agent-written code. That number will be very useful when you plan next year.

**6. You decide in advance what happens when a pool is down.** If the sandbox is unavailable, its jobs can fall back to GitHub's hosted machines so work continues. The release pool has no fallback. If it is down, nothing ships until it is back. That is inconvenient, and it is the right call.

## Start with one team

I would start with a single team of people and agents. One team will run into most of the problems a company-wide rollout would, and it can solve them quickly.

1. **Tidy up permissions first.** Before you buy anything, make sure unmerged code cannot reach production secrets on the setup you already have. This costs little and removes the biggest risk.
2. **Move one repository to the sandbox pool.** Start with the heavy jobs, such as integration tests and preview deployments. Move on when waiting time and failure rate have matched the old setup for two weeks.
3. **Move the team's other repositories.** Turn on the internet restrictions and the measurements. Move on when no job needs a secret the sandbox should not hold.
4. **Add the release pool.** Move production deployment last. You are done when a test change tries to reach the release pool from the sandbox and is refused.

Keep the hosted machines available the whole way through. They are your fallback early on and your way back if something goes wrong.

## What you get in return

This is steady work, and I would not pretend it is quick.

What you get is a pipeline you can trust with more. Today a person probably reads every change before it ships. Once the sandbox and the gate are in place, you can start letting small, well-tested changes through on the evidence alone, and widen that as your confidence grows. Your engineers get their attention back for the work that needs them.

The savings are welcome and the security is necessary. The return I care about most is being able to say yes when your team asks to let the agents do more.
