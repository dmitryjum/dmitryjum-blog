---
title: "When Voice Becomes an Interface: Reflections on Deepgram Speak 2026"
excerpt: "What stayed with me after Deepgram Speak in San Francisco was how a voice agent could handle an interruption while the application kept control of the task."
date: "2026-12-08T12:00:00.000Z"
author:
  name: Dmitry Jum
  picture: "stellar/images/intro_shot.jpg"
ogImage:
  url: "/assets/blog/deepgram-speak-2026/conference-hall.webp"
tags: ["Voice AI", "Deepgram", "CitizenMate"]
---

![Panelists on the Speak 2026 stage in San Francisco, seen from the audience.](/assets/blog/deepgram-speak-2026/conference-hall.webp)

In late October, I attended Deepgram Speak 2026 in San Francisco. I’ve spent much of this year building [CitizenMate](/blog/posts/citizenmate), where people practice for their citizenship interview by speaking with an AI officer. We already use Deepgram for speech recognition, so I went in curious about their new Think-Live and Think-Fast models.

What impressed me most was how Deepgram split the work of a voice agent. One model follows the conversation. It listens for cues in the speaker’s voice, decides when to respond, and handles interruptions. Another model handles reasoning, tool calls, and the task itself.

![The live Deepgram Context Bus demo, with microphone input, conversation events, and the Think-Fast and Think-Live models on screen.](/assets/blog/deepgram-speak-2026/context-bus.webp)

Seeing those pieces work together in real time made the architecture click for me. As a developer, I could see how much control I’d still have over what my application actually does. Deepgram’s acquisition of Daily, the company behind Pipecat, also made me curious about where they’ll take that open, modular approach.

The Krispy Kreme ordering kiosk gave me a smaller example to think about. There were already two glazed doughnuts in the order when someone asked, “Do you have any drinks?” The kiosk suggested coffee, iced lattes, and lemonade chillers. I liked how ordinary that exchange was. You could ask a follow-up right where you were in the order, the way you would at a counter.

<div class="photo-pair">
  <figure>
    <img src="/assets/blog/deepgram-speak-2026/kiosk.webp" width="751" height="1001" loading="lazy" alt="Krispy Kreme kiosk showing a question about drinks above an order for two glazed doughnuts." />
    <figcaption>The Krispy Kreme ordering kiosk</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/deepgram-speak-2026/primer.webp" width="1001" height="751" loading="lazy" alt="The cover of Voice AI &amp; Voice Agents under the purple conference lights." />
    <figcaption>Voice AI &amp; Voice Agents: An Illustrated Primer</figcaption>
  </figure>
</div>

I also came home with a copy of *Voice AI & Voice Agents: An Illustrated Primer*. It’s next on my reading list as I keep exploring what a conversational interface could look like for CitizenMate.
