# Context

When I was a child, my father bought an [Intellivision](https://en.wikipedia.org/wiki/Intellivision) console and introduced me (and himself) to the digital world of the 80ties and its games. For several years, we had a blast with it. One of the games that kept enthralling us is [Night Stalker](https://en.wikipedia.org/wiki/Night_Stalker_(video_game)) (also see [Night Stalker @ Games Database](https://www.gamesdatabase.org/game/mattel-intellivision/night-stalker)). It is a simple run and shoot game, played from a top-down bird perspective, and with the single objective to survive a hostile maze as long as possible while accumulating points. One would get points by shooting killer robots, bats, and a spider over and over again. This is one of the few Intellivision games that I memorized well...

Fast forward to my current life: a few years ago, I decided to try programming animated computer games. I wanted to start simple, pick something that I knew from my past, and translate it into the modern world without having to write an emulator first. Guess which game came to my mind first... 😀

# Goal(s)

This project has 2 goals:

1. Revive the 1982 Night Stalker game for Intellivision on a modern computing platform

2. Utilize state-of-the-art frameworks for re-implementing the game play and learn how to write animated games

# Design Principles

I want to follow the [KISS principle](https://en.wikipedia.org/wiki/KISS_principle) and keep the Night Stalker Revived game code as direct and simple as possible. To me, software written based on this principle embodies the highest quality.

Here is what it means for this project:

* Use the higher-level computer language [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) and the associated framework [JavaFX](https://en.wikipedia.org/wiki/JavaFX) as the foundational building blocks

* Fully imitate the original gameplay and grab or pixel-copy the original sprites, sounds, and other game resources

* Use as many images for screens and screen backgrounds as possible, like the title screen or the maze background

* Implement the game's animations by using [sprite sheets](https://en.wikipedia.org/wiki/Texture_atlas) and an [adjacency list](https://en.wikipedia.org/wiki/Adjacency_list)

# Methodology

1. Generate all required resource files (sprite sheets, sound files, images, text, etc.)

2. Iteratively write game code and subsequently derive software design

