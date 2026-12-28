# Iron Bones

A full-body workout app with a black and skull theme, for a Major Fitness B52 Smith machine, its two cable trainers and a 300 lb plate set, with optional Bowflex 552 or 1090 dumbbells. It tests your baseline on four lifts (legs, chest, back, shoulders), then gives you the exercises, sets, reps and weight for two or three full-body workouts a week.

No build step and no server. Workouts are saved in your browser, so download a backup from Settings now and then.

## How weights are chosen

- **Baseline:** sets of 5, going up in weight until one feels hard. That gives an estimated one-rep max.
- **First workout:** each lift starts at a weight that should leave about 2 reps in the tank.
- **Empty bar too heavy:** a lighter cable, plate or dumbbell lift stands in until a retest shows you are ready for the bar.
- **Go up:** when every set reaches the top of its rep range.
- **Go down about 10%:** after two short workouts in a row, or one that is far short.
- **Every 6th week** is lighter, with fewer sets.

Exercises, days and starting ratios are at the top of `js/program.js`. The exercise pictures and setup steps are in `js/guide.js`. It shares a web address with Smith Coach, so its save key (`iron-bones`) and cache name must stay different.

## Workout length

Every workout is planned to fit in 45 minutes, including the warm-up, rests and setup. `minutes` in `js/program.js` makes the estimate, and a test fails if a change pushes any workout over.

## Run and test

```
python -m http.server 8123
node --test
```
