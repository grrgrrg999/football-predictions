# Football Predictions — 足球预测记录

A daily football prediction record. Every morning it picks the highest win-rate matches of the day, shows the win probabilities from three sources side by side, and after the matches finish it records the final score and whether the pick was right.

**Probabilities only. No betting, no stakes, no payments, no subscription — this app is free.**

## What it shows

- **Today's picks** — league, teams, kickoff time (America/Chicago), predicted winner, and the three-way win probability: our model / Pinnacle / Polymarket.
- **Results** — final score and outcome for each pick: Won, Lost, or Draw (a draw counts as a missed pick, since the pick is always a win).
- **Running tally** — total picks, finished matches, correct picks, and win rate. Win rate = correct ÷ finished.
- **Predicted scoreline** — the model's most likely score for each match, marked **for reference only**.

## How it works

1. Every morning at 08:00 (Chicago time) the daily job picks 2–5 matches with the highest model win probability, from the English Premier League, La Liga, and Bundesliga, and writes them into `data/picks.json`.
2. An hourly job fetches the finished scores and writes the result (score, win/draw/loss, and whether the predicted score was exactly right) back into `data/picks.json`.
3. `index.html` reads `data/picks.json` (fresh read on every load, plus an automatic refresh every 3 minutes) and renders the record. No server, no build step, no account.

## Data format

`data/picks.json` is the whole record:

```json
{
  "version": 1,
  "updated_at": "2026-12-05T15:50:00-06:00",
  "days": [
    {
      "date": "2026-12-05",
      "picks": [
        {
          "league": "英超", "league_key": "epl",
          "home": "利兹联", "home_en": "Leeds United",
          "away": "伊普斯维奇", "away_en": "Ipswich Town",
          "kickoff_at": "2026-12-05T15:00:00Z",
          "kickoff_chicago": "09:00",
          "pick": "home", "pick_label": "利兹联胜",
          "prob": { "model": 52, "book": 66, "poly": 67 },
          "predicted_score": "2-0",
          "result": {
            "status": "finished", "home_score": 2, "away_score": 1,
            "outcome": "win", "score_exact": false, "clock": null
          }
        }
      ]
    }
  ]
}
```

Fields:

- `prob.model` — our model's win probability. `prob.book` — Pinnacle's implied win probability. `prob.poly` — Polymarket's implied win probability (`null` when unavailable).
- `predicted_score` — the model's most likely scoreline before kickoff. **For reference only.**
- `result.status` — `scheduled`, `live`, or `finished`. `outcome` — `win` or `loss` (a draw is recorded as a loss, because the pick is a win). `score_exact` — whether the predicted score matched the real score exactly. `clock` — match minute while live.

## An honest note about accuracy

Predicting an exact score is much harder than predicting win / draw / loss — even the best models get an exact scoreline right only about **1 in 8** times. The predicted score here is the single most likely scoreline, shown for reference only; do not treat it as a sure thing.

Recent record (2026-12-05): 5 picks, 4 finished, 1 correct (25% win rate), 0 exact scores. The sample is small — judge the model over weeks, not days.

## View it

Open `index.html` on any static host (for example GitHub Pages), or locally with:

```bash
python3 -m http.server
```

then open http://localhost:8000 — the page loads `data/picks.json` from the same folder.

## Why this exists

Built to keep a public, checkable record of football predictions: what was picked, what the probabilities were, and what actually happened — so anyone can see at a glance whether the picks are any good.

---

## 中文说明

每天早上选出当天胜率最高的比赛，列出三方胜率（模型 / 平博 / Polymarket），比赛打完后记录最终比分和预测对错。**只给概率，不涉及下注，不收费，没有订阅。**

- **今日预测**：联赛、双方、芝加哥开球时间、看好谁赢、三方胜率。
- **比赛结果**：最终比分，中了 / 输了 / 平局没中（平局算没中，因为预测的是胜）。
- **总战绩**：共预测、已出结果、中了、胜率（胜率 = 中了 ÷ 已出结果）。
- **预测比分**：模型认为最可能出现的比分，**仅供参考**。

数据在 `data/picks.json` 里：每天早上 08:00（芝加哥时间）写进当天的预测，每小时更新一次比赛结果。`index.html` 是纯静态页面，直接读这个文件渲染，每 3 分钟自动刷新一次，不需要服务器。

**关于准确率的实话**：猜对比分比猜中胜平负难得多，再好的模型猜对比分也只有大概八分之一的准头，不要把它当准数。2026-12-05 的记录：5 场预测，4 场出结果，中了 1 场（胜率 25%），比分一场没中。样本还小，要看几周才能判断准不准。
