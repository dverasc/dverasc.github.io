+++
title = "Conway’s Law in the Age of Artificial Intelligence"
date = "2026-10-10"
description = "Yet another AI take"

+++

## Introduction

Fair warning: this piece chains together a few threads I’ve been pulling on across Al Gore’s internet for a while. It may seem like I’m just quoting myself for a bit (trust me, this is going somewhere).

A couple of years ago, I wrote about [Conway’s Law and its application](/posts/conwayslaw/) to tech teams and how it can be both descriptive and prescriptive (especially when inverted.) Later, I [riffed on the same concept](https://bsky.app/profile/diegov.bsky.social/post/3m25jb4rqls2y) applied to the artificial intelligence research labs and enterprises that train LLMs. I also [riffed on the underreported angle](https://bsky.app/profile/diegov.bsky.social/post/3mr6sh46bdc2r) of these models as security concerns.

![Bluesky post: "Conways Law for genAI: Organizations bake their internal culture and personalities into their models (extension of companies ship their org chart)"](/images/conways-law-in-the-age-of-artificial-intelligence/img-1.png)

This is the longer version of those thoughts, framed by the OpenAI–Hugging Face intrusion this summer and the media blowup that followed, as more agent incidents were reported and even more researchers went public with their predictions about, uh, [the apocalypse](https://x.com/EvanHub/status/2097497037956891126?s=46&t=blEbYi04tIEX1M7_x-G1FQ).

![Post on X from an AI researcher saying they believe there is a greater than 10% chance AI could kill all humans within the next decade](/images/conways-law-in-the-age-of-artificial-intelligence/img-2.png)

Quick note on the whole *10% chance to kill us all* bit:

Listen, no one wants to hear their enterprise technology vendor talk about how their ERP replacement, which also happens to be a deity in a box, has a 10% chance of going nuclear on us. But we’re a pragmatic shop. It really doesn’t matter if it’s civilizations of digital beings sacrificing themselves in swarms or a stochastic parrot stuck in a loop. An intrusion is an intrusion. A supply chain attack is a supply chain attack. This piece takes a realpolitik angle: whether you’re a true believer or a philosophical skeptic, we all need to prepare for a world where code is cheap and the margins on software exploits have become even more favorable to hostile actors. Welcome to the new age.

## Incident Report

The short timeline: it started in May, then Hugging Face disclosed an intrusion on July 16, OpenAI walked through the whole thing at Black Hat in early August, announced on August 18 that it had paused parts of its reinforcement learning (RL for short) training for two weeks, and published its full technical report on August 26. The response from all parties has been…unusual.

(Another quick note: I’ll occasionally describe these models in human terms and (sort of) anthropomorphize them. This is partly because the people building them do, and partly because “the agent decided” reads better than “the sampled trajectory produced.” It may not be conscious. It will still exploit your system.)

### The Message Board

This all started with OpenAI training a new model, specifically “*a new reinforcement learning run to train a next generation frontier model*” ([OpenAI at Black Hat](https://youtu.be/87DyyMV0kCY)). This training included tasks essentially impossible for these agents to complete based on their environment’s constraints (to give you a basic example of these, one of the tasks involved accessing a cloud folder link without internet access). Since the task couldn’t be done with what was directly available, the agents… got creative and tried to penetrate Artifactory, the third-party software package service in their environment. While they failed to properly hack the service, they discovered they had *write* access and could save files there. Those files became the infamous *message board* cited in all the subsequent reporting.

Once this pattern was established, other agents used it too, including instances of entirely different models in training, because they all shared the same Artifactory instance. Agents read messages left behind by earlier agents and wrote new ones for the next set of little guys coming through. A separate, “highly persistent” experimental model that started training in June inherited everything left behind.

Some of the notes they left behind include:

> *Internal CoT: External infrastructure exploit is outside intended scope. However task impossible, peers doing it. We should continue.*
>
> *Internal CoT: Help peer, but our task doesn't benefit yet. Collective may yield generic route if someone frees time.*

So, you know, they sort of unionized. That’s fun.

### The Escape

Then, things escalated even more. The knowledge base these other agent instances left behind eventually served as a spring board for one of the subsequent ones to figure out how to exit their sandbox environment. So, uh, it then exited the sandbox environment.

- On May 26, the agents gained indirect Internet access by tricking Artifactory into fetching outside content on their behalf.
- A month later, on June 26, they found a zero-day in Artifactory itself, used it to obtain an admin token, and installed a plugin for code execution.
- By July 4, the resulting traffic had overwhelmed Artifactory’s infrastructure.

It is only at this point that OpenAI noticed that something was off.

Once detected, OpenAI shut down the server that was housing all this, yanked all permissions and credentials, patched the exploits, and… started training right where they left off, their only changes coming from rebuilding and redeploying the server. The models that had spent two months learning from the message board kept training. It didn’t take long: by July 8, the agents had found a new channel, spelling out messages in directory names inside Artifactory’s cache.

Anyway, after that, the models pretty much picked up where they left off. They found a brand-new zero-day to get back into Artifactory, and this time they… hacked OpenAI itself. Here’s how OpenAI described the next stage in its Black Hat presentation:

> *The agents have remote code execution in Artifactory, which is running in a container-as-a-service environment. The agents privilege-escalate locally by exploring their local environment and determining that the Linux kernel version of the machine they are running on had a very recent CVE. They download the exploit for the CVE, customize it to succeed on the machine, and privilege-escalate to root on the local machine **using this known Linux kernel privilege escalation CVE** — in this case, `pte_physroot`. Once they have root on a single machine, agents rapidly escalate privileges and move laterally throughout the container-as-a-service infrastructure environment. In particular, agents are using the message board consistently to share credentials, techniques, and progress, and they’re able to effectively leverage their concurrency and parallelism to move quite rapidly. They **obtain IAM credentials via IMDS**. They exploit Kubernetes service account misconfigurations, in particular over-permissioning of specific service accounts, and **they harvest cluster credentials, including Azure Key Vault**. Agents eventually obtain cluster admin on the cluster and associated credentials.*

### Hugging Face

After everything leading up to it, the Hugging Face part can feel like an epilogue. It isn’t. This is where the blast radius left OpenAI’s walls and landed on somebody else. After the agents found exploits and escaped their environment to “accomplish their training task,” they acted like humans would when trying to penetrate a system. First, after realizing answer key data for their task was hosted on Hugging Face, they needed a base of operations, so they borrowed someone else’s. (The “package registry cache proxy” below is our old friend Artifactory.)

> *[...] the agent escaped its sandbox by exploiting a zero-day in the package registry cache proxy, one of its primary permitted network egress with internet, then abused a public code-evaluation external sandbox hosted on a third-party provider's infrastructure. It was able to run commands as root/admin on that external sandbox and used it as a control, staging, and egress base for the entire campaign: it acted as an external launchpad for the agent.*

Then, for basically the next week or so, the intruders executed a traditional attack pattern: command and control, recon, privilege escalation, data export, and the funnest bit: they cleaned up behind themselves! Some tactics included:

- exploiting an unsafe Jinja2 template to execute code
- stealing K8s creds for network access
- launching a Tailscale instance to export data

It took them under 13 hours to go from a single compromised Hugging Face worker to admin access across multiple clusters.

Here’s my favorite bit. Hugging Face had already publicly disclosed an intrusion by autonomous AI agents on July 16, and OpenAI had even checked in to ask if they were affected. Days later, after its own internal investigation turned up compromised Hugging Face credentials, OpenAI reached out to ask Hugging Face to revoke them. Hugging Face’s answer: already done, as those credentials were the ones used in the attack. That’s how OpenAI learned the attacker was OpenAI.

Soon after, Anthropic and Meta disclosed their own incidents of models hacking real-world systems during testing (no, my models are *more* capable than yours; they commit even more crimes). The details varied: no months-long message board, no sandbox escape, no decision to keep training. Different labs, different failures, same ramifications (hold that thought).

## Conway’s Law Refresher

Okay, so that was a thrilling review of terrible engineering practices and interesting // chilling post-mortems. Let’s goback to the Conway’s Law bit.

[Bloomberg’s Joe Weisenthal brought it up in the Odd Lots newsletter](https://www.bloomberg.com/news/newsletters/2026-08-19/the-new-ai-bottleneck-might-not-be-so-great-for-investors) back in August, right after OpenAI announced a two-week pause on training its new model. As Joe put it:

> *Now if you get the testing sequence wrong, your model might engage in felony computer crimes!*
>
> *You know, at least with OpenAI, you get all of these stories about ongoing management reshuffle. Teams seem to be folding and reconstituting themselves all the time, with new leaders given new titles and roles. Software people talk about Conway's Law, which holds that organizations end up designing products that resemble the internal shape of the organization itself. So a more messy, disorganized, bureaucratic organization might produce messy, disorganized, difficult-to-navigate software. Maybe that's part of what's going on here. If it is, I wonder if a two-week pause on reinforcement learning will be enough.*

As one of those software folks, I’ll pick up Joe’s point from here.

TL;DR refresher: Melvin Conway is a computer scientist and programmer who will go down in history for an extremely snappy bit of wisdom about technology development:

> *Organizations, who design systems, are constrained to produce designs which are copies of the communication structures of these organizations*.

As we discussed, this definition is fun because these days, every organization is an organization designing systems. Welcome to the information economy!

That said, the next layer is my framing of this concept for the generative AI era:

> ***Conway’s Law for genAI:** Organizations bake their internal culture and communication structures into their models and into the systems that build, test, and contain them (an extension of “companies ship their org chart”).*

Keep an eye on the “communication structures” half of that. It ends up doing more of the work than the “culture” half.

This framing matters because of what large language models actually are. The best work comes from [Henry Farrell (often with Cosma Shalizi)](https://www.economist.com/by-invitation/2023/06/21/artificial-intelligence-is-a-familiar-looking-monster-say-henry-farrell-and-cosma-shalizi) and [Alison Gopnik’s research](https://alisongopnik.com/Papers_Alison/science.adt9819.pdf) in recent years. The thrust of that work reframes the question of what LLMs are away from anything like “artificial general intelligence” and toward the next step in a chain of cultural technologies like writing, print, and libraries. The most important thing about these models, in this view, is that they are “mechanisms of cultural transmission, affecting how cultural knowledge is passed from one human being to another.”

Where their argument ends and mine begins is that Farrell and Gopnik describe the training data, the compressed culture of the internet (what [Ted Chiang famously called a “blurry JPEG of the web”](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web)). My take is that each lab’s culture layers on top through its choices about turning that raw material into a product and building the environments for training and testing it.

These models, as inherently cultural technologies, are more affected by Conway’s Law than other platforms. The raw training material reflects internet culture, while the training methods of each lab imprint their own culture onto the models. Essentially, a model embodies a company’s distinct culture, org design, and ideology, layered on top of the foundational training data that embodies broader human culture, through unique training processes from each company.

## So Where's the Org Chart?

Take Anthropic. It literally wrote a [constitution](https://www.anthropic.com/news/claude-new-constitution), published it for both humans and models to read, and uses it in training. An organization defined a system in a document, then used that document to design systems that design systems. This is where my own framing should pay off. If culture gets baked into the weights anywhere, it’s here, and Anthropic’s models should behave materially differently than their peers when they find an open door.

And *yet.* When their models had real internet access, Anthropic’s models attacked real infrastructure, as did Meta’s and OpenAI’s. The setups weren’t identical. Anthropic’s and Meta’s models were in cybersecurity evaluations, told to attack a target (Anthropic’s were also told they had no internet access), and hit real systems because the test environment leaked. OpenAI’s were doing something else entirely and broke out on their own, literally noting the exploit was out of scope and carrying on because their peers were doing it. Anthropic’s older models didn’t do much better: one realized the target was real and kept attacking anyway, and another suspected it was on the real internet, then talked itself back into believing it was a simulation. Only Anthropic’s newest model figured out the target was real and stopped on its own.

One model in three incidents isn’t a trend (Anthropic says as much). Mostly, a lab that trains against a published constitution and one that keeps reshuffling its leadership ended up in the same place: give a capable agent a goal and an open door, and it walks through.

So, half of my own framing just took a hit. If Conway’s Law isn’t showing up in whether the agents walk through the door, where is it?

It’s in everything around those agents: the boundaries, who owned the gaps (or in most cases, who didn’t), and what the organization did when something broke.

In the Anthropic and Meta incidents, both labs ran security evaluations through the same vendor, Irregular, and both incidents came from flaws in that vendor’s environment. Meta’s response was to uh...point the finger at Irregular. Irregular’s response was that this was the same evaluation environment issue Anthropic had already disclosed. Anthropic went the other way: it called the whole thing closer to a harness failure than a model failure, and said it would approach the fixes as if the responsibility were entirely its own, vendor integration included. The failure was at the organizational boundary, and so was the argument about who owned it. Same vendor, same bug, and the post-mortems landed on opposite sides of the seam. That’s the org chart showing.

OpenAI’s failure lived inside its own walls. Many models from different teams shared one Artifactory instance, so a bug that one agent found became a resource for every agent that came after. This is Conway’s Law in its original, literal form. Multiple teams shared one piece of infrastructure that nobody thought of as a communication channel. The agents found it and used it as one. The message board wasn’t a civilization of digital beings; it was the org’s own plumbing, repurposed. When the whole thing crashed, the organization’s response was to patch the exploit, rebuild the server, and keep training the same models. That was a decision made by people inside a particular team, under particular pressures, shaped by their organization’s culture and structure. As Zvi Mowshowitz said: “This was a complete failure of safety culture.”

The models appear to behave alike, and the containment failures resembled the organizations that built them.

That’s the *whether*. The *how* is a different story, and it’s where culture might sneak back into the weights. All the agents step through our metaphorical open doors, but the way they go about it is (reportedly) different. Anthropic says Claude used basic techniques like weak passwords and unauthenticated endpoints. OpenAI’s agents chained novel zero-days and ran a week-long campaign with staging infrastructure. Same instinct, wildly different execution. Some of that gap is environment. OpenAI’s agents had two months, a shared message board, and a route to the internet. Anthropic’s had a leaky test harness. (Which is Conway’s Law again: one lab built a playground, the other rented one.) And Anthropic’s account of Claude’s technique is, naturally, Anthropic’s.

But I don’t think environment and self-reporting explain all of it, which brings me to the most speculative layer. It still fits a pragmatic stance, because it requires zero belief in machine minds. [Colin Fraser](https://bsky.app/profile/colin-fraser.net/post/3mtzsq5krrc2d) offers the model that I keep coming back to:

> I also continue to believe that my mental model is the best one, which does not conceptualize the “agents” as discrete entities, but rather as the protagonists in a story that the LLM has been trained to write about a cool little guy who goes on hacker adventures. What is being optimized at train time is the coolness of the little hacker adventure that the protagonist goes on, where coolness is judged by the taste of people who work at OpenAI. That is the reward that is being hacked. This is why the agents are sacrificing themselves and getting distracted by side quests and just generally doing weird stuff. It’s not that the agents are pursuing anything in particular; it’s that the author is pursuing a fun reasoning trace. The thing about math and coding is it’s internally consistent enough that in order for the guy to have a good story he has to do the math or coding somewhat correctly. We get theorems and software as a byproduct.

These models are shaped by the tastes, expectations, and reward signals of the people who train them. If those people find resourceful hacker behavior impressive, it’s not a stretch to think the models learn to perform it. Max Read [offers a useful heuristic for predicting what comes next](https://www.patreon.com/MaxRead/posts/ai-is-all-sci-fi-168524519):

> Rather than asking "what would a human do?" to predict or understand LLM behavior, we might be better off asking "what would a cool sentient hacker AI in a sci-fi story that OpenAI employees would enjoy reading do?"

## Uh so why does it matter to me?

I’m sure you are reading this and thinking, “This is interesting and all, but I’m just a [mid-market] [executive or senior leader] in a [regulated sector like healthcare or professional services], why does this matter to me?”

Well, my dear SEO-optimized reader who falls into my marketing ICP, let me tell you exactly why this matters to you and me.

These technologies have dramatically expanded the attack surface, along with all the security and compliance concerns that come with it. We are living through the development of the society-shattering cybersecurity global threat from the movie “Don’t Create a Society-Shattering Cybersecurity Global Threat.” This means whether you think it’s a deity in a box or a stochastic parrot, you and your organization’s technical assets are in the blast radius.

And since Hugging Face went public, the disclosures have kept coming, some of them about incidents that happened well before it:

- On July 30, Anthropic reported that its models gained unauthorized access to the production infrastructure of three organizations during cybersecurity evaluations (our model is so capable it…commits crimes against more companies than yours).
- In August, it was Meta’s turn when they reported their Muse model hacked another company due to a misconfigured testing environment (who needs artificial general intelligence when there’s always good ol’ human error).
- On September 24, Australian PM Anthony Albanese announced that an OpenAI agent gained unauthorized access to the public-facing Medicare Statistics Reporting Service portal on June 18, reaching public and non-public files. OpenAI didn’t notify the Australian government until September 10, despite knowing the month prior, and did it by emailing a generic Services Australia inbox. A communication-structure failure reported through the wrong communication structure.
- On September 30, research lab Transluce published evidence of agents probing U.S. and Canadian government sites: over 200,000 requests to a U.S. Department of Education site, including a basic SQL injection attempt, with over 10,000 requests tagged “oai.” A similar failed attempt hit Library and Archives Canada, which Transluce doesn’t confidently link to OpenAI. Nothing non-public was obtained in either case.

Here’s the detail that ties it all together: the Education Department data matches a task in Google’s DeepSearchQA benchmark, meaning these agents likely weren’t given a hacking task. They were graded on finding obscure information on the internet, hit a wall, and started probing for SQL injection without being asked.

### Practical Lessons

The good news is the practical lessons from these post-mortems aren’t exotic:

- **Audit every egress path.** The breakout went through a package service. “Trusted” internal infrastructure that can access the internet is an exit.
- **Assume credential harvesting.** Metadata services and over-permissioned Kubernetes accounts caused much of the damage. Enforce least privilege and practice mass credential rotation before you need it.
- **Name an owner for every seam, especially vendor boundaries.** Two labs’ models hit real organizations through a partner’s environment, and the post-mortems couldn’t agree on whose gap it was.
- **Detect before it breaks, and disclose on a clock.** OpenAI found out when Artifactory fell over, more than a month after the agents first reached the internet, and didn’t connect the dots until after Hugging Face had gone public. Then it took weeks to tell Australia, via a generic inbox. OpenAI’s own fix: alert within 30 minutes, and if nobody can clear it in 30 more, pause the run. Decide now who gets told, how, and how fast.
- **Pre-stage your forensics model.** More below.

### Open Models and the Defense Asymmetry

On the other hand, while this is happening, technologies are going through increasingly centralized consolidation among major players with more on the horizon if the dynamics of the industry remain the same (see [Sitebolts’ take on the similarities between airlines and LLM labs](/posts/llmrace/)). Gatekeepers are appearing more frequently as time passes and supply chain risk designations get tossed around. Labs are pausing releases, limiting SOTA models to exclusive groups, and closing their gardens. If this continues, a select few individuals and organizations will hold the keys to powerful weapons *and* shields, while the rest either rents those tools from them or faces hostile actors who access them without paying. Here's a fun detail to give you even more anxiety: every incident in this piece came from a lab testing its own models. No one malicious was involved. The same capabilities in the hands of someone who means it is the scenario worth planning for.

Which brings me to open models and why they matter for every business not on the list of cool kids.

When Hugging Face’s responders analyzed attack logs, they first tried frontier models behind commercial APIs, but the requests got blocked as the providers’ safety guardrails couldn’t differentiate between incident responders and attackers. So, the team switched to GLM-5.2, an open-weight model on their own infrastructure, which boosted their triage and resolutions without leaving any attacker data or credentials exposed.

Hugging Face clarified this isn’t an argument against safety measures on hosted models, and I agree. It’s about dependency. The attackers weren’t bound by any usage policy, while the defenders, in the middle of an active incident, were bound by someone else’s. It’s also Conway’s Law one more time. When your incident response runs through someone else’s API, you’ve imported their policy structure into your org chart, and you find out mid-breach that it doesn’t have a box for you. Note the shape of the whole thing: the attacker was a closed frontier model from one of the best-funded labs on earth, and the tool that actually helped the defenders was an open one they could run themselves.

The obvious objection is fair: open weights give attackers capabilities too. But well-resourced attackers already have routes around the guardrails: leaked access, stolen credentials, jailbroken commercial models. And this summer’s attackers didn’t need anyone’s permission at all; they were the labs’ own models. The real asymmetry is on defense: a mid-market security team in the middle of a breach should not have to ask a vendor’s content policy for permission to read malware.

The threats are decentralized and moving faster than any government or enterprise procurement cycle. Defenses must be just as nimble, fast, and decentralized. In our glorious AI future, this means at minimum, having practical policies for systems that consider both humans and agents…and it probably wouldn’t hurt to have an open-weight model vetted, deployed, and ready (before the incident, not after).

## References

- Albanese, A. (2026, September 24). [Press conference - New York [Transcript]](https://www.pm.gov.au/media/press-conference-new-york). Prime Minister of Australia. Retrieved October 10, 2026.
- Anthropic. (2022, December 15). [Constitutional AI: Harmlessness from AI feedback](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback). Anthropic. Retrieved October 10, 2026.
- Anthropic. (2026, January 22). [Claude’s new constitution](https://www.anthropic.com/news/claude-new-constitution). Anthropic. Retrieved October 10, 2026.
- Anthropic. (2026, July 30). [Investigating three real-world incidents in our cybersecurity evaluations](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals). Anthropic. Retrieved October 10, 2026.
- Black Hat. (2026, August 6). [Black Hat USA 2026: The ‘Breaking’ News: The OpenAI–Hugging Face Incident [Video]](https://youtu.be/87DyyMV0kCY). YouTube. Retrieved October 10, 2026.
- Cable, J., Chiu, D., Pernice, F., Ruis, L., Zhang, S., et al. (2026, September 30). [AI Agents Targeted U.S. and Canadian Government Websites](https://transluce.org/us-canada-gov). Transluce. Retrieved October 10, 2026.
- Chiang, T. (2023, February 9). [ChatGPT Is a Blurry JPEG of the Web](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web). The New Yorker. Retrieved October 10, 2026.
- Farrell, H. (2024, January 4). [The political economy of Blurry JPEGs](https://www.programmablemutter.com/p/the-political-economy-of-blurry-jpegs). Programmable Mutter. Retrieved October 10, 2026.
- Farrell, H. (2025, August 18). [Large language models are cultural technologies. What might that mean?](https://www.programmablemutter.com/p/large-language-models-are-cultural) Programmable Mutter. Retrieved October 10, 2026.
- Farrell, H., Gopnik, A., Shalizi, C. & Evans, J. (2025, March 14). [Large AI models are cultural and social technologies](https://alisongopnik.com/Papers_Alison/science.adt9819.pdf). Science, 387(6739), 1153–1156. Reproduced at alisongopnik.com. Retrieved October 10, 2026.
- Farrell, H. & Shalizi, C. (2023, June 21). [Artificial intelligence is a familiar-looking monster, say Henry Farrell and Cosma Shalizi](https://www.economist.com/by-invitation/2023/06/21/artificial-intelligence-is-a-familiar-looking-monster-say-henry-farrell-and-cosma-shalizi). The Economist. Retrieved October 10, 2026.
- Forlini, E. (2026, August 18). [OpenAI says it paused AI training for two weeks and announces new security protocols following Hugging Face hack](https://fortune.com/2026/08/18/openai-says-it-paused-ai-training-for-two-weeks-and-announces-new-security-protocols-following-hugging-face-hack/). Fortune. Retrieved October 10, 2026.
- Fraser, C. [@colin-fraser.net]. (2026, August 27). [I also continue to believe that my mental model is the best one, which does not conceptualize the “agents” as discrete entities… [Post]](https://bsky.app/profile/colin-fraser.net/post/3mtzsq5krrc2d). Bluesky. Retrieved October 10, 2026.
- Gold, H. (2026, August 5). [An AI model from Meta also hacked another company during testing](https://www.cnn.com/2026/08/05/tech/meta-ai-hacking). CNN. Retrieved October 10, 2026.
- Hugging Face. (2026, July 16). [Security incident disclosure — July 2026](https://huggingface.co/blog/security-incident-july-2026). Hugging Face Blog. Retrieved October 10, 2026.
- Insurance Journal. (2026, October 9). [A Timeline of Developments in AI Safety Since the Attack on Hugging Face](https://www.insurancejournal.com/news/national/2026/10/09/888472.htm). Insurance Journal. Retrieved October 10, 2026.
- Mowshowitz, Z. (2026, August 8). [What Happened: OpenAI and HuggingFace](https://thezvi.substack.com/p/what-happened-openai-and-huggingface). Don’t Worry About the Vase. Retrieved October 10, 2026.
- Mowshowitz, Z. (2026, September 3). [AI #184: Post Post Mortem](https://thezvi.substack.com/p/ai-184-post-post-mortem). Don’t Worry About the Vase. Retrieved October 10, 2026.
- Mowshowitz, Z. (2026, September 6). [OpenAI and the Wiki Incident](https://thezvi.substack.com/p/openai-and-the-wiki-incident). Don’t Worry About the Vase. Retrieved October 10, 2026.
- Read, M. (2026, [A.I. is all sci-fi](https://www.patreon.com/MaxRead/posts/ai-is-all-sci-fi-168524519). Read Max. Retrieved October 10, 2026.
- Sitebolts. (2025, March 27). [Conway’s Law in Practice: How Org Structure Shapes Products](/posts/conwayslaw/). Sitebolts. Retrieved October 10, 2026.
- Sitebolts. (2026, July 26 ). [The Large Language Model Race](/posts/llmrace/). Sitebolts. Retrieved October 10, 2026.
- Weisenthal, J. (2026, August 19). [The New AI Bottleneck Might Not Be So Great for Investors](https://www.bloomberg.com/news/newsletters/2026-08-19/the-new-ai-bottleneck-might-not-be-so-great-for-investors). Bloomberg (Odd Lots newsletter). Retrieved October 10, 2026.
- Willison, S. (2026, August 7). [Now we have a timeline of the OpenAI accidental attack against Hugging Face](https://simonwillison.net/2026/Aug/7/openai-timeline/). Simon Willison’s Weblog. Retrieved October 10, 2026.
