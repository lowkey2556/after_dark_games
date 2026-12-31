<p align="center">
  <img src="media/banner.jpg" alt="The home screen: a firefly in a forest, a submarine beside a giant eye, and a shadow creature under a full moon" width="100%">
</p>

<h1 align="center">After Dark 🌃</h1>

<p align="center">
  <em>Three small games for late at night.<br>
  Pick a light, or pick the dark.</em>
</p>

<p align="center">
  <a href="https://lowkey2556.github.io/after_dark_games/"><b>Play now</b></a>
</p>

## Last Light ✨

You are a firefly in a very dark forest, and your glow is slowly fading. Drifting sparks keep you bright. The brighter you are, the farther you see, and the more moths notice you. Hold **Dim** to fold your light away and slip past them.

<p align="center">
  <img src="media/flight.webp" alt="The firefly flying between trees and collecting sparks" width="88%">
</p>

## Abyss

You are a submarine in complete darkness, and something is listening. Every sonar pulse shows you the cave for a moment, and tells everything in it where you were. Ping, then move. Find orange tanks for air, slip through the shipwrecks, and keep going down.

<p align="center">
  <img src="media/title.webp" alt="The word Abyss held by green tentacles while a sonar pulse passes behind it" width="88%">
</p>

Three fragments of an ancient map lie near the start, each sealed in a glass bottle. After a ping, a glint at the edge of the screen points to the nearest one. Put the map together and it marks the **Heart of the Abyss**, on the sea floor at the very bottom.

<p align="center">
  <img src="media/heart.webp" alt="A giant shell ringed with runes, open around a glowing teal pearl" width="88%">
</p>

Now and then the sonar finds an eye larger than you are. Stay quiet while it looks.

<p align="center">
  <img src="media/wreck.webp" alt="A sonar pulse revealing a broken shipwreck, jellyfish and the cave walls" width="88%">
</p>

Electric eels hear you too. They crackle red for a second, then strike where the sound came from.

The sea also has gifts:

| | |
|:--|:--|
| **Trident** | Glows emerald. For twelve seconds nothing can hurt you, and your pings drive everything away |
| **Oxygen Bloom** | A closed pink flower with a yellow light inside. It fills your air |
| **Coral Armour** | Living coral grows over the hull and takes the next two hits |
| **Manta Wings** | Clamps lock onto a rune-marked manta ray, and it tows you along the route on your map |

<p align="center">
  <img src="media/trident.webp" alt="The submarine approaching a glowing emerald trident" width="88%">
</p>

<p align="center">
  <img src="media/manta.webp" alt="A manta ray covered in glowing runes towing the submarine through a cave" width="88%">
</p>

## Shadowbound

You are a scrap of shadow in a gothic city, and moonlight burns. Drag the moon across the sky and every shadow in the street swings with it. Line up houses, trees, statues and passing carriages into a path, and reach the forest gate before sunrise.

<p align="center">
  <img src="media/street.webp" alt="The shadow creature hiding beneath a tree as a carriage passes" width="88%">
</p>

When the clouds glow, lightning is close. The street turns violet where it will strike, so find another place to hide.

<p align="center">
  <img src="media/lightning.webp" alt="Lightning flooding the street with light" width="88%">
</p>

## Controls

| | Touch | Mouse | Keyboard |
|:--|:--|:--|:--|
| **Last Light** | Drag to fly, hold **Dim** | Move to fly, hold to dim | Arrows or WASD, <kbd>Space</kbd> to dim |
| **Abyss** | Drag to steer, tap or hold **Ping** | Move to steer, click or hold to ping | Arrows or WASD, <kbd>Space</kbd> to ping |
| **Shadowbound** | Drag the sky for the moon, the street to creep | Drag the moon, hold on the street to creep | WASD for the moon, arrows to creep |

<kbd>P</kbd> pauses and <kbd>M</kbd> mutes. The games also pause themselves when you look away.

## Play 🌠

[Play in your browser](https://lowkey2556.github.io/after_dark_games/), on a phone or a laptop. Or download [`index.html`](index.html) and open it in any modern browser. That one file is all three games: nothing to install, nothing to load, and it works offline.

<details>
<summary><b>How it is made</b></summary>
<br>

- The forest, the caves and the city are painted with code when a game opens, then lit with WebGL 2. The only pictures inside the file are three small scenes from the games, used on the home screen.
- In Abyss, each pulse casts 512 rays through the cave, so rocks really do block it and hide what is behind them.
- In Shadowbound, every shadow is projected from the shape of the thing that casts it, and the rules use those same shapes. If it looks dark, it is safe.
- All wind, water, bells, sonar and thunder are synthesised as you play.
- If frames run slow, the games lower their resolution and effects until they are smooth again.

</details>

<p align="center"><sub>Set in JetBrains Mono, under the SIL Open Font License.</sub></p>
