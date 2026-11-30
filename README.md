# Leo the Letter Explorer

A 2D educational platformer for children aged 5 to 9 that teaches simple English words.
Leo the fox collects letters to build animal words, with help from Ollie the owl.

Made with [GDevelop 5](https://gdevelop.io) for a university serious-game project.

## Story

Leo the fox explores a colourful world. Ollie the owl gives hints.
To open the gate at the end of each level, Leo must build the right words.

## How to play

| Key | Action |
| --- | --- |
| Right arrow | Walk right |
| Left arrow | Walk left |
| Space | Jump |
| Mouse click | Choose an answer in the quiz and press buttons |

**Level 1 – Animals**

1. Look at the picture and the empty word at the top of the screen (for example `_ _ _`).
2. Collect the letters in the correct order: C, A, T.
3. Wrong letters never cost a life. Ollie gives a hint instead.
4. Build 4 words: CAT, DOG, PIG and HEN.
5. Avoid Snappy the snail and the water. You have 3 hearts.
6. Open the gate and answer the final quiz: click the picture that matches the word shown.

## Learning goals

- Recognise and spell simple English animal words.
- Link a written word to its picture.
- Learn without punishment: mistakes give help, not game over.

## Game features

- 4 scenes: MainMenu, Level1, Level2, EndScreen
- Word-builder mechanic with a final picture quiz
- Platformer movement, enemies, hearts, stars and score
- Animated characters (Idle, Walk, Jump, Hurt, Celebrate)
- Layers: BG, Base layer, UI
- Global, scene and object variables
- Timers for hints, feedback, invincibility and transitions
- Music, sound effects and interface sounds

## Project status

| Scene | Status |
| --- | --- |
| MainMenu | Done |
| Level1 | Playable |
| Level2 | In progress |
| EndScreen | In progress |

## How to open the project

1. Install [GDevelop 5](https://gdevelop.io/download).
2. Download or clone this repository.
3. In GDevelop, choose **Open a project** and select `leo-letter-explorer.json`.
4. Press **Preview** to play.

```bash
git clone https://github.com/YOUR_USERNAME/leo-letter-explorer.git
```

## Project structure

```
leo-letter-explorer/
├── leo-letter-explorer.json   GDevelop project file
├── assets/                    Fonts and button images
├── *.png, *.jpeg              Game images
├── *.mp3, *.ogg, *.wav        Music and sounds
└── README.md
```

## Credits

- Engine: GDevelop 5
- Some graphics and sounds: GDevelop asset store and [Kenney](https://kenney.nl) (CC0)
- Characters, cards and interface graphics: made for this project


