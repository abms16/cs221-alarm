# Adaptive Alarm

CS221 (Autumn 2026) project, Impact track. A phone web app that learns from your nights and recommends when to go to bed so you wake up rested.

## What it does

- **Plan tonight:** set a wake-up time and get a recommended bedtime and amount of sleep.
- **Going to bed / I'm awake:** one tap at night and one in the morning record when you slept and woke.
- **Morning check-in:** log how many times you snoozed and rate how rested you feel from 1 to 10.
- **Sleep log:** view, edit, add or delete nights.
- **Insights:** your "sweet spot" amount of sleep, plus average rested score by time asleep and by number of snoozes.
- **Participant codes:** users join with a code (P1, P2, …), not a name or account.

The recommendation is currently a simple baseline: the average time asleep on your best-rated nights, once you have logged at least 5. The team's model will replace it.

## Data collected per night

Each completed night becomes one row in the team's Google Sheet (tab `nights`):

| Column | Example |
|---|---|
| participant | P1 |
| bed_time / wake_time | 2026-11-19 23:15 / 2026-11-20 08:00 |
| hours_asleep | 8.75 |
| snoozes | 1 |
| rating (1–10) | 7 |
| bed_ms / wake_ms, tz_offset_min, saved_at | raw timestamps for analysis |

To train the model, use File › Download › CSV in the Sheet.

## Running this app
To see the deployed version of this code please visit https://cs221-alarm.onrender.com/.

From there enter a participant code (self-selected).

To log nights you may either toggle GOING TO BED / I'M AWAKE on the TONIGHT page or add nights manually on the INSIGHTS page. The recommended amount of sleep outputted is determined with the following thresholds:

| Days Logged | Other Conditions | Recommendation |
|---|---|---|
|< 2 days||8 hour recommended minimum, Message to log more days|
|3-4 days|Sleep avg < 7 hours; avg rested score < 7|8 hour default recommended minimum|
|3-4 days|Sleep avg < 7 hours; avg rested score >= 7|7 hour adult minimum|
|3-4 days|Sleep avg > 7 hours|Average score|
|5+ days||Model Output|


