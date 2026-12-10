---
title: "The alarm that nearly stopped the Moon landing"
hook: "Minutes before Apollo 11 touched down, the guidance computer flashed an error nobody on the crew had seen in flight, and a 26-year-old in Houston had seconds to decide."
short: "During the Apollo 11 descent in July 1969 the guidance computer raised 1202 and 1201 alarms, meaning it was overloaded and had dropped less important tasks. Flight controller Steve Bales, helped by his support engineer Jack Garman, called “go” because the computer was still flying the craft. The cause was spurious data from the rendezvous radar."
kind: event
era: "20 July 1969"
glyph: "1202"
topics: [space, technology, history]
modes: [story, strange, learn-in-5]
conversationStarter: "Apollo 11 nearly aborted its landing over a computer error code, and what saved it was a cheat sheet and a computer that knew which jobs to drop."
connections:
  - to: stanislav-petrov
    kind: same-pattern
    why: "Another case where a person judged an alarm correctly instead of reacting to the machine’s first signal."
  - to: computer-bug
    kind: related
    why: "A famous early lesson in how software failures are found and understood."
  - to: pale-blue-dot
    kind: related
    why: "Another moment from the space age where a small human decision sat inside a vast enterprise."
claims:
  - text: "The Apollo 11 guidance computer raised several 1202 alarms and a 1201 alarm during the powered descent to the Moon."
    status: established
  - text: "The alarms meant the computer was overloaded and restarted, dropping lower-priority tasks while keeping the essential guidance jobs running."
    status: established
  - text: "Guidance officer Steve Bales made the call to continue, supported by his deputy Jack Garman, who had prepared a list of alarm codes beforehand."
    status: established
  - text: "The overload came from spurious signals from the rendezvous radar, which was running during the descent."
    status: established
  - text: "Sources differ on the exact switch setting and on the precise percentages of computer load involved."
    status: disputed
sources:
  - title: "Apollo 11’s “1202 Alarm” Explained"
    author: "Vintage Space (Discover Magazine)"
    year: 2018
    url: "http://blogs.discovermagazine.com/vintagespace/2018/01/05/apollo-11s-1202-alarm-explained/"
    type: article
  - title: "Apollo 11’s Momentous Landing Came Down to One Tough Call"
    url: "https://www.space.com/apollo-11-guidance-officer-remembers-moon-landing-drama.html"
    type: article
  - title: "Apollo Guidance Computer"
    url: "https://en.wikipedia.org/wiki/Apollo_Guidance_Computer"
    type: reference
  - title: "Jack Garman"
    url: "https://en.wikipedia.org/wiki/Jack_Garman"
    type: reference
---

On 20 July 1969, as Neil Armstrong and Buzz Aldrin descended towards the Moon, a warning appeared on their computer display: **1202**. Neither had seen it during a flight, and the crew asked Houston what it meant.

## What the alarm said

The Apollo guidance computer had only a tiny memory by modern standards, and it juggled many jobs at once. The 1202 alarm signalled an **executive overflow**: the computer had more work queued than it had room for. Its designers had built it to cope. It **restarted, dropped the less important tasks and kept running the vital ones**, such as guidance and steering.

## The call in Houston

The decision fell to the guidance officer, **Steve Bales**. Before the mission, his support engineer **Jack Garman** had written out a list of the computer’s alarm codes and what to do about each. When 1202 appeared, Garman could tell Bales that if it did not keep recurring, the landing could continue. Bales told the flight director that the team was **“go”**. A related **1201** alarm followed, and he gave the same answer.

## Where the overload came from

The cause was the **rendezvous radar**, which was switched on in case the crew had to abort and rejoin the orbiting module. Electrical quirks made it send a stream of false signals to the computer, using up processing time the landing needed. Accounts disagree on the exact switch setting and on percentages, so treat precise numbers with caution.

## Why it is worth telling

The story is often told as luck. A better reading is that **it was preparation**: simulations had exposed the alarm beforehand, one person had made a cheat sheet, and the software had been designed to fail gracefully, shedding work instead of crashing. The software team at MIT’s Instrumentation Laboratory, led in software engineering by **Margaret Hamilton**, built the computer’s priority system.

<!-- deep-dive -->

Because accounts differ on technical details, the safest claim is the broad one: the computer was overloaded, recovered by design, and a trained team judged correctly that the descent was safe to continue. Mission planners later arranged for the radar to be handled differently before the ascent.
