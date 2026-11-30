---
title: "Null Island: the place where lost data goes"
hook: "There is a spot in the Atlantic that thousands of broken apps think is a real place. It sits at 0°N 0°E, and no island is there."
short: "Null Island is the joke name for the point where the equator meets the prime meridian, at latitude 0, longitude 0, in the Gulf of Guinea. There is only open sea there, but mapping software that fails to find a location often defaults to “0,0”, so wrongly located data piles up on the spot. Map makers have even drawn a tiny fictional island there to help catch such errors."
kind: place
era: "2010s"
glyph: "0°, 0°"
topics: [geography, technology, internet-culture]
modes: [strange, didnt-know, conversation, useful]
conversationStarter: "Do you know about Null Island? It’s an imaginary island at latitude zero, longitude zero, and it’s where a lot of badly located data ends up."
connections:
  - to: computer-bug
    kind: same-pattern
    why: "Another case where a small technical fault became a piece of tech folklore with a name."
  - to: point-nemo
    kind: contrast
    why: "Point Nemo is a real, remote spot with a name chosen by people; Null Island is a spot that is famous because of what software does wrong there."
  - to: kiribati-date-line
    kind: related
    why: "Lines and zero points on the map are human conventions, and they cause oddities when software or politics meets them."
claims:
  - text: "The point where latitude and longitude are both zero lies in the Gulf of Guinea, in the open Atlantic, with no land there."
    status: established
  - text: "Many geocoding and mapping systems treat missing or failed locations as 0,0, so wrongly located records appear at this point."
    status: established
  - text: "The Natural Earth map dataset added a fictional one-metre-square “Null Island” there in 2011, marked so that it should never be drawn on a map, to help flag geocoding failures."
    status: established
  - text: "A permanently moored weather buoy named Soul, part of the PIRATA research array, marks the exact point."
    status: established
  - text: "The name and joke are older than Natural Earth’s version; exactly who first used it is unclear."
    status: disputed
sources:
  - title: "Null Island"
    url: "https://en.wikipedia.org/wiki/Null_Island"
    type: reference
  - title: "The Geographical Oddity of Null Island"
    author: "Library of Congress, Maps blog"
    year: 2016
    url: "https://blogs.loc.gov/maps/2016/04/the-geographical-oddity-of-null-island/"
    type: article
  - title: "Null Island Is One of the Most Visited Places on Earth. Too Bad It Doesn’t Exist"
    author: "Atlas Obscura"
    url: "https://www.atlasobscura.com/articles/null-island-is-one-of-the-most-visited-places-on-earth-too-bad-it-doesnt-exist"
    type: article
  - title: "Welcome To The Republic Of Null Island"
    author: "Gary Gale"
    year: 2014
    url: "https://www.vicchi.org/2014/04/05/welcome-to-the-republic-of-null-island/"
    type: article
---

Take the equator and the prime meridian, the line through Greenwich, and find where they cross. That point is **latitude 0, longitude 0**, and it is in the Gulf of Guinea, about 600 km off the coast of West Africa. It is open sea.

Yet people in the map and data world talk about it as if it were a place: **Null Island**.

## Why a point in the sea gets so much traffic

When an app asks a map service where something is and cannot find an answer, the missing location is often stored as a zero. Zero latitude and zero longitude then read as a perfectly valid position. Addresses that failed to be matched, records with no location, and people who typed “0,0” to hide where they were can all end up in the same patch of ocean.

So if you plot a large dataset and see a suspicious cluster off Africa, you have probably found bad data, not a busy harbour. Data people use it as a **quick check**: if lots of your points are on Null Island, something went wrong earlier in your pipeline.

## A joke that became a tool

The name was a joke, and a useful one. In 2011 the public-domain map dataset **Natural Earth** added a tiny fictional island there, about one metre square, and flagged it so that it should never be drawn. It exists to help catch failed geocoding. Who first coined the name is not certain: it seems to have circulated before that, and the Library of Congress calls its origins “a bit murky”.

There is one real object at the spot: a weather buoy called **Soul**, moored there as part of the PIRATA array that monitors the tropical Atlantic. The buoy is a pleasing coincidence, not the reason for the name.

## Why it’s good dinner conversation

It is a small story about how maps work. Coordinates are just numbers, and software that is told “nothing” may quietly say “zero”. The next time a map app puts something in the wrong place, you will know where it might have been sent first.

<!-- deep-dive -->

## Zero is not the same as unknown

The underlying lesson is general: a missing value and a real value of zero look identical if you are careless. Programmers handle this with explicit “null” markers, but many systems along the way, such as spreadsheets, old file formats and form fields, convert blanks to zeros. This is why Null Island picks up data from so many different sources at once.
