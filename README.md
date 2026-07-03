# Max XP Challenge Overlay

A lightweight OBS overlay for tracking the Max XP challenge: current map, boss kills, PMC kills, and Tarcoins collected.

<img width="1259" height="606" alt="image" src="https://github.com/user-attachments/assets/16b872fa-ed80-450d-8c94-9383af12de41" />


## Setup (OBS)

1. In OBS, add a new **Browser Source**.
2. Tick **Local file**, then browse to `max-xp-overlay.html`.
3. Set the width/height to whatever fits your layout (the panel itself is a fixed size and sits in the bottom-left of the source — resize the source, not the panel, to reposition it on screen).
4. Background is transparent, so it'll sit directly over your gameplay/webcam with no box around it.

## Updating it live

No separate app, database, or website needed — the numbers live inside the page itself while OBS has it loaded.

1. Right-click the source in OBS and choose **Interact**. This is what lets clicks register.
2. While Interact is on:
   - **Left-click** a stat (Boss Kills / PMC Kills / Tarcoins) → **+1**
   - **Right-click** a stat → **−1**
   - **Left-click** any segment on the map track → jumps straight to that map number
3. Turn **Interact** off again (or just click elsewhere in OBS) once you're done updating. Clicks don't do anything when Interact is off, so there's no risk of bumping a number by accident mid-raid.

## Resetting for a new run

There's no reset button — refreshing the Browser Source in OBS resets everything back to the starting values below. Right-click the source → **Refresh**.

## Changing the starting values

Open `max-xp-overlay.html` in a text editor and find this line near the bottom of the file:

```js
const state = { map: 5, totalMaps: 17, boss: 5, pmc: 6, coins: 8 };
```

Change any of the numbers, save, and refresh the Browser Source in OBS.

## Known limitations

- **State doesn't survive an OBS restart or a manual source refresh.** If OBS crashes or you refresh the source mid-stream, the numbers reset to the starting values above — there's nowhere it saves progress in between. Worth noting where you're up to occasionally in case you need to re-enter it.
- **Only works as a single Browser Source.** It's not designed to be split across a second monitor or Stream Deck — everything happens by clicking the source itself in Interact mode.
