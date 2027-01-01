# PixlBowling

A little bowling game inside **[Pixlbricks](https://pixlbricks.com)**.

PixlBowling adds a playable bowling alley to Pixlbricks, complete with animated pins, ball physics, scoring and multiplayer. You can challenge a friend, take turns throwing and see who gets the better score.

It's still a work in progress, but it's been a fun project to build!

### Features

-  Custom 3D bowling alley
-  Animated bowling ball and pins
-  Ball and pin collision physics
-  Timing-based power and aiming system
-  Score tracking and strike detection
-  Confetti when you get a strike
-  Two-player multiplayer
-  Mouse and touchscreen support
-  Automatic synchronization between players

### Installation

You'll need a userscript manager to run PixlBowling.

I recommend [Tampermonkey](https://www.tampermonkey.net/) but violent monkey and other should work too although i will not be fixing any bugs specific to them.

### Step 1 — Install Tampermonkey

Install Tampermonkey for your browser:

https://www.tampermonkey.net/

### Step 2 — Create a new script

1. Open the Tampermonkey dashboard.
2. Click **Create a new script**.
3. Delete the default code in the editor.

### Step 3 — Add the launcher

Copy the entire contents of the [`launcher` file](https://github.com/terybery4534231/pixlbowling/blob/main/launcher) from this repository.

Paste it into the Tampermonkey editor.

4. Save the script (`Ctrl + S`).

### Step 4 — Open Pixlbricks

Go to:

https://pixlbricks.com/

Make sure the userscript is enabled and reload the page.

You should see a bowling control panel appear on your screen.

That's it! You're ready to bowl.

## How to Play

### 1. Enter the bowling alley

Click the blue **ENTER** button.

The first time you enter, you'll be asked for a room code.

Enter a code that you and your opponent will both use.

For example:

`bowlingroom69420`

### 2. Wait for your opponent

Share your room code with a friend and have them enter the same code.

Once both players are connected, the scoreboard will show whose turn it is.

### 3. Throw the ball

The controls are pretty simple:

1. Press **BOWL** to start your throw.
2. Watch the power bar and press **LOCK** when you want to lock your power.
3. Watch the aiming bar and press **LOCK** again to lock your aim.
4. Your character will throw the ball automatically.

Try to get the timing right!

### 4. Check your score

After the ball hits the pins, your score updates automatically.

Knocking down all 10 pins gives you a **STRIKE!**

The game keeps track of both players' scores and throws.

### 5. Play another round

After your throw, the game moves to the next turn.

Keep playing and see who can get the highest score!

### 6. Leave the game

Click **EXIT** whenever you want to leave the bowling alley and return to your original position.

## Multiplayer

PixlBowling uses MQTT over WebSockets to communicate between players.

A few things to remember:

- Both players need to use the exact same room code.
- Both players need to have the userscript installed.
- You need an active internet connection.
- Only two players can participate in a room at a time.

The multiplayer connection uses a public MQTT broker, so avoid using private or sensitive information as your room code.

## 🛠️ Project Structure

```text
pixlbowling/
│
├── bowling_core   # Main bowling game implementation
├── launcher       # Userscript that loads the game
├── LICENSE        # AGPL-3.0 license
└── README.md      # You're reading it!
```

The launcher loads `bowling_core` directly from GitHub, so most game updates don't require reinstalling the userscript.

## Issues & Suggestions

Found a bug? Have an idea for something that could be added?

Feel free to [open an issue](https://github.com/terybery4534231/pixlbowling/issues).

Suggestions, improvements and contributions are welcome!

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

See the [LICENSE](LICENSE) file for details.

---

Made for fun, built for Pixlbricks. 

**Have fun bowling!**