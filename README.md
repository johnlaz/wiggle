<p align="center"><img src="app/icon-192.png" width="112" alt="Wiggle Room icon"></p>
<h1 align="center">Wiggle Room</h1>
<p align="center"><b>Your body is the controller.</b><br>Movement games for kids, played on the TV with just a phone.</p>
<p align="center"><a href="https://johnlaz.github.io/wiggle/app/"><b>▶ Play now</b></a> &nbsp;·&nbsp; <a href="https://johnlaz.github.io/wiggle/">Web page</a> &nbsp;·&nbsp; Version 1.8.0</p>

| | |
|---|---|
| ![Sky Flyer](docs/shots/sky.jpg) | ![Tennis](docs/shots/tennis.jpg) |
| ![Game menu with Wiggle Mix](docs/shots/menu.jpg) | ![Star Hop](docs/shots/hop.jpg) |
| ![Muddy Wash in Scrub & Find](docs/shots/wash.jpg) | ![Dino Dig in Scrub & Find](docs/shots/dig.jpg) |

<p align="center"><a href="https://johnlaz.github.io/wiggle/">Watch a short gameplay clip</a> (recorded with a simulated player)</p>

## What it is

A web app that uses the camera on a phone, tablet or computer to follow a child's body, and turns that into games. No console, controller or special camera.

- **Fifteen games**, from popping bubbles to tennis and flying a dragon through a sunset
- **Mirror mode**: the child sees themselves on screen with the game around them
- **Wiggle Mix**: four games in a row with one tap
- **Made for small hands**: hold a hand over a picture to choose it, with spoken help
- **Adjusts to the child**: two age levels, and pace that speeds up or eases off
- **Rewards**: up to three stars a game and 32 stickers to collect
- **Private**: video is processed on the device. No accounts, ads or analytics
- **Works offline** after the first run, when installed

## Games

| | Game | What the child does | Uses | Two players |
|---|---|---|---|:---:|
| <img src="docs/games/fruit.jpg" width="110" alt=""> | **Fruit Splash** | swipes fruit | hands | ✓ |
| <img src="docs/games/bubble.jpg" width="110" alt=""> | **Bubble Buddies** | pops bubbles to free little friends | hands | ✓ |
| <img src="docs/games/sky.jpg" width="110" alt=""> | **Sky Flyer** | flaps to climb, leans to steer, ducks under arches | whole body | |
| <img src="docs/games/scrub.jpg" width="110" alt=""> | **Scrub & Find** | brushes away sand or mud to uncover surprises | hands and arms | ✓ |
| <img src="docs/games/drum.jpg" width="110" alt=""> | **Drum Jam** | hits drums as the balls land, bringing in a band | hands and arms | ✓ |
| <img src="docs/games/bugs.jpg" width="110" alt=""> | **Bug Catcher** | claps hands around fireflies to fill a jar | both hands | ✓ |
| <img src="docs/games/hop.jpg" width="110" alt=""> | **Star Hop** | steps, jumps and ducks to catch stars | whole body | |
| <img src="docs/games/tennis.jpg" width="110" alt=""> | **Tennis** | swings an arm to rally with Wig | arm | |
| <img src="docs/games/bowl.jpg" width="110" alt=""> | **Bowling** | steps to aim, swings an arm up to roll | arm and stepping | take turns |
| <img src="docs/games/dance.jpg" width="110" alt=""> | **Freeze Dance** | dances, then holds still | whole body | |
| <img src="docs/games/balloon.jpg" width="110" alt=""> | **Balloon Keep-Up** | bats balloons to keep them up | hands | ✓ |
| <img src="docs/games/goalie.jpg" width="110" alt=""> | **Super Goalie** | blocks shots | hands and stepping | |
| <img src="docs/games/animal.jpg" width="110" alt=""> | **Copy the Animal** | matches arm poses | arms | |
| <img src="docs/games/letter.jpg" width="110" alt=""> | **Letter Pop** | finds the letter or number called out | hands | ✓ |
| <img src="docs/games/shape.jpg" width="110" alt=""> | **Shape Rush** | fits the hole in a foam wall: arm shapes, leans, squats | whole body | |

