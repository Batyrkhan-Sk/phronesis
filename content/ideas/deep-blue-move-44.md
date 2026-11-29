---
title: "The chess move that may have been a bug"
hook: "In 1997 Deep Blue made a strange move that Kasparov took for a sign of deep intelligence. According to one of its designers, the program simply could not decide and picked at random."
short: "In the 1997 rematch, Garry Kasparov was unsettled by an odd move from IBM’s Deep Blue in Game 1. Murray Campbell, one of the machine’s designers, later told the writer Nate Silver that a bug had made the program choose a move at random. If so, Kasparov read a mind into a malfunction, and the effect may have lingered into Game 2."
kind: story
era: "May 1997"
glyph: "♞"
topics: [ai, history, psychology]
modes: [story, strange, didnt-know]
conversationStarter: "One of the most famous moments in AI may have been a software bug: the world champion was spooked by a move the machine made because it couldn’t decide."
connections:
  - to: computer-bug
    kind: related
    why: "Another case where a software fault, not genius, produced a memorable result."
  - to: moravecs-paradox
    kind: related
    why: "Chess, once thought the peak of intelligence, turned out to be easier for machines than many everyday skills."
  - to: eliza-effect
    kind: same-pattern
    why: "People read understanding into a program’s output, here a champion reading insight into a glitch."
claims:
  - text: "In May 1997 Deep Blue beat Garry Kasparov 3½–2½ in a six-game match, the first time a reigning world champion lost a match to a computer under standard conditions."
    status: established
  - text: "A bug caused Deep Blue to play a seemingly random move late in Game 1, in a position that was already lost."
    status: interpretation
  - text: "Murray Campbell told Nate Silver that the bug was fixed before the next game."
    status: established
  - text: "The strange move rattled Kasparov and contributed to his poor play in Game 2."
    status: disputed
sources:
  - title: "Deep Blue (chess computer)"
    url: "https://en.wikipedia.org/wiki/Deep_Blue_(chess_computer)"
    type: reference
  - title: "Glitch may have helped supercomputer beat chess champ (NBC News)"
    url: "https://www.nbcnews.com/tech/tech-news/glitch-may-have-helped-supercomputer-beat-chess-champ-historic-match-flna6206532"
    type: article
  - title: "The Signal and the Noise"
    author: "Nate Silver"
    year: 2012
    type: book
---

In May 1997 IBM’s **Deep Blue** met world champion **Garry Kasparov** in a six-game rematch in New York. Kasparov had beaten an earlier version in 1996. This time the machine won, **3½–2½**.

## The odd move

In Game 1, which Kasparov won, Deep Blue made a puzzling move late on. It did not look like something a chess engine would do, and Kasparov wondered what it saw that he did not.

## What the designers say

In his book *The Signal and the Noise* (2012), the statistician **Nate Silver** reports that he asked **Murray Campbell**, one of Deep Blue’s three main designers, about it. Campbell’s account is that a **bug** left the program unable to choose a move, so it fell back on a last-resort rule and picked one **at random**. The team, he said, had seen the bug once before and thought it fixed; they repaired the missed case the next day.

Note what rests on what here. The explanation comes from the people who built the machine, not from published logs, and it is a **reconstruction after the fact**. It is widely repeated, but treat it as a well-placed account, not a proven one.

## Did it matter?

Kasparov resigned Game 2, a game many analysts later judged he could have drawn, and he lost the match. Whether the Game 1 move had much to do with that is **disputed**: the pressure, the machine’s strength and Kasparov’s own suspicions about IBM all played a part.

## A useful habit

The lesson is not about chess. When something looks uncannily clever, **ask whether it might be an accident**. Kasparov did what many of us do and credited a mind. Compare the [ELIZA effect](idea:eliza-effect), and the humbler explanation in [the first computer bug](idea:computer-bug).
