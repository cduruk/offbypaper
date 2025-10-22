---
title: Measuring Engineering Productivity
author: Can Duruk
pubDatetime: 2025-10-17T21:09:06.000Z
slug: measuring-engineering-productivity
featured: false
draft: false
tags:
  - Management
  - Process
  - Productivity
description: >-
  A lightweight system for measuring engineering productivity that puts the
  overhead on managers, not engineers—using changelogs, standups, and visibility
  over surveillance.
canonicalURL: https://justoffbyone.com/posts/measuring-engineering-productivity/
timezone: America/New_York
---

---

Engineers love to measure things: latency, throughput, error rates. But try to measure their own work? Then metrics become the enemy.

I get it. I’ve seen enough terrible systems to understand the resistance. Most systems fail, thanks to [Goodhart’s Law](https://en.wikipedia.org/wiki/Goodhart%27s_law). Measure the lines of code written, and people jack up verbosity. Measure the number of PRs, and people start dividing up their PRs.

Yet, it all feels like you have to measure _something_. Every manager knows that some people are more productive than others. Clearly, there’s a way to ascertain productivity. And even a given individual has their ebbs and flows. How do you know if someone’s doing better than yesterday or if they are falling off a cliff?

## Why Measure Things?

Here’s the uncomfortable truth: you can measure engineering productivity. The goal is not to have a purely objective system where you stack rank people but rather to make it obvious to everyone, including the people being measured, the level of their output, especially compared to people around them.

Yes, outcomes matter most. I want to ship features that users love, fix bugs that matter, and build systems that scale. **But outcomes are often a function of output**. You can’t improve what you can’t see, and you can’t see what you don’t measure.

People repeatedly asked me how I measured productivity at [Felt](https://felt.com). Over the course of 4.5 years, I arrived at a system that _seemed_ to work. It encouraged and motivated the team to release products at an incredible pace. It allowed me to see where everyone stood and helped make adjustments where needed.

$$ f(\text{output}) = \text{outcome} $$

## The North Star: Don’t Burden Your Engineers

**The most important principle that guided everything: the bulk of the “paperwork” should fall on management, not individual contributors.** Of course, it’s important to keep the [busywork](https://www.paulgraham.com/makersschedule.html) to a minimum for productivity’s sake. But more importantly, if you want a system that people won’t try to game, overtly or covertly, you want a system people won’t hate.

$$ \frac{\text{Manager Time}}{\text{Engineer Time}} \gg 1 $$

## The System

Practice| Frequency| IC Overhead| What It Measures  
---|---|---|---  
Async Standups| Daily| 5-10 min| Day-to-day progress and blockers  
Changelogs| Weekly| None| Volume and type of work shipped  
Manager 1:1s| Weekly| None| Context and patterns over time  
All-Hands| Weekly| ~10 min| Team accomplishments  
PR Notifications| Real-time| None| Ambient awareness  
Deploy Verifications| Real-time| 2-5 min| Ownership and quality  
  
### Daily

#### Async Standups

I did not have daily standups. However, every engineer was required to post a message in a dedicated Slack channel (called `#standups`) with three things:

  1. What I did yesterday
  2. What I plan to do today
  3. Any blockers.

That’s it. It took every engineer around 5-10 minutes to do this per day.

The engineers were asked to be as succinct as possible. A good standup message (more on this later) would include links to GitHub PRs or Linear issues. Often, most engineers didn’t have any blockers. The key was that I asked managers to actually keep tabs on these messages and notify their reports if they missed posting a message.

### Weekly

#### Changelogs

At the end of every week (generally Friday), I compiled a changelog using GitHub’s built-in [Release](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) tool. This release wasn’t particularly meaningful since I built a SaaS product that was continuously deployed, but the changelog was.

Since the changelog included every engineer’s GitHub username next to the merged PR, it allowed a very quick visual reference to see how many changes from each engineer went in at a given week.

I also categorized the PRs in the changelog (manually, since it predated ChatGPT) into sections such as “Features”, “Bug Fixes”, and “Dev Ex”. This was important because it allowed me to see who was working on what kind of things. Most engineers love to spend time on their tooling, and that’s important for both productivity and personal reasons. But I wanted to make sure people weren’t spending all their time on them.

#### Manager 1:1s

Component| Focus| Time Allocation  
---|---|---  
People| Personal growth, career, wellbeing| Majority of meeting  
Product| “What have you been working on?”| 10-15 min  
Process| “Anything we can be doing to make you more productive or happier?”| Varies  
  
Every individual contributor (and really, every employee, including myself) had a weekly 1:1 with their manager. While this meeting was mostly _not about_ their work, it was a part of it. A good 1:1 format I’ve used is “People, Product, Process” (more on [how to run effective 1:1s](/posts/how-to-run-11s)).

I often started with the “Product” by asking “What have you been working on?” The key was to make sure it was me, the manager, taking notes—ideally, right there in the shared document. When we tried to make people write down what they were working on during meetings, it never stuck. The team was happiest when managers handled the note-taking.

### Engineering All-Hands

Every week or so, I hosted an engineering All-Hands. Everyone spoke, and no one was allowed to say “passing”. This was not a “show and tell” with slides but a chance to celebrate wins, demo something live, or highlight what each team shipped. The goal was to show the wider group what people were doing and to create a sense of momentum.

| Segment | Ownership | Duration | Purpose |
| ------- | --------- | -------- | ------- |
| Demos | Engineers | ~10 minutes | Show live features or tooling improvements |
| Updates | Managers | ~10 minutes | Highlight key launches or milestones |
| Retro | Rotates | ~10 minutes | Discuss tools/processes, surface improvements |

Because this happened consistently, it created a drumbeat: everyone knew they’d be showcasing their work regularly, which nudged people toward shipping measurable chunks of work each week.

### Real-Time Signals

The rest of the system was ambient—done in real time but minimally invasive.

- **PR Notifications**: Every pull request triggered a message in a shared channel. Engineers didn’t need to do anything extra; it simply kept everyone aware of what was shipping.
- **Deploy Verifications**: Whoever merged a change checked the deploy pipeline later in the day to make sure it succeeded and nothing looked off. This took two to five minutes—enough to reinforce ownership without slowing down the flow.

## Make the System Explicit

If you want people to follow a system, you have to teach it to them. The biggest mistake managers make is assuming expectations are obvious.

When I introduced daily standups, I didn’t just say “post what you’re working on.” I provided examples. Literal examples of good and bad standup messages.

Good standup message:

> Yesterday: Finished the OAuth integration, all tests passing.
>
> Today: Starting on the password reset flow.
>
> Blockers: Need design feedback on the reset email template.

Bad standup message:

> Yesterday: Working on auth stuff.
>
> Today: Working on auth stuff.
>
> Blockers: None.

The same thing for changelogs. The same thing for All-Hands presentations. I showed people exactly what I wanted to see.

**Be more explicit than you think you need to be.** What seems obvious to you is not obvious to everyone. Provide examples. Provide templates. Show, don’t just tell.

### Be Open to Feedback

As I mentioned, one-third of my 1:1s was about “Process.” I always directly asked people, “Anything we can be doing to make you more productive or happier?” This is where people often shared their dislikes about some of what I just talked about.

Similarly, as part of our regular “Engineering All-Hands” (which I held every 2-3 weeks), we had a “Tools and Processes Retro” every few months. This was another place where people could express their thoughts.

I did not always do what people asked for. Posting daily standup messages (and reminding people to post them) was deeply unpopular, but it was required for a remote team. The deploy verifications were another common pain point (due to deploys sometimes getting delayed behind other deploys), so I relaxed the requirements to check them daily versus “immediately after deploys.” You learn and adjust.

### It’s Not About the Numbers, but Numbers Matter

You’ll notice that the system wasn’t about the numbers as much as creating a culture of cadence and high-performance output which resulted in quick outcomes.

At the same time, I did sometimes put numbers on things—often as a way to verify my intuitions and assumptions. Whenever I felt like someone was falling behind, I quickly gathered their recent contributions from various artifacts and calibrated against their teammates. I didn’t do anything anyone else couldn’t have done for themselves so there wasn’t room for debate.

You also need to look at the numbers in context; often they will tell you a part of the story. For example, one time numbers told me that someone was working on something really complicated—there were a lot of PRs but not a lot of deploys. That was my hint that I didn’t scope the project correctly. Sheer number of PRs would have been a bad indicator.

And yes, there were also times the numbers told me that someone was falling behind. Since I used practically all public numbers, that made a hard conversation about performance at least slightly easier by grounding things in reality versus feelings.

## Measurement as a Tool, Not a Weapon

Here’s what I want you to take away from this: measurement isn’t the enemy. Bad measurement is the enemy.

When you measure the wrong things—lines of code, number of commits, hours logged—you create dysfunction. **When you burden engineers with measurement overhead, you reduce productivity instead of improving it and create enemies.** When you use metrics as a weapon to punish people, you destroy trust.

$$ \text{Trust} = \frac{\text{Transparency} \times \text{Fairness}}{\text{Surveillance}} $$

But when you measure thoughtfully, with respect for people’s time and a focus on visibility rather than control, measurement becomes valuable. It helps you see what’s actually happening. It helps you identify problems early. It helps you understand patterns and improve over time. It helps you, as well as the people being measured.

The system should work for your engineers, not against them. If your measurement system makes engineers less productive, you’ve failed. If it makes them feel surveilled and distrusted, you’ve failed. If it becomes an end in itself rather than a means to building better products, you’ve failed.

Build a system that gives you visibility while letting engineers focus on what they do best: engineering. That’s the goal. Everything else is details.

---

> 💡 Off by One is written by Can Duruk. He is the former CTO and co-founder of [Felt](https://felt.com) and an early Uber engineer. Reach him on Twitter [@can](https://x.com/can) or [can@duruk.net](mailto:can@duruk.net).