Whole-body games follow one child. Standing still or holding arms out is designed not to score, though wild flailing can still earn a few points in Balloon Keep-Up and Drum Jam, and slow, steady arm sweeps can earn more than that in Drum Jam.

## Quick start

![How it works](docs/how-it-works.svg)

### You need

- A recent phone or tablet, or a computer with a webcam
- Wi-Fi for the first run, to download the tracking engine
- For the TV: video output. Most Galaxy S flagships and USB-C iPhones have it (Lightning iPhones need Apple's Digital AV Adapter). Most Galaxy A models do not.
- Clear floor, with room to step, jump, lean and squat

### Phone to TV

1. Open [the app](https://johnlaz.github.io/wiggle/app/). iPhone: Share, then **Add to Home Screen**. Android Chrome: menu, then **Install app**. If it was installed before version 1.7.0, remove it and install it again so Exit can bring back the system buttons.
2. Press **Play** once on Wi-Fi so the tracking engine downloads.
3. Connect a USB-C hub with HDMI and power pass-through. Use screen mirroring and set the TV to **Game Mode**. A wire has much less delay than AirPlay or Chromecast.
4. Stand the phone sideways just above or below the TV, back camera toward the players.
5. Before handing over: turn on Do Not Disturb, keep the phone charging, and use **Guided Access** (iPhone) or **App pinning** (Android).

A tablet or phone also works on its own, propped in landscape with the front camera facing the player. Tablets start on the front camera. Phones start on the back camera for TV play, so switch to front on the start screen. The choice is remembered.

### Laptop or PC

Connect to the TV by HDMI, put a wide-angle USB webcam just above or below the screen, and use an up-to-date Chrome or Edge with hardware acceleration on. Pick the webcam in Grown-ups. Built-in laptop webcams often see a narrower area, so players stand farther back. This setup has not yet been tried on real hardware.

## How to play

- **Choose** by reaching out and holding a hand over a button. Hands resting on the tummy or at the sides do nothing.
- **Menu**: up to six games a page. The big arrows or a finger swipe turn pages.
- **Wiggle Mix**: alternates hand games and whole-body games, shows what is next with a countdown, waits if nobody is in view, and can be stopped at any point.
- **Step-back prompt**: a yellow border appears if a player is too close or near the edge of the picture.
- **Pause**: hold a hand on the Pause button.
- **See the games**: browse and try them by touch, with no camera.
- **Exit**: on the start screen and game menu. Tap twice. It turns the camera off and leaves full screen; if the device will not let a web app close itself, it says to swipe up or press Home.

### Mirror mode

Turns the live camera picture into the background, with the things to touch around the child. Switch it on from a game's instructions screen or in Grown-ups. It is off to begin with.

- Works in Fruit Splash, Bubble Buddies, Drum Jam, Bug Catcher, Balloon Keep-Up and Letter Pop. The others play as usual.
- The picture zooms toward the child and holds still while they move a little. It follows when they step well to one side, so things near the edges may need a step or a lean.
- Standing closer gives a sharper picture. The effects can trail the live picture slightly.
- New in 1.7.0 and tested only with a simulated camera.

### Game notes

- **Sky Flyer**: pick the bird or the dragon on the instructions screen. The wings copy the child's arms, and each downward flap lifts. Rings and stars score, arches need a duck, rock spires need a lean the other way. Bumping something costs no points. Every flight ends at the nest, so a child who only stands there still picks up a few points (one star). On a touch screen, slide to steer, tap high to flap and hold low to duck.
- **Tennis**: the player runs to the ball by itself; the child only swings. Swing when the ring turns green. Good timing can send the ball past Wig for a point, and every fifth hit in a row earns a bonus. Either arm works. Swinging nonstop still returns some balls, but timed swings score more. On a touch screen, tap.
- Sky Flyer and Tennis are new in 1.8.0 and have been tested only with a simulated player.
- **Scrub & Find** alternates Dino Dig and Muddy Wash. Brisk scrubbing counts and slow drifting does not, so a picture is not cleared by accident. A "Here!" ring points at what is left if a child stalls.
- **Bowling**: four frames for little kids (with bumpers), five for big kids (with gutters). Step left or right to aim, let an arm hang, then swing it up in front. A faster swing rolls faster. Standing still or holding arms out never rolls. Kids can take turns. It ends after the last frame, not on the clock, and is not part of Wiggle Mix. On a touch screen, flick up.
- **Bug Catcher**: put a hand on each side of a bug until the ring turns green, then clap. Clapping without aiming scares bugs away. Big kids leave the bees alone.
- **Drum Jam**: a ball flies to a drum, lands and waits a moment, so camera and TV delay do not make a child late. Hits close to the landing score more, and a run of catches adds bass, chords and melody. Hammering every drum at once scores very little.
- **Shape Rush** has eight walls: Big T, Big V, Cactus, Rocket, Up and Down, Airplane, Frog Squat and Duck Under. The shape counts if it is there as the wall arrives, and a miss costs nothing. Leg poses are not tracked.

## Grown-ups menu

Press and hold **Grown-ups** with a finger for 2 seconds.

| Setting | Choices (first is the default) |
|---|---|
| Level | Little kid, Big kid |
| Round length | 60, 90 or 45 seconds |
| Adjusts to your child | On, Off |
| Letter Pop uses | A B C, a b c, 1 2 3 |
| Players together | One, Two (hand games) |
| Watch for other people | Auto (faster), Always (keeps the player locked during games) |
| Hover-to-pick speed | Normal, Slow, Quick |
| Sound effects, Music, Spoken help | On, Off |
| Stretch break | Every 15, 20 or 10 minutes, Off |
| Mirror mode (see yourself) | Off, On |
| Camera window in games | Off, On |
| Speed meter | Off, On |

Also here: voice choice, camera choice, reset scores and stickers, and a note to the developer. Voices come from the device; iPhone can download "Enhanced" voices in its accessibility settings.

## If something is wrong

| Problem | Try |
|---|---|
| Tracking will not download | Check Wi-Fi and content blockers, then **Try again**. The error screen shows a detail line worth sending. |
| Camera does not start | Allow camera access for the site, and close other apps using the camera. |
| Child is not picked up | Light the child from the front, show head to hips (whole body for body games), and move others out of view. |
| Feels slow or jumpy | Use a cable and TV Game Mode. Close other apps. Turn on Speed meter to see frame rates. |
| Old version showing | Close the app fully and open it again while online. The version is shown on the start screen. |

## Privacy

- Camera frames are processed on the device. Nothing is recorded or uploaded.
- Scores, stickers and settings stay in the browser's local storage.
- The tracking engine is MediaPipe Tasks Vision **pinned to 0.10.32**, loaded from jsDelivr, with the pose "lite" model from Google's model storage. Both are cached for offline use.
- The 1.x releases of that engine report usage metrics to Google. Do not upgrade it without reviewing that. The page's Content-Security-Policy also limits outbound connections.

## For developers

    index.html   landing page
    app/         the app: single-file index.html, manifest, service worker, icons, screenshots
    docs/        README and landing page images

- **Run it:** serve the folder over https (or localhost) and open `app/`. GitHub Pages works as is.
- **Release:** change `VERSION` in `app/index.html` and `SHELL` in `app/sw.js` together.
- **Two copies:** changes go to `johnlaz/wiggle`. `johnlaz/test` is for trying major changes first. They share one web address, so each keeps its own offline files, and the `/test/` copy keeps its own settings and stickers.
- **Speed:** body tracking runs in a background thread and falls back to the page if a browser cannot do that. A stalled tracker is restarted. Hands are predicted slightly ahead to hide camera delay.
- **Self-host the model:** place `pose_landmarker_lite.task` in `app/`.

## Credits

Fredoka font (SIL OFL 1.1). MediaPipe (Apache 2.0). All game art and sound are drawn and synthesized in code.

© 2026 LAZLAB Creations · [lazlab.io@gmail.com](mailto:lazlab.io@gmail.com?subject=Wiggle%20Room)
