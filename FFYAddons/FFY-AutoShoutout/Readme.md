# FFY_AutoShoutout

Shout people out automatically. Your friends get one the first time they chat each stream, and you can also shout out raiders, new followers, subs, gifters and people cheering bits. Every one of those has its own switch, its own message and its own overlay line, so you decide exactly who gets what.

```
Bob: hey hey!
Chat: Go check out @Bob at https://twitch.tv/bob! They were last playing Sea of Thieves.
(BigStreamer raids with 12 viewers)
Chat: Thank you for the raid @BigStreamer! Go give them a follow at https://twitch.tv/bigstreamer, they were playing Minecraft.
```

- Works on its own. You don't need FFY Commands.
- Works on **Twitch, Kick and YouTube** (raids, subs, gifts and bits are Twitch, plus Kick follows, subs and gifts).
- Everything is set up on a **settings page**. No code to edit, and no re-importing when you change something.
- Show it in chat, on the **OBS overlay**, with Twitch's own **/shoutout**, or any mix of the three.

On the overlay it looks like this:

```
RAID
BigStreamer raided with 12!
Last playing: Minecraft
Followage: 2 years 3 months
twitch.tv/bigstreamer
```

---

## Installing

1. Download all three files from this page: **`FFY_AutoShoutout`**, **`FFY_AutoShoutout-Settings.html`** and **`FFY_AutoShoutout-Overlay.html`**. Keep them in the same folder.
2. In Streamer.bot, click **Import** in the bar at the top, drag and drop the **`FFY_AutoShoutout`** file into the box, and click **Import**.
3. In Streamer.bot, go to **Servers/Clients > WebSocket Server** and make sure it's running. That's how the settings page and the overlay talk to it.
4. Open **`FFY_AutoShoutout-Settings.html`** in your browser. It connects to Streamer.bot by itself and loads your settings.

All the triggers (chat, follows, subs, gifts, bits, raids, going live and going offline) are already set up for you.

### Coming from the old version?

The old version kept your list inside the code, and importing the new one replaces that code. So grab your list first:

1. Before you import, open the old **FFY_AutoShoutout** action, double-click its **Execute C# Code** sub-action and copy everything in there.
2. Import the new file over the top. You don't need to delete the old one first.
3. Open the settings page, click **Had the old version? Bring your list over**, paste it in and click **Bring them over**.
4. Click **Save to Streamer.bot**.

Your people, their own messages and your old switches all come across. Anyone who already had their shoutout this stream won't get a second one.

---

## The settings page

### The basics

| Setting | What it does |
|---|---|
| Only while I'm live | Shoutouts only happen while you're streaming. |
| One shoutout per person per stream | If Bob chats, then raids you later, they only get the one shoutout. Switch it off and the raid gets its own. |
| Same stream if I'm back within | If your stream drops and comes back within this many minutes, it counts as the same stream, so nobody gets shouted out twice. |
| When there's no game, say | Fills in `{game}` and `{title}` when someone hasn't set one, so nothing's left blank. |
| Never shout out these | Bots and anyone else you want left out. A few common bots are already in there. |

### Your people

Type in your friends' names. Leave the message box empty to use the Friends message, or give someone their own. Capital letters and a leading `@` don't matter.

### The cards

Each kind of shoutout has its own card. Flip the switch at the top to turn it on and the settings open up.

| Card | When it happens |
|---|---|
| **Friends** | Someone on your list chats for the first time this stream. |
| **Anyone who streams** | Anyone who has streamed on Twitch chats for the first time this stream. Handy if you like shouting out every streamer who stops by. Twitch only. |
| **Raids** | Someone raids you. You can set the smallest raid that counts. |
| **New followers** | Someone follows. |
| **New subs** | Someone subscribes for the first time. |
| **Resubs** | Someone shares their resub. You can set the fewest months. |
| **Gifted subs** | Someone gifts subs. Anonymous gifts are skipped, and a gift bomb is one shoutout, not one per sub. |
| **Bits** | Someone cheers. You can set the fewest bits. |

