# Meal Prep Recommender

A personal project that reads my food and training logs, ranks the dishes that showed up on my good days, and emails me a meal plan every morning that fits that day's training load.

## The problem

Before one of my matches, I had a single glass of milk and banana which was usually my go-to meal for match days and almost every other morning. I often felt weak and wasn't always at my best which made me start suspecting it was my meals. The problem was I had no system and just ate whatever I did on normal days or whatever I felt like. I had no idea what foods work for me and work for my body. So seeing all this I built a tool that reads my logs of what I eat in a day. It ranks the dishes and sends me a plan every morning for that day's training load. I logged what I ate each day and rated how the day went from 1 to 5 and then ranked dishes which appeared more on my good days. It only uses dishes I actually eat, not unrealistic ones I'd make once and never again. A generic meal plan doesn't know how I perform with what food but my own data does. This plan describes my own log. It isn't a prediction, and the results section explains why.

## How it works

My data lives in two Google Sheets. The Menu Sheet lists the dishes I eat, each with a tag for when I'd eat it (pre-match, light or heavy) and low, medium or high levels for protein, carbs and calories. The Log Sheet has one row per day: the date, the training load, what I ate, and a score from 1 to 5 for how the day went.

```
Menu Sheet + Log Sheet  ->  Colab notebook  ->  Meal Plan Sheet  ->  Apps Script  ->  email at 5am
```

1. **Colab notebook (analysis).** It reads both sheets as CSV and matches every dish in the log to the menu. A day counts as a good day if its score is 4 or more. For each dish it counts the good days and the total days it appeared, then ranks dishes by a smoothed good-day share, `(good days + 1) / (total days + 2)`. Dishes that appeared on fewer than 3 days are marked as not having enough data, and are not ranked. Dishes with enough data and a share of 0.4 or lower go on an avoid list.
2. **Day-type rules.** My own rules decide which tagged dishes fit each day type: match and heavy days use pre-match and light dishes, light days use light and heavy dishes, and rest days use heavy, light and pre-match dishes.
3. **Meal Plan Sheet.** The notebook produces a `pools` table with, for each day type, up to 15 ranked dishes, the avoid list, and a "try" list of dishes that fit but don't have enough data yet. I paste it into a second Google Sheet next to a `schedule` tab where I enter each date's day type.
4. **Daily email.** A Google Apps Script attached to that sheet runs on a time-driven trigger between 5am and 6am. It reads today's day type from `schedule`, picks 3 dishes from that day type's pool by rotating through it, adds one dish from the try list, and emails me the plan with the avoid list. If a date has no row in `schedule`, it uses a rest day and says so in the email.

## Results

I built a Naive Bayes model from scratch with pandas to predict whether a day would be good, using four yes/no features: heavy training load, high protein, high carbs and high calories.

- On 52 days (34 good days and 18 not-good days), "always guess a good day" is right about 65% of the time.
- Tested properly with leave-one-out (predicting each day from all the other days), the model scored about 52%. That is below the baseline.
- Tested on the same days it learned from, it scored about 69%. That number is optimistic, because the model has already seen those days.

So the model does not beat a simple baseline on this amount of data, and I don't use it to make the plan. The plan comes from counting and ranking dishes in my own log. Each email says: "This describes my own log. It is not a prediction."

## Limits

- It is a small sample: 52 logged days (1 Aug to 11 Sep 2026) and one person.
- About 10 of the not-good days were filled in from memory, not logged live. Recalled bad days probably over-represent sugary and fast-food dishes.
- Every dish shares its day with several others, so a dish's share says nothing about cause.
- 45 of the 82 dishes on my menu have fewer than 3 logged days, so they are not ranked and only appear in the try list. Dishes with 3 to 5 logged days have rankings that can change quickly with a few new days.
- Match and heavy days use the same tag rules, so their pools come out identical.
- The pools are a snapshot. After new data is logged, I rerun the notebook and paste the new `pools` table in. I also have to extend the `schedule` tab by hand.

## How to run it

1. Make your own Menu Sheet and Log Sheet with the columns described above, and publish each as CSV (File, Share, Publish to web).
2. Open the notebook in Google Colab and replace `PASTE_YOUR_LINK_HERE` with your two published links.
3. Run all cells. The last cell prints the `pools` table.
4. Paste it into a Meal Plan Sheet with a `schedule` tab, add the Apps Script, and set a daily time-driven trigger.

## What's next

- Keep logging live, and re-test the model once there are 30 or more live days.
- Add the dishes I haven't logged yet to the data.
