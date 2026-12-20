# Meal Prep Recommender

## The-problem
Before one of my matches, I had a single glass of milk and banana which was usually my go-to meal for match days and almost every other morning. I often felt weak and wasn't always at my best which made me start suspecting it was my meals. The problem was I had no system and just ate whatever I did on normal days or whatever I felt like. I had no idea what foods work for me and work for my body. So seeing all this I built a tool that reads my logs of what I eat in a day. It ranks the dishes and sends me a plan every morning for that day's training load. I logged what I ate each day and rated how the day went from 1 to 5 and then ranked dishes which appeared more on my good days. It only uses dishes I actually eat, not unrealistic ones I'd make once and never again. A generic meal plan doesn't know how I perform with what food but my own data does. This plan describes my own log. It isn't a prediction, and the results section explains why.

## How it works
My data lives in two Google Sheets. The Menu Sheet lists the dishes I eat, each with a tag for when I'd eat it (pre-match, light or heavy) and low, medium or high levels for protein, carbs and calories. The Log Sheet has one row per day: the date, the training load, what I ate, and a score from 1 to 5 for how the day went.
