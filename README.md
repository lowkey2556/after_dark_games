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

Somewhere in the same forest, a fairy's light is going out. Gather twenty sparks and she will call to you. Follow the violet lights, and give her yours. When she wakes, so does the forest: night turns to morning, flowers open around her, and birds fly in to the branches.

<p align="center">
  <img src="media/fairy.webp" alt="A fairy in a long green dress with clear veined wings standing on a glowing toadstool beside the firefly" width="88%">
  <br><br>
  <img src="media/morning.webp" alt="Golden morning in the forest: bluebirds perched on blossoming branches, a bank of flowers, and the fairy hovering above her toadstool" width="88%">
</p>

<p align="center">
  <img src="media/flight.webp" alt="The firefly flying between trees and collecting sparks" width="88%">
</p>

## Abyss

You are a submarine in complete darkness, and something is listening. Every sonar pulse shows you the cave for a moment, and tells everything in it where you were. Ping, then move. Find orange tanks for air, and keep going down.

<p align="center">
  <img src="media/title.webp" alt="The word Abyss held by green tentacles, with sunbeams above and dark ridges below" width="88%">
</p>

The sea changes as you sink through it.

| Depth | |
|:--|:--|
| **0 m** | **Twilight Waters.** Fading sunlight and schools of fish |
| **500 m** | **The Midnight Zone.** No light except what lives there |
| **1,500 m** | **The Graveyard.** Sunken ships and abandoned submarines |
| **2,500 m** | **Crystal Caverns.** Glowing minerals and narrow tunnels |
| **4,000 m** | **The Bone Fields.** Skeletons of things far too large |
| **6,000 m** | **The Void.** Almost nothing to see, and something to hear |
| **8,000 m** | **The Trench.** Fire in the rock, and the Heart of the Abyss |

<p align="center">
  <img src="media/twilight.webp" alt="Sunbeams, coral and fish near the surface" width="44%">
  <img src="media/midnight.webp" alt="Glowing plants and jellyfish in black water" width="44%">
</p>
<p align="center">
  <img src="media/wreck.webp" alt="A broken ship in murky green water" width="44%">
  <img src="media/caverns.webp" alt="Violet and teal crystals lining a narrow tunnel" width="44%">
</p>
<p align="center">
  <img src="media/bones.webp" alt="A giant skull and ribs filling the water" width="44%">
  <img src="media/trench.webp" alt="Black rock split by glowing orange cracks" width="44%">
</p>

Three fragments of an ancient map lie on the way down, each sealed in a glass bottle. After a ping, a glint at the edge of the screen points to the nearest one. Put the map together and it marks the **Heart of the Abyss**, on the sea floor at the very bottom. Open it, and a wave of light climbs the whole trench to the surface, healing every creature that hunted you.

<p align="center">
  <img src="media/heart.webp" alt="A deep blue pearl with a green rim glowing inside an open shell on the floor of the trench" width="88%">
  <br><br>
  <img src="media/wave.webp" alt="A wave of light rising through the trench as the red fades out of an electric eel" width="88%">
</p>

Now and then the sonar finds an eye larger than you are. Stay quiet while it looks.

Electric eels hear you too. They crackle red for a second, then strike where the sound came from.

The sea also has gifts:

| | |
|:--|:--|
| **Trident** | Glows emerald. For twelve seconds nothing can hurt you, and your pings drive everything away |
| **Oxygen Bloom** | A closed pink flower with a yellow light inside. It fills your air |
| **Coral Armour** | For ten seconds, living coral covers the hull and takes up to two hits |
| **Manta Wings** | Two lines hook to the wingtips of a rune-marked manta ray, and it tows you along the route on your map |

<p align="center">
  <img src="media/trident.webp" alt="The submarine approaching a glowing emerald trident" width="88%">
</p>

<p align="center">
  <img src="media/manta.webp" alt="A manta ray covered in glowing runes towing the submarine on two thin lines" width="88%">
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
| **Last Light** | Stick to fly, hold **Dim** | Move to fly, hold to dim | Arrows or WASD, <kbd>Space</kbd> to dim |
| **Abyss** | Stick to steer, tap or hold **Ping** | Move to steer, click or hold to ping | Arrows or WASD, <kbd>Space</kbd> to ping |
| **Shadowbound** | Stick to creep, drag anywhere else for the moon | Drag the moon, hold on the street to creep | WASD for the moon, arrows to creep |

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
