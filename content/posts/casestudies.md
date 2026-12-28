+++
title = "Sitebolts Case Studies"
date = "2026-12-30"
description = "SB Case Studies Over the Years"
draft = true

+++

**Case Study 1: Millions of Pageviews and a Breaking News Cycle**

*How we keep a high-traffic digital publication online when everyone's reading at once.*

**At a Glance**

- Sector: Digital Media
- Service Line: Monitor
- Engagement: Multi-year retainer (5+ years, ongoing)
- Key Number: 5M+ monthly pageviews, sustained at optimized infrastructure cost

**When We Got the Call**

A digital publication with an international audience covers items with an audience that shows up in waves. Traffic doesn't follow gradual or regular patterns, so when a major story breaks or an important period of coverage begins, things uh...spike. The consequences of downtime are more than just an annoyed user base. A major media site that goes down during a breaking event does more than lose views or clicks, it loses trust with its reader base. Once people leave, they don't often come back.

When we started working with them, the initial baseline was pretty standard and the spikes were manageable during real time events. The infrastructure held for the most part without any crazy calls. 

Their rapid growth is what changed things. After we fully stepped in to handle things, their reader base and general traffic levels started growing exponentially. The original baseline and spikes reached new levels, orders of magnitude above the expectations. Their infrastructure handle these spikes and the team managing it didn't have a systematic approach to preparing for predictable high-traffic events.

**What We Actually Did**

The usual approach most people take in scenarios like this is kindly referred to as "vertical scaling" aka throw money at bigger servers and leave them running. We took a bit of a different approach. We keep the baseline infrastructure at it's standard allocation. But we also requested their perspectives on planned dates and expected major coverage periods. When a major period approaches, we have scheduled scaling events to double the standard stats using CPU-and-RAM-only resizing, which means we can scale back down afterward without being locked into a larger (and more expensive) disk tier. While this leaves open unknown unkowns, we've found this takes care of 80% of the scenarios that we were brought in to handle.

Over time, we've begun establishing best practices and runbooks, with our scheduled scaling events following best practices for risk mitigation: 3 day buffers on changes before high traffic events, weekend verifications, and built in cool down periods. Nothing terribly complex, but discipline and some documentation go a long way.

Outside of these operations, we provide strategic advisory on things like architecture, cost benefit analysis, and infrastructure optimization. Things like vendor evaluation and benchmarking costs and performance across providers. We do this on an ongoing basis to make sure our recommendations and implementation are staying up to date with the changing landscape. 

The thing that ties this all together is Sitebolts Monitor. We deployed our monitoring platform, specifically our WordPress setup with Perfmon to get real-time visibility into things like server performance, application health, and traffic patterns. When a social media post drives an unexpected traffic spike, we see it in Perfmon before we see it in analytics. 

**The Numbers**
- Monthly pageviews: 5.41M
- Monthly visits: 4.83M


**What Happened Next**

We began with infrastructure management to help them scale during their ramp up period and grew into a deep relationshop that has stretched across multiple coverage cycles and incidents. This relationship has evolved into a retainer where we combine our monitoring platform with our runbooks to find and solve problems before they ever reach the reader base. Our platform gives us the signals and data to make our hands-on operations something that this digital publication can rely on when the story is breaking. That's the only thing that matters for a site that lives and dies on being up when things are happening in real time. We don't just close out tickets, we solve business problems.


**Case Study 2: The System Nobody Wanted to Touch**

*How we inherited an undocumented operations platform and turned it into the most productive engineering engagement we run.*

**At a Glance**

- Sector: Healthcare
- Service Line: Monitor, Pulse
- Engagement: Initial project to retainer
- Key Number: Some better way to frame our value


**When We Got the Call**

A healthcare organization with nationwide operations built and ran their business on an in-house platform that held...uh everything for them: intake, document management, task tracking, compliance reporting, coordination between sites, you name it. The platform (sort of) worked.

The problem was everything that came after the initial build. There was no documentation, no handoff notes, runbooks...nothing, not even boxes and arrows sketched on the back of a napkin. The system and codebase was a blackbox processing criticial daily operations, the original team wasn't fixing bugs or answering tickets, and every change (no matter how small) always had the invisible risk of breaking something that nobody really understood.

Around the same time, this organization had crossed our paths due to their interest in our business intelligence platform. Our initial roll out of an analytics layer for their reporting went well enough that they wanted to expand the relationship. After some initial discovery calls and advisory chats, we realized the gap wasn't more systems or tools or SaaS vendors, the gap was the lack of ownership over the technology that underpinned their business. Basically, they needed someone who would pick up the phone when things went down.

**What We Actually Did**

When we first came in, the approach was pure discovery and triage: knowledge transfer, full codebase audit, dependency mapping, supply chain analysis, and security review using Siteboltss Monitor. This phase is built on top of both Sitebolts Monitor (our proprietary monitoring platform) and our work studying the supply chain of software. This phase involved things like mapping every integration point, documenting the database relationships, and actually looking at the data behind every external API call. We needed to understand the system first, before touching or changing anything that could break something else on the other side. We needed to remove the unknowns (or uh, at least minimize them.) We achieved it through the visibility and analysis that Monitor gives our team.


After that...we started shipping. The work we deployed focused on things like:

- redesigning their intake and payments workflows to support both their new business model pivot and new payment rails
- rebuilding the document management system for reliability and compliance
- building an entirely new communications system for their staff and users across 3 different channels (e.g fax, chat, etc)
- scaling the platform to support new market expansion and location specific needs

We did all this while simulatenouslyt addressing day to day bugs and operations while hardening their secuirty and compliance posture across the stack with technical, administrative, and physical safeguards. At the end of the day though, the cadence and throughput from our team paints the picture clearer than any feature list:

since we came in, we pushed 56 production releases, merged approximately 1,008 pull requests, and closed 531 tickets. The goal was never to simply maintain a legacy system; it was (and continues to be), building and operating a complex system that evolves with the business and its users in production.

**The Numbers**

- Production releases in a 5-month span: 56
- Pull requests merged: ~1,008
- Tickets closed: 531 (out of 595 opened)

**What Happened Next**

We began with an analytics project and the deployment of our business intelligence software. Everything that happened afterwards came from trust. Trust that our team could understand their needs, trust that our platform could monitor their system, and at the end of the day, trust that our team could handle their most critical problems. That's the pattern behind all our best realtionships. 

At the end of the day, no one signs up for a full technology partnership on day one. They initially sign up for something that solves an immediate pain point, and then they ask what else we can do. After all, we don't just close out tickets. We solve business problems.