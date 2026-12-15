# Bob AI Arcade

An arcade-style demo of **Bob**, an elevator-dispatch AI written for a
university programming course's Elevators project. Watch Bob replay real
games, race him against a simple baseline AI, or try to beat him yourself.

**Play it:** https://leew1234.github.io/bob-ai-demo/

It's one self-contained `index.html` (game engine, replays and fonts inlined).
No server or internet is needed: download it and open it in a browser.

## How to play

On the title screen:

| Key | Mode |
|---|---|
| **Space** | Watch Bob play, with his "brain panel" explaining each move |
| **V** | Bob vs Baseline, split screen, same input |
| **P** | **YOU vs BOB**: you dispatch elevators live while Bob plays the same game |
| **N** | Next scenario |

In **Play** mode, click an elevator, then a floor, to send it there. Only one
elevator moves per turn. People board automatically when a car stops at their
floor. Deliver people before they get too angry: anyone who reaches max anger
explodes and costs you points. A short tutorial appears the first time you play
after opening the page.

## Controls

**Watching (single or VS):** Space play/pause · ←/→ step a turn ·
1–4 speed · V toggle VS · B brain panel · R restart · F fullscreen ·
M sound · H full key list · T or Esc title · click the timeline to scrub.

**Play mode:** click elevator → floor · Backspace cancel order · 1–4 pace ·
Space pause · ? tutorial · R restart · T title.

High scores are stored only in your browser's localStorage.
