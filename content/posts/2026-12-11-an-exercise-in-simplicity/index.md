---
title: "An exercise in simplicity - Martin on a Raspi 3b"
date: 2026-12-13
publishdate: 2026-12-13
draft: false
layout: "encyclical"
tags:
- martin
- overengineering
- local
---

> _is ok: how many shiney rock grug really need anyway?_
>
> <cite class="quote-author">[The Grug Brained Developer](https://grugbrain.dev/#grug-on-saying-no)</cite>

<a class="encyclical-number" id="n1" href="#n1">1.</a> At the moment of writing this, the world is experiencing a wave of CVEs (Common Vulnerabilities and Exposures) never seen before, due to LLMs' superior ability to discover flaws in code. It feels both fascinating and scary at the same time. We marvel at the power of these new tools we created, but we're also realizing they give other people the power to overcome security measures we've relied on for years. In the past two months, nobody could really say to be confident in how invulnerable "our" software is.

<a class="encyclical-number" id="n2" href="#n2">2.</a> I wonder if this will force us as humanity to rethink our exposure to the internet. If our services and data will continue to be exposed to aggressive agents with super-human abilities to exploit security flaws, it'll be hard for us to claim anything is "safe". Internet wasn't a safe place even before LLMs; now I believe it's time to consider even more defensive approaches. We need to rethink about what is exposed online, and stop assuming that old consolidated software is secure.

<a class="encyclical-number" id="n3" href="#n3">3.</a> Martin is _crowded_ with private data. It's actually almost only sensible data. Not only mine, but also that of my family, my friends, my work... and so on. A medical result from a blood exam, some thoughts about Federica's present for her birthday... and so on. Let's be honest, it has never been a good idea to store all this online without a proper privacy and security setup; but I used the tools I knew, and it was the fastest option, and I was excited to build. I accepted the risk. But keeping it online right now is just asking to have your sensible data leaked. It's time to move Martin offline.

<a class="encyclical-number" id="n4" href="#n4">4.</a> Since I moved into the new apartment, I wanted to setup a home lab. Something small, tidy, to dust off the Linux user in me. I was dreaming of buying a new machine for Martin, something with very low consumption, innovative like a board with a RISC-V core... then I looked at the prices online.

<a class="encyclical-number" id="n5" href="#n5">5.</a> I haven't bought any new piece of hardware since LLMs appeared into our lives. I've heard countless times and I've seen countless memes about RAM prices, but I never actually looked at them since I had no need to buy anything new. The price of any "interesting" small home lab computer right now is incredibly high compared to my expectations. I was dreaming of running some local models with ollama... and then I saw how much it would cost me.

<a class="encyclical-number" id="n6" href="#n6">6.</a> It was surprising, a bit frustrating; pushed by the wave of high prices, I had to reconsider my needs. It actually was a useful exercise, because it made me ask myself what is _really_ needed to run Martin right now, which works on a free-tier [fly.io](https://fly.io/) virtual machine with 512MB of RAM. Was I daydreaming about another compulsive buy, moved more by social pressure than real need?

<a class="encyclical-number" id="n7" href="#n7">7.</a> While thinking about that, I found out the old Raspberry Pi 3 a friend of mine gifted me before moving to Australia. It was early 2020, and that machine was already old enough to be considered old and worth giving away for free. Now I had simply forgot about it, it was just an old piece of hardware left there doing nothing - because *useless*.

<a class="encyclical-number" id="n8" href="#n8">8.</a> And yet, looking closely at what my real needs are, the old Raspberry was even more than what I needed: twice the RAM of the virtual machine, and a powerful enough processor for running the little python code Martin is composed of. *IF* I ever need to run a local LLM that would be another problem; but right now, without making assumptions about the future, what I have is more than what I need. It was only attitude towards it that made me blind to it.

<a class="encyclical-number" id="n9" href="#n9">9.</a> On the technical side, I have to admit years of work with cloud providers made me rusty about local networks, servers, containerized deploys. Luckily enough, thanks to LLMs I could learn a lot of things I never got to discover about docker. The end result is a bit more complex than a simple `fly deploy`, but at the core the deploy system is handled by just a bunch of docker commands:
```sh
docker --context martin compose up -d --build
docker --context martin image prune -f
docker --context martin compose ps
```

<a class="encyclical-number" id="n10" href="#n10">10.</a> And that removes _all_ the frustrating complexity of having to deal with more powerful systems, like GCP or AWS. I worried about losing fly.io CLI ergonomicity when moving to bare-bone docker, but now a `deploy.sh` script is all I need to deal with all my needs.
To be clear, I'm not saying more complex tools are redundant or over-engineered; they have their place for enterprise needs. The point of this article is about reasoning on your actual needs, discovering that maybe you don't need a complex solution just because everyone uses that.

<a class="encyclical-number" id="n11" href="#n11">11.</a> Claude is also helping me discover a lot of low-hanging fruit on how to save resources and improve performance in Martin. From how to setup `gunicorn` to save some RAM, to default Debian services I can turn off at boot. The irony is that I don't need to do anything about that right now, as the machine power exceeds my needs.

<a class="encyclical-number" id="n12" href="#n12">12.</a> I've seen first hand the effect of cargo cult engineering, and its negative effect on the industry. Being able to spot a flaw in my reasoning and instead scope down to a way simpler and cheaper solution has been a refreshing experience. Being honest about your real needs  might end up in you not using *[shiney rocks](https://grugbrain.dev/#grug-on-saying-no)*, which feels like a lost opportunity at the beginning, but ends up being actually better in the end.

<a class="encyclical-number" id="n13" href="#n13">13.</a> A final note on fly.io: I really enjoy the spirit the platform is spreading, and this migration off the platform is not at all meant as a criticism. Their [work with sqlite](https://docs.fly.io/litefs), the newsletter content, their way of talking to customers... it is the first time in a while that I found a provider that makes me feel comfortable. They seem genuinely interested in the technical aspect of things, and not just another vercel-like startup eager to scale and make me pay more. If I ever need a cloud service, I'll choose them without thinking twice.

