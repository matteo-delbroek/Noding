# Noding - idea / plan

![Spider-diagram](assets/spider-diagram.png)

Quick draft based on the diagram above. We want to build a calm study website for people with ADHD. Just HTML, CSS, and JS in the browser, plus maybe a small Python script on the side that can actually block sites on Windows.


## Task breaker
You type in a big task (e.g. "study history") and split it into small 5-minute steps yourself. Maybe something smarter to automate that later, for now just manual.
Save the checklist in `localStorage` so everything stays after a refresh. Should still be able to delete or edit steps. Confetti or a sound when something is done sounds fun, though we'll have to test if it gets annoying.

## Focus timer
Pomodoro: 25 min work, 5 min break. With a circular ring that empties out instead of just numbers (in CSS or SVG).
Ambient sounds on the side: lofi, rain, brown noise. Probably just put mp3 files in the folder so we don't deal with ads from YouTube embeds.

## Calm UI
Dark mode by default, and a high contrast button with thick borders. We'll pick the exact colors once we're building the layout.
Focus button so everything else disappears and you only see your timer + the current step. Maybe check if someone switches to another tab, we'll see about that later.

## Study helpers
If we have time left: flashcards (flip question/answer, also in `localStorage`), maybe a simple quiz and tracking streaks. Also some quick break ideas (grab water, stretch a bit).

## Blocker script (helper-app)
A browser isn't allowed to edit system files, so for that we want a local Python script (just Flask or `http.server` on `127.0.0.1:5000`).
- start up together with Windows
- turn it on from the website (fetch to localhost)
- add sites to the `hosts` file and remove them after the timer ends
- something so you can't just close it via task manager

No idea if all of this works smoothly with admin rights and the browser, so we'll test it separately first before putting too much time into it. For demos we'll put in an easy off switch anyway. 