On every card you can choose:

- **Message in chat**, **Show on the overlay** and **Twitch /shoutout too**
- **Only people who stream**, so a follow from someone who has never gone live doesn't get a shoutout (Twitch only, it checks they've set a game before)
- **Wait before the shoutout**, so it doesn't land on top of your raid alert
- the **chat message**, the **overlay line** and the **overlay heading**

Click **Save to Streamer.bot** when you're done. It works straight away.

### Words you can use in a message

| Word | Becomes |
|---|---|
| `{user}` | Their name. In chat it's `@Bob`, on the overlay it's `Bob` |
| `{link}` | Their channel link |
| `{game}` | What they last played (Twitch only) |
| `{title}` | Their stream title (Twitch only) |
| `{viewers}` | How many viewers came with a raid |
| `{bits}` | How many bits they cheered |
| `{gifts}` | How many subs they gifted |
| `{months}` | How many months they've been subscribed |
| `{tier}` | Tier 1, Tier 2, Tier 3 or Prime |

### Twitch /shoutout

Twitch only lets you send one every 2 minutes, and the same person once an hour. If a few come in at once, they wait their turn and go out one by one, so nobody gets lost.

---

## The overlay

You can skip this if you're keeping it in chat.

1. On the settings page, click **Overlay look** at the top.
2. Flip the switches and pick your colours. The preview updates as you go.
3. Click **Copy link for OBS**.
4. In OBS, add a **Browser** source, paste the link into **URL** (leave **Local file** unticked), and set the size to **1920 x 1080**.

If you change the look later, copy the link again and paste it over the old one. The old link keeps the old look.

### What you can change

- **Show or hide:** picture, heading, main line, last game played, followage, channel link
- **Colours:** card background and how solid it is, accent, main line, details
- **Style:** font, picture shape, rounded corners
- **Placement:** position, size, seconds on screen, animation (slide, pop or fade)

If several shoutouts land at once, they show one after another, so nobody gets missed.

**Followage** is how long they've followed your channel, from Twitch. It's left out if they don't follow you, on Kick and YouTube, or if Twitch doesn't answer.

---

## Testing

Every card on the settings page has a **Test it** button. Type a name or leave it empty, and it runs that shoutout with made-up numbers (42 raiders, 500 bits and so on).

From chat:

| Command | What it does |
|---|---|
| `!testshoutout` | Mods only. Runs a shoutout for the first person on your list. |
| `!testshoutout Bob` | Mods only. Runs Bob's Friends shoutout. |
| `!testshoutout Bob raid` | Mods only. Runs a raid shoutout for Bob. Use `friends`, `streamers`, `raid`, `follow`, `sub`, `resub`, `gift` or `cheer`. |

A test doesn't use up anyone's shoutout and never sends a real Twitch `/shoutout`. It works even when you're offline.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| The settings page won't connect | Is Streamer.bot open, with the WebSocket Server running? Check the address and port under **Overlay look > Streamer.bot connection**. |
| It connects but says Streamer.bot didn't answer | Import the newest **FFY_AutoShoutout** file and check the action is switched on. |
| Nobody gets a shoutout | Are you live? Switch off **Only while I'm live** to check. Is the card switched on, and did you click **Save to Streamer.bot**? |
| One person doesn't get one | Check the spelling of their name, and that they're not on the never list. They only get one per stream, so try `!testshoutout name`. |
| Follows or subs never get one | **Only people who stream** is on, and they've never streamed. Switch it off if you want everyone. |
| The overlay shows nothing | Is **Show on the overlay** on for that card? Any problem with the connection shows in the bottom corner of the overlay. |
| The overlay says the port is OBS's | Use the port from Streamer.bot's WebSocket Server (usually 8080), not OBS's. |
| There's a letter instead of a picture | There's no picture for that person, or it couldn't load. This can happen on Kick and YouTube. |
