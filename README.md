# Trendline

A daily guessing game for Reddit. Every day Trendline posts a real chart with the ending hidden. You draw where you think the line goes, then see what actually happened next to the crowd's average guess.

Play it at [r/TrendlineGame](https://www.reddit.com/r/TrendlineGame/). A new chart posts every day at 00:05 UTC.

Built with Devvit Web: React client, Hono server, Redis for guesses, scores and streaks, and a daily scheduled post.

## How to play

1. **Open today's post.** The preview in your feed shows the chart's title and the first part of the line. Tap **Draw the rest** to open the game.
2. **Draw your guess.** Drag your finger or mouse across the shaded area on the right to draw where you think the line goes. You can redraw as many times as you like.
3. **Lock it in.** You get one guess per chart, so take your time. Once you submit, your guess is final.
4. **See what happened.** The real line draws in next to yours. You get:
   - **Your score** out of 100. The closer your line is to the real one, the higher it is.
   - **The crowd's score**: how the average of everyone's guesses did. It appears once at least two people have played.
   - **Players beaten**: the share of today's players you scored higher than.
   - **The story behind the data**: one line on why the chart moved the way it did.
   - **Today's top 5** and your **streak** for playing on consecutive days.
5. **Come back tomorrow** for a new chart. Old posts stay playable, so you can catch up on days you missed.

### Scoring

Your score is based on how far your line is from the real one on average, measured as a share of the chart's height. A perfect line scores 100. Missing by a quarter of the chart's height on average scores 0.

### The charts

Every chart uses real public data: World Bank indicators, NOAA's Mauna Loa CO2 record, NASA GISTEMP temperatures, sunspot counts and classic time series. The best ones have a twist: a peak, a crash, or a trend that suddenly bends. Sources for every series are listed in `tools/raw_data.py`.

## Run it yourself

You need Node 22 or later and a Reddit account.

1. Create an app from Reddit's React template:

   ```bash
   git clone https://github.com/reddit/devvit-template-react trendline
   cd trendline && npm install
   ```

2. Replace the template's code with Trendline's:

   - Delete the template's `src` folder.
   - Copy in this project's `src` and `tools` folders.
   - Replace the template's `devvit.json` with this one, then put your app name in the `"name"` field.

3. Log in and test in your own subreddit:

   ```bash
   npx devvit login
   npm run dev
   ```

   `npm run dev` runs `devvit playtest`. It installs the app on a test subreddit and prints a link. Open it, use the subreddit menu item **Post today's Trendline**, and play. If it says your app doesn't exist yet, run `npx devvit init --force` first.

4. When it works, upload it and install it on a public subreddit:

   ```bash
   npm run deploy
   npx devvit install YourSubredditName
   ```

## How it works

| File | What it does |
| --- | --- |
| `src/shared/charts.ts` | The chart for each day. Generated, so don't edit it by hand. |
| `tools/raw_data.py` | The real data behind each chart, with sources. |
| `tools/build_charts.py` | Turns the raw data into `charts.ts`. Run `python3 tools/build_charts.py` after editing. |
| `src/shared/game.ts` | Day numbering, scoring, and which chart runs on which day. |
| `src/server/core/store.ts` | Redis: one guess per player per day, crowd average, scores, streaks. |
| `src/server/routes/` | API (`/api/init`, `/api/guess`), mod menu, install trigger, daily scheduler. |
| `src/client/splash.tsx` | The small preview shown in the feed. |
| `src/client/game.tsx` | The full game: drawing, submitting, results. |
| `src/client/chart.tsx` | The SVG chart used by both views. |

**Days.** Trendline #1 is 25 November 2026 (UTC). Each day gets the next chart in `charts.ts`, and the charts repeat once they run out. To change the start date, edit `EPOCH_UTC` in `src/shared/game.ts`.

**Daily post.** The scheduler in `devvit.json` posts the day's chart at 00:05 UTC. Moderators can also post it by hand from the subreddit menu.

**One guess per player.** Guesses are stored once per account per day with an atomic Redis counter, so a double tap can't count twice. The crowd average is built from running totals, so it costs the same to compute for 10 players or 10,000. The hidden part of the chart stays on the server until you submit.

## Adding charts

Add a series to `tools/raw_data.py` with its source, add an `add(...)` line in `tools/build_charts.py`, and run the script. Keep 25 to 60 points per chart and show roughly the first half to two thirds.

## Tutorial

Want to build your own daily game? [Build a Daily Game for Reddit with Devvit, React and Redis](https://dev.to/daisyauma/build-a-daily-game-for-reddit-with-devvit-react-and-redis-4cki) walks through this code step by step.
