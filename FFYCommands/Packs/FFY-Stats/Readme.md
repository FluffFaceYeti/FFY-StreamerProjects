# FFY Stats

The classics. Beard, PP, daddy, mommy, sigma, brainrot and loads more, with their "of the Day" titles. There's also `!tree`, which turns your chat into one very strange family.

It's a pack for **FFY Commands**, so install that first.

## Installing

Download the **`FFY-Stats`** file from this page. In Streamer.bot, click **Import** at the top, drag the file into the box and click **Import**.

That's it, the commands are already switched on. Try `!beard` in chat.

If there are a few you don't want, go to the **Commands** tab, open the **FFY Stats** folder and untick **Enabled** on those.

## The commands (33)

| Command | What it is | Example reply |
|---|---|---|
| `!beard` | 1–30 cm | @Bob, Your glorious beard measures 16cm today! |
| `!hair` | 10–100 cm | @Bob, Your hair has reached 55cm today! |
| `!pp` | 3–15 inches | @Bob, your PP is 9 inches (23 cm) today! |
| `!bb` | Bra sizes | @Bob, your boob size today is 36DD! |
| `!daddy` | 0–100 % | @Bob, You're 50% daddy today! |
| `!catmom` | 0–100 % | @Bob, You're 50% cat mom today! |
| `!stinker` | 0–100 % | @Bob, Your stink level is 50% today! |
| `!fox` | 0–100 % | @Bob, You're channeling 50% fox energy today! |
| `!nerd` | 0–100 % | @Bob, You're 50% nerd today! |
| `!princess` | 0–100 % | @Bob, Your princess energy is radiating at 50% today! |
| `!goodgirl` | 0–100 % | @Bob, You're 50% good girl today! |
| `!sloth` | 0–100 % | @Bob, You're operating at 50% sloth today! |
| `!butt` | 0–100 % | @Bob, Your butt is 50% juicy today! |
| `!mommy` | 0–100 % | @Bob, You're 50% mommy today! |
| `!ghost` | 0–100 % | @Bob, your ghost level is 50% today! Boo! |
| `!bald` | 0–100 % | @Bob, your head shines with 50% baldness today! |
| `!simp` | 0–100 % | @Bob, you're 50% simp today! |
| `!gremlin` | 0–100 % | @Bob, your gremlin energy is at 50% today! |
| `!cringe` | 0–100 % | @Bob, you're 50% cringe today! |
| `!brainrot` | 0–100 % | @Bob, your brain is 50% rotted today! |
| `!touchgrass` | 0–100 % | @Bob, you need to touch grass 50% today! |
| `!sigma` | 0–100 % | @Bob, you're 50% sigma today! |
| `!tree @Sam @Alex @Kim` | A family tree of everyone you tag | Family tree time! @Alex is the head of the family. @Sam is married to Alex. @Kim is Sam's evil twin. |
| `!publictree` | A family tree anyone can join | @Bob is making a family tree! Type !joinfamily or !family in the next 60 seconds to be part of the family. |
| `!joinfamily` / `!family` | Join someone's `!publictree` | |
| `!dadofday` | Daddy of the Day | Who won today. Win it with 100% on `!daddy` |
| `!momofday` | Mommy of the Day | Who won today. Win it with 100% on `!mommy` |
| `!ppofday` | PP of the Day | Who won today. Win it with 15 inches on `!pp` |
| `!princessofday` | Princess of the Day | Who won today. Win it with 100% on `!princess` |
| `!goodgirlofday` | Good Girl of the Day | Who won today. Win it with 100% on `!goodgirl` |
| `!catmomofday` | Cat Mom of the Day | Who won today. Win it with 100% on `!catmom` |
| `!stinkerofday` | Stinker of the Day | Who won today. Win it with 100% on `!stinker` |

## Changing things

Head to the **Actions** tab and open the **FFY Stats** group. Double-click **Execute C# Code** in the action you want, change the bits inside `Data()`, and click **Save and Compile** when you're done.

| Action | What's in it |
|---|---|
| **FFY Stats** | Settings and replies for its commands |
| **FFY Family Tree** | The lines and settings for `!tree` and `!publictree` |
| **FFY Stats Of The Day** | The "of the Day" titles |
| **FFY Stats Triggers** | Connects the commands to FFY Commands. Don't edit its code |
| **FFY Stats Setup** | Runs once on import |

> Updating the pack replaces these actions, so if you want a change to stick, put it in **FFY My Number Commands** (in FFY Commands) instead. See [Keeping your changes safe from updates](../../QuickGuide.md#21-keeping-your-changes-safe-from-updates).

## Troubleshooting

- **Nothing replies:** is **FFY Commands** installed? Look for `[FFY Stats]` in the **Logs** tab.
- **`!tree` is quiet:** import the latest **`FFYCommands-update`** file too. Family trees need FFY Commands 2.1.4 or newer.
- **Only one command is quiet:** check it's switched on in the **Commands** tab, in the **FFY Stats** folder.

If it's something else, have a look at the [troubleshooting section](../../QuickGuide.md#28-troubleshooting) in the FFY Commands guide.
