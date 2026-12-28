# REACTION-TIME-TESTOR


A lightweight browser-based reaction time game built with plain HTML, CSS, and JavaScript—no frameworks, external libraries, or build steps required.

Description

Reaction Time Tester measures how quickly you respond to a visual cue. When you start a round, the pad switches to a waiting state for a random delay between 1,000 ms and 3,500 ms before turning green (`CLICK NOW!`). Clicking too early flags the attempt as a false start and resets the round, while clicking after the cue records your reaction time in milliseconds, updates your best and average scores, and logs up to your eight most recent attempts.

Live Demo & Getting Started

- Live site: [https://reaction-time-testor.vercel.app](https://reaction-time-testor.vercel.app)
- Run locally: Clone or download the repository and open `index.html` in any modern web browser.

 How to Play

1. Click Click here to start inside the test pad to begin waiting.
2. Wait for the pad to turn green and display CLICK NOW! (clicking early triggers a *Too soon!* warning).
3. Click as fast as possible once it turns green to record your time in `ms`.
4. Click again to start another round, or click Reset Scores to clear your stats and history.

AI Usage

I used AI for errors fixing and fix bugs while building  like `paintPad` state and text updates, clearing `timerId` on early clicks and resets so old timers don't fire late, keeping the round states (`idle`, `waiting`, `ready`, `done`, `early`) from overlapping, updating `bestOut`, `avgOut`, and `countOut` properly, and rendering `logList` without broken HTML or wrong round numbers. 

live image of demo 

![](Screenshot_2026-12-27-21-07-09-520.jpeg)

 
