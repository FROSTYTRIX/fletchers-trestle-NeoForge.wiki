# Tournaments

> A scored range with medals and village-worthy prizes: set up a **Range Post** on your shooting line and compete, alone or with friends.

## 🎯 The Range Post

| | |
|---|---|
| **Recipe** | An Archery Target on top of two sticks (vertical) |
| **Facing** | The way you look when you place it: down the range |
| **Targets** | Up to three Archery Targets in front of it (within 35° of straight ahead), 10 to 64 blocks away, their faces toward the post |

Its three best rounds float above it, coloured by medal, and its board (below) has the rest.

## 📋 The board

Use the post with anything but an emerald (an empty hand, a bow…) to open its board. It stays live while it's open.

* **Range** lists every Archery Target in front of the post, nearest first: its distance, its multiplier and which end it's shot in. A target that doesn't count says why: too close (under 10 blocks), off the line (outside the 35 degree cone), its face isn't toward the post, or a spare (only the nearest three count). Below: the post's three best rounds, the scores for bronze, silver and gold at this range, the village record and whether you've had today's prize. **Enter the round** pays an emerald from your pack.
* **Scorecard** shows your last round at this post, end by end: the target's distance and multiplier, each arrow's ring in that ring's colour (M for a miss) and the points, with every hit plotted on the face in its end's colour. During your round it fills in as you shoot.

## 🏹 A round

1. **Enter** by using an **emerald** on the post. Anyone else who pays during the 5-second countdown joins the same round, up to **four archers**.
2. A round is **three ends of three arrows**, archers taking turns, with **30 seconds** per end.
3. End one is shot at the **nearest** target, end two at the **next**, end three at the **farthest**. With fewer targets, the last one is reused.
4. Only arrows loosed **from behind the post** count (within 6 blocks either side of it). An arrow loosed past it doesn't count and doesn't use up a shot.
5. A boss bar shows whose end it is, the target, the score and the time left. Each arrow's score pops up above the hotbar, and each end is summed up in chat.

With several archers, the standings are posted in chat after each end. Walking more than 48 blocks from the post forfeits the rest of your end.

## 🔢 Scoring

| Ring | Points |
|---|---|
| Gold | 10, 9 |
| Red | 8, 7 |
| Blue | 6, 5 |
| Black | 4, 3 |
| White | 2, 1 |
| Miss | 0 |

The target's distance multiplies the ring: **x1** under 20 blocks, **x2** under 35, **x3** beyond. The best possible score is 30 per end times each end's multiplier.

## 🏅 Medals and prizes

| Medal | Score |
|---|---|
| Bronze | 50% of the best possible |
| Silver | 70% |
| Gold | 85% |

A medal pays a prize from the loot tables `fletcherstrestle:tournament/bronze`, `silver` and `gold` (emeralds, arrows and fletching supplies; gold can give a fine modular bow or crossbow or an enchanted book), **once per archer per in-game day**. Tournament arrows give no archery experience.

## 🏘️ The village record

A post with a **Fletcher** villager within 48 blocks keeps the **village record**:

* The Fletcher opens it at a share of the best possible score that grows with the village: 55%, plus 4% for each adult villager about, up to 8 (so 87% at most). It's announced when a round starts.
* **Beat it** and every villager about gives you their goodwill (a minor positive gossip of 20, like a good deed, so their prices drop), and the record becomes yours.
* The first **gold** won there makes you the **village champion**: each Fletcher about adds two offers to its trades, a near-perfectly tuned, enchanted modular bow and crossbow. Once per Fletcher.

## 🏡 Village ranges

About half of all villages end one of their streets with an archery range, in their own style (plains, savanna, taiga, snowy, desert, and run-down ones in zombie villages): a roofed shed where the street stops, with a **Range Post** on its shooting line, a fletching table, a bench and a chest of fletcher's loot, and a fenced lane running out of the village to **three targets at 14, 25 and 35 blocks**, one for each multiplier, on straw butts in front of a straw backstop.

Find one by walking a village's streets to their ends:
```
/locate structure minecraft:village_plains
```
Each comes with a villager of its own, who takes the shed's fletching table and so becomes the Fletcher who keeps the range's village record.

## 🏆 Advancements

| Advancement | How to earn it |
|---|---|
| **On the Podium** | Win a medal at a Range Post. |
| **Gold Standard** | Win gold in a tournament. |
| **Perfect End** | Put all three arrows of an end in the gold 10. |
| **Robin Hood** | Land an arrow right on one already in the target. |
| **Local Hero** | Beat a village's tournament record. |
