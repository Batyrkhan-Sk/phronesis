---
title: "The tank-spotting neural network that probably never existed"
hook: "AI students are often told of a network that “detected tanks” but had really learned to tell sunny days from cloudy ones. No one has found the original."
short: "A famous cautionary tale says the army trained a neural network to spot camouflaged tanks, and it only learned that the tank photos were darker or brighter than the others. Researchers who tried to trace it found many versions, going back decades, and no verifiable source. The story is probably an urban legend, but the problem it warns about, a model learning the wrong clue, is real."
kind: story
era: "1960s onwards"
glyph: "🪖"
topics: [ai, technology, psychology]
modes: [story, useful, conversation, learn-in-5]
conversationStarter: "That story about the AI that spotted tanks but only learned the weather? Apparently nobody can find where it really happened, though the lesson is still sound."
connections:
  - to: clever-hans
    kind: same-pattern
    why: "Hans and the supposed tank network both gave the right answers for the wrong reason, by reading a cue nobody intended."
  - to: goodharts-law
    kind: related
    why: "A system rewarded for matching labels can satisfy the measure without learning the thing you cared about."
  - to: eliza-effect
    kind: related
    why: "Both are stories we tell about machines that are easy to believe, and the details matter less than the moral."
claims:
  - text: "The tank story is widely told in AI and machine-learning teaching, in many variants (sunny versus cloudy, day versus night, bright versus dim)."
    status: established
  - text: "Attempts to trace the story have found versions going back decades but no original report, so the standard version is probably an urban legend."
    status: interpretation
  - text: "A real military neural network was trained on tank photos and failed because of the weather."
    status: myth
  - text: "Models learning accidental clues in training data (backgrounds, lighting, photographic style) is a real and well-documented problem."
    status: established
sources:
  - title: "The Neural Net Tank Urban Legend"
    author: "Gwern Branwen"
    url: "https://gwern.net/tank"
    type: article
  - title: "Incident 29: Image Classification of Battle Tanks"
    url: "https://incidentdatabase.ai/cite/29/"
    type: archive
  - title: "The Neural Net Tank Urban Legend (discussion)"
    url: "https://news.ycombinator.com/item?id=36416895"
    type: discussion
---

If you have taken a machine-learning course, you may have heard this one. The army wanted software to find **camouflaged tanks** in photographs. Researchers trained a **neural network** on pictures with tanks hidden in trees and pictures of empty woods. It scored perfectly in the lab, then failed in the field. Someone finally noticed why: the tank photos had been taken on **cloudy days** and the empty-forest photos on **sunny days**. The network had learned to detect the weather.

It is a neat story with a neat moral. Unfortunately, nobody seems able to show it happened.

## Hunting for the source

The writer **Gwern Branwen** collected versions of the tale and tried to trace them. They differ in almost every detail: sunny or cloudy, day or night, bright or dim, American or Russian tanks. Some of the oldest tellers describe it as a **legend** or as possibly apocryphal. His conclusion is that the story, as usually told, is very probably an **urban legend**: a tale passed on by people who heard it from someone credible, none of whom saw a report. The AI Incident Database lists it too, drawing on that same collection of versions.

That is a judgement about the evidence, not proof that no such mishap ever occurred somewhere. What can be said is that the famous account has **no verifiable origin**.

## Why it survives

The story lasts because it is **entirely believable**. Neural networks really do latch onto whatever separates the examples most easily, whether or not it is what humans care about. Backgrounds, lighting and photographic style have all fooled real image classifiers. A teacher who tells the tale is describing something true, just not necessarily something that happened this way.

## Telling it honestly

This is the useful habit: when you pass on the tale, say it is a **parable**. “Here’s a story that may never have happened, but the problem is real” is more interesting, and more accurate, than “this happened to the army”. The tale is itself a nice example of its own moral: a good-sounding clue (a vivid anecdote) that does not guarantee the truth behind it.
