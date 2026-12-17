# 28: a card game we wrote in Racket

2026-11-28 by Antash Mishra. 2 min read. Tags: Release, Game Development, Racket, Three.js.
Original: https://antash.dev/blog/introducing-twenty-eight

> We made 28, the card game Twenty-Eight, playable in the browser at 28.corrodedlabs.com and on Android. How a hand goes, why it is called 28, and how we built it: a Racket server and our own game engine, Apsis.

Twenty-Eight is a trick-taking card game for four players in two teams. Play it in your browser or on Android, with friends by sharing a table's link, or with bots.

[Play at 28.corrodedlabs.com](https://28.corrodedlabs.com)[Get it on Google Play](https://play.google.com/store/apps/details?id=com.respawnfi.twentyeight)[Source on GitHub](https://github.com/corrodedlabs/synth)

One hand against the bots, from the deal to the result. Sound on.

## How a hand goes

1.

### The auction

Everyone gets four cards, then bids how many of the 28 points their team will take. Bids start at 16.

2.

### Trump, in secret

The highest bidder picks a trump suit face down. It stays hidden until someone can't follow suit and asks to see it.

3.

### The tricks

The rest of the cards are dealt and eight tricks are played. Make your bid and your team scores; fall short and it loses points.

## Why 28?

Only four ranks carry points. That makes 7 points in each suit, and 28 across the four.

Jack **3**

Nine **2**

Ace **1**

Ten **1**

## How we built it

### The server, in Racket

It deals, runs the auction, keeps the trump secret and scores every trick. The rules live only there; the apps show what it tells them.

### The table, on Apsis

The phone apps draw it with Apsis, our own game engine, in C on Vulkan. The Android app is out now on [Google Play](https://play.google.com/store/apps/details?id=com.respawnfi.twentyeight), as Jack & Nine, and the iPhone app is on its way. In the browser it's Three.js, with the same brush-ink cards.

[Android app](https://play.google.com/store/apps/details?id=com.respawnfi.twentyeight)[All writing](https://antash.dev/#writing)[Back to antash.dev](https://antash.dev/)