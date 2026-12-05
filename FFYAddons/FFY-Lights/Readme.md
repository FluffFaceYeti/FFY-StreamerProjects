# FFY Lights

Make your room react to your stream. When someone follows, subs, gifts, cheers, raids or redeems a channel point reward, your lights can flash, change colour, pulse along to a sound or switch off and on. You can play a sound or a video with it, switch OBS scenes, turn Spotify down while it happens, and loads more.

```
Someone raids  ->  lights flash red and blue to an air horn, Spotify ducks, then everything goes back to how it was
Someone subs   ->  lights glow purple with the sub sound
Channel point "Lights off"  ->  the room goes dark for 30 seconds
```

- Works with **Govee** lights (over your Wi-Fi, no cloud) and **Elgato Key Lights**.
- Everything is set up on the **FFY Lights page**, with a little lamp on each card so you can see what it'll do before it happens on stream.
- After a reaction, your lights go **back to how they were**.
- Videos and GIFs play through an **OBS overlay**, with the lights in time with them.
- Works on its own. You don't need FFY Commands.

---

## What you need

- Streamer.bot, on the same network as your lights.
- **Govee lights:** switch on **LAN Control** for each light in the Govee Home app.
- **Elgato Key Lights:** nothing extra, as long as they're on your network.

---

## Installing

1. Download everything in this folder: **`FFY Lights.html`**, **`FFY Lights Overlay.html`**, **`FFY_Lights.txt`** and the **`Media`** folder. Keep them together in one folder on your stream PC, somewhere you won't delete it.
2. In Streamer.bot, go to **Servers/Clients > WebSocket Server** and make sure it's running.
3. Open **`FFY Lights.html`** in your browser (open it as a file, straight from the folder) and click **Connect**.
4. Under **Install in Streamer.bot (once)**, click **Generate import**, then **Copy**.
5. In Streamer.bot, click **Import**, paste it in and click **Import**.

You only do that once. From then on, any change you make goes across with **Send to Streamer.bot**.

`FFY_Lights.txt` is the same import with nothing set up yet, if you'd rather drag a file into Streamer.bot.

---

## Setting it up

### 1. Your lights

Click **Find lights**. It searches your network and lists the Govee and Elgato lights it finds. Press **+** on the ones you want. You can also type them in yourself, and Govee addresses can be left empty, because they get found automatically.

If a Key Light moves to a new address on your network, FFY Lights goes looking for it again, and Govee lights are found fresh each time, so you don't have to keep fixing them.

### 2. What should the lights do?

Each card is one reaction. Pick **when** it happens:

- Someone follows
- Someone subscribes
- Someone gifts subs
- Someone cheers bits
- Someone raids
- The stream goes live
- The stream ends
- A channel point reward

Then pick **what the lights do**:

| Effect | What it looks like |
|---|---|
| Flash | Flashes your chosen colour |
| Flash to the sound | Flashes along with the beat of the sound |
| Glow with the sound | Brightens and dims with the sound |
| Change colour | Switches to a colour |
| Turn on / Turn off / Switch on and off | Does exactly that |
| Warm light / Cool light | Changes how warm the white is |
| Set brightness | Sets the brightness |
| Viewer types a brightness | A channel point reward where viewers type a number |
| Viewer types warm or cool | A channel point reward where viewers type warm or cool |
| Go to the default look | Puts every light back to the look you set for it |
| Nothing | Just runs the actions below |

Click **Preview** to watch the lamp on the card, or try it on your real lights.

### 3. Actions

Each reaction can also do things on your stream, in order:

- **OBS:** switch scene, show or hide a source, or show a source for a few seconds
- **Spotify:** pause, resume, turn it down and back up, set the volume, skip, go back, or say the current song in chat
- **The overlay:** play a video, GIF or picture
- **Streamer.bot:** run one of your own actions

### 4. Sounds and videos

Put your sounds, videos and GIFs in the **Media** folder next to the page, then pick them from the list on each card. Every sound has its own volume, bass and pitch, and **All sounds** turns everything up or down at once.

---

## The overlay (videos and GIFs)

You only need this if a reaction plays a video, GIF or picture.

1. Fill in the Streamer.bot connection on the page, pick your OBS canvas size, and click **Get overlay file**. Keep it in the same folder as the page.
2. In OBS, add a **Browser** source, tick **Local file** and pick the overlay file. Set the Width and Height to your canvas size (usually **1920 x 1080**).
3. Select it, press **Ctrl+F** so it fills the screen, and put it at the top of your scene.

On a reaction with a video, set **Who plays it** to the overlay. The lights start with the video, and **Lights timing** nudges them if they're a touch early or late.

---

## Good to know

- **One at a time:** with this on, each redeem finishes before the next one starts, so a burst of channel points doesn't turn into a mess. You can add a gap between them too.
- **Save backup** keeps a copy of your whole setup on your PC. **Open backup** brings it back.
- If you import a newer version later, it replaces the old actions and keeps your setup.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| The page won't connect | Is Streamer.bot open, with the WebSocket Server running? Open the page as a file on your stream PC. Did you turn on a password? Type it under **Password**. |
| No Govee lights found | Switch on **LAN Control** for each light in the Govee Home app. Make sure your PC's network is set to Private, Windows Firewall lets Streamer.bot through, and the lights are on the same network. |
| Govee lights found once, then not again | Something else on your PC is using the Govee port, often Govee Desktop, Lumia Stream, SignalRGB or Home Assistant. Close it and try again. |
| The page says "Update needed" | Delete the **FFY_Lights** group in Streamer.bot and install it again from the page. Your setup is kept. |
| A video doesn't play | Is the overlay in OBS, and is it the newest overlay file? Is the file in the Media folder? The overlay says in its corner which file it couldn't find. |
| The overlay says the size is wrong | Set the browser source's Width and Height to your canvas size, then press Ctrl+F. |
| Lights are a bit early or late | Change **Lights late or early? Shift them** under **Extra options**. |
