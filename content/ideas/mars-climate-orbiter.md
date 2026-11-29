---
title: "The spacecraft lost to a unit mix-up"
hook: "In 1999 NASA lost a Mars probe worth about $125 million because one team’s software worked in pound-force seconds and another’s expected newton-seconds."
short: "Mars Climate Orbiter was lost on 23 September 1999 as it arrived at Mars. Ground software supplied thruster data in imperial units (pound-force seconds) while navigation software expected metric (newton-seconds), a factor of about 4.45. Small errors in the spacecraft’s path built up, and it passed far too close to the planet."
kind: event
era: "23 September 1999"
glyph: "N·s"
topics: [space, technology, everyday-life]
modes: [story, useful, didnt-know]
conversationStarter: "A Mars probe was lost because two teams used different units, and the real story is how the check that should have caught it was missed."
connections:
  - to: computer-bug
    kind: related
    why: "A famous software fault, this one with a mission-ending cost."
  - to: karman-line
    kind: related
    why: "Both are about where the safe edge of a planet’s atmosphere lies."
  - to: stanislav-petrov
    kind: contrast
    why: "There, human judgement caught a faulty system; here, a flaw slipped through unchecked."
claims:
  - text: "Ground software reported thruster impulse in pound-force seconds, while the navigation software expected newton-seconds."
    status: established
  - text: "One pound-force is about 4.45 newtons, so the figures were off by a factor of about 4.45."
    status: established
  - text: "NASA’s investigation found the mishap was due to a process failure, not a single person’s mistake."
    status: interpretation
sources:
  - title: "Mars Climate Orbiter"
    url: "https://en.wikipedia.org/wiki/Mars_Climate_Orbiter"
    type: reference
  - title: "The Mars Climate Orbiter Mishap (NASA safety message)"
    url: "https://sma.nasa.gov/docs/default-source/safety-messages/safetymessage-2009-08-01-themarsclimateorbitermishap.pdf"
    type: article
  - title: "Mars Climate Orbiter lost (Physics Today)"
    url: "https://physicstoday.aip.org/news/mars-climate-orbiter-lost"
    type: article
---

On **23 September 1999**, **Mars Climate Orbiter** was due to slip into orbit around Mars. Instead, contact was lost and the spacecraft was never heard from again.

## The mix-up

The orbiter’s thrusters were fired from time to time to keep it on course. Ground software produced a figure for the **impulse** of each firing, and the navigation team used it to predict the path. The navigation software expected **newton-seconds** (metric). The ground software supplied **pound-force seconds** (imperial). One pound-force is about **4.45 newtons**, so the thrust was **underestimated by that factor**.

Each firing added only a small error, but over months of travel they accumulated. The spacecraft arrived much **lower** over Mars than planned, low enough to be destroyed by the atmosphere or to pass beyond it. Reports differ on exact figures, so treat any single altitude with caution.

## Not simply “somebody forgot to convert”

The helpful way to tell this story is that the unit error was the **cause**, but not the whole **explanation**. NASA’s investigation found that the teams did not properly use the project’s **software interface specification**, which was supposed to define just this. A check that should have caught the mismatch did not.

## The takeaway

The lesson is about **interfaces**: where one team’s work meets another’s is where mistakes hide, and “everybody assumed” is not a test. You can bring it up whenever someone says a problem was “just one error”. It rarely is. Compare [the original computer bug](idea:computer-bug) and the human catch in [Petrov’s false alarm](idea:stanislav-petrov).
