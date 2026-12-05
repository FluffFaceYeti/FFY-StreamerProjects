# FFY_Timers

Timers that grow with your chat. Follows, subs, gifts, bits, raids and tips add time, and you choose exactly how much each one is worth. Run a subathon countdown, a "stream extended by" stopwatch, or both at the same time.

```
(Subathon: 1:00:00)
Subby subscribed!
Chat: 5 minutes added to the Subathon thanks to Subby! 1:04:58 on the clock.
Viewer: !timer
Chat: Subathon: 1:04:51
```

- Works on its own. You don't need FFY Commands.
- **Count down** (it ends at zero) or **count up** (it keeps going).
- As **many timers** as you like, each with its own rules.
- Everything is set up on a **settings page**, with Start, Pause and Add buttons for while you're live.
- An **OBS overlay** for each timer, with a little "+5m" pop whenever time is added.
- **Chat commands** for you and your mods.

---

## Installing

1. Download all three files from this page: **`FFY_Timers`**, **`FFY_Timers-Settings.html`** and **`FFY_Timers-Overlay.html`**. Keep them in the same folder.
2. In Streamer.bot, click **Import** in the bar at the top, drag and drop the **`FFY_Timers`** file into the box, and click **Import**.
3. In Streamer.bot, go to **Servers/Clients > WebSocket Server** and make sure it's running.
4. Open **`FFY_Timers-Settings.html`** in your browser. It connects to Streamer.bot by itself. You start with one timer called Subathon.

All the triggers (follows, subs, gifts, bits, raids, tips, going live and going offline) are already set up for you.

---

## Setting up a timer

Give it a name and pick **Counts down** or **Counts up**.

| Setting | What it does |
|---|---|
| Starting time | Where a countdown starts when you reset it. |
| Most it can show | A limit, so a huge gift bomb can't push a 12 hour subathon to 40 hours. Leave it empty for no limit. |
| Start it when I go live | Starts the timer for you when your stream goes live. |
| Pause it when I go offline | Pauses it when your stream ends, so it doesn't keep ticking overnight. |
| Only add time while it's running | Off: time is added even while it's paused. On: only while it's running. |
| Say in chat when time is added | Sends the "time added" message every time. |

### What adds time

Type how much each thing is worth. **0** means it adds nothing.

| Thing | Starts at |
|---|---|
| Each follow | 30s |
| Tier 1 sub | 5m |
| Tier 2 sub | 10m |
| Tier 3 sub | 25m |
| Prime sub | 5m |
| Every 100 bits | 1m |
| Each raid | 0 |
| Each raiding viewer | 10s |
| Every 1 tipped (£, $, €) | 1m |

Resubs count as subs, and gifted subs count as one sub each at their tier, so a bomb of 5 Tier 1 subs adds 25 minutes. Kick follows, subs and gifts count too. Tips come from StreamElements, Streamlabs, Ko-fi, TipeeeStream and Fourthwall, whichever ones you've connected to Streamer.bot.

Times can be typed like **5m**, **1h30m**, **90s** or **1:30:00**. A plain number means minutes.

### When a countdown hits zero

It stops, sends the finish message in chat (leave it empty to say nothing) and can run one of your own Streamer.bot actions. Type the action's exact name, and it'll run, so you could switch scenes, play a sound or anything else you've made. A finished timer ignores new subs and follows until you reset it or set a new time.

Click **Save to Streamer.bot** when you're done. Changing a timer's settings doesn't touch the time already on its clock.

### Words you can use in messages

| Word | Becomes |
|---|---|
| `{timer}` | The timer's name |
| `{time}` | The time on the clock, like 1:25:03 |
| `{timeWords}` | The same, in words: 1 hour 25 minutes 3 seconds |
| `{added}` | How much time was just added |
| `{user}` | Who added it |
| `{reason}` | follow, sub, gift, gifts, bits, raid or tip |
| `{total}` | All the time added since the last reset |

---

## The overlay

1. On the settings page, click **Overlay look** at the top.
2. Pick which timer it shows, then your colours, font, size and where it sits.
3. Click **Copy link for OBS**.
4. In OBS, add a **Browser** source, paste the link into **URL** (leave **Local file** unticked), and set the size to **1920 x 1080**.

One browser source shows one timer. Running two? Make a link for each one.

You can show or hide the timer's name, the box behind it, the "+5m" pop and the shadow, and change the words it shows when it's paused or finished. If you change the look later, copy the link again and paste it over the old one.

---

## Chat commands

| Command | Who | What it does |
|---|---|---|
| `!timer` | Everyone | Shows the time. With more than one timer, it shows them all. |
| `!timerstart` | Mods | Starts it, or carries on after a pause. |
| `!timerpause` | Mods | Pauses it. |
| `!timeradd 10m` | Mods | Adds 10 minutes. |
| `!timerremove 5m` | Mods | Takes 5 minutes off. |
| `!timerset 2h` | Mods | Sets it to exactly 2 hours. |
| `!timerreset` | Mods | Puts it back to its starting time, paused. |

Got more than one timer? Add its name to the end, without spaces: `!timeradd 10m subathon` or `!timer streamextended`. With no name, the commands use your first timer.

Don't want your mods touching it? Switch off **Mods can use the timer commands** and only you can.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| The settings page won't connect | Is Streamer.bot open, with the WebSocket Server running? Check the address and port under **Overlay look > Streamer.bot connection**. |
| It connects but says Streamer.bot didn't answer | Import the newest **FFY_Timers** file and check the action is switched on. |
| Subs don't add time | Is the timer finished? Reset it or set a new time. Is **Only add time while it's running** on while it's paused? |
| The overlay shows nothing | Check the link was made for the right timer. Any problem with the connection shows in the bottom corner of the overlay. |
| The overlay says the port is OBS's | Use the port from Streamer.bot's WebSocket Server (usually 8080), not OBS's. |
| The time jumped after I restarted Streamer.bot | A running timer keeps counting while Streamer.bot is closed, the same as a real clock. Pause it first if you're closing Streamer.bot mid-stream. |
