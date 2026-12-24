# Math Grab

**Version 1.0** · made by **ChopChopBunny**, a secondary school mathematics teacher · [CC BY-NC-SA 4.0](LICENSE)

Math Grab is a space-grappling maths game for the classroom. Students swing between platforms by answering maths questions, from Prep all the way to Year 12. It is a single HTML file that runs in any modern browser, needs no install and no internet, and works on school Windows PCs, laptops, tablets and phones.

## What's inside

* **Secondary (Years 7–12):** 177 planets covering the Australian Curriculum v9.0 Mathematics for Years 7–10 (including the optional 10A content), and QCAA senior General Mathematics, Essential Mathematics, Mathematical Methods and Specialist Mathematics. It also has Laser Labs (graphing), the Holo-Forge (3D solids, nets and projections) and PSMT (problem-solving and modelling task) practice.
* **Primary (Prep–Year 6):** a separate world with 135 planets, one for each Australian Curriculum v9.0 content description from Prep to Year 6. Students play as a robot, answer by tapping, sorting and dragging pictures or on a big number pad, and can have questions read aloud.
* **Levels for every student:** every planet has 14 levels, plus easier levels below for students working at an earlier year level (ICP). Difficulty adapts as students answer; nothing is locked.
* **Cognitive verbs** (Identify, Calculate, Explain, Justify …) start every question, and every planet has a short guide and worked steps.
* **Hands-on tools:** a see-through ruler and protractor to drag onto pictures, an on-screen scientific calculator (fx-82AU style) and a graphics calculator.
* **Rewards:** coins, cosmetics for the alien and robot, and bonus games (Meteor Defence and Shark Chase), with a spaceship in Secondary and a UFO in Primary.
* **Study Plans:** a teacher builds a term plan in the game and shares it as a code. Students see what to practise each week, and send progress reports back as files. No server or accounts are needed.
* **Classroom Mode (optional):** a small teacher app (`classroom/`) runs a lesson over the school network. Students join with a room number, the teacher chooses the planets and levels, and sees live progress, an anonymous leaderboard, and who is away or idle.

## Playing it

Download `math-grab.html` from the [Releases](../../releases) page and open it in Chrome, Edge, Firefox or Safari. Progress is saved in the browser on that device. Choose **Primary** or **Secondary** at the top of the main menu.

For Classroom Mode, see [classroom/README.md](classroom/README.md).

## Privacy

Math Grab has no accounts, no tracking and no internet connection. Progress stays in the browser on each device. Classroom Mode runs on the teacher's own computer on the school network, so class data goes only to the teacher. Students choose their own display name, and nothing else about them is collected.

## Building from the source

You need Python 3 and Node.js.

```
cd tools && npm install && cd ..     # once
python3 build.py                     # makes dist/math-grab.html
python3 tools/run_tests.py           # runs the tests (the browser tests need Playwright)
```

See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for how the code is organised and how to add a planet.

## Licence

Math Grab © 2026 ChopChopBunny, licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence](https://creativecommons.org/licenses/by-nc-sa/4.0/).

You may use, share and adapt Math Grab for free, including in schools, as long as you:

* give credit to ChopChopBunny,
* don't use it for commercial purposes, and
* share any changed versions under the same licence.

The game includes [tiny-inflate](https://github.com/foliojs/tiny-inflate) (MIT licence); see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Curriculum acknowledgements

Curriculum codes and content descriptions are modified from the Australian Curriculum: Mathematics, Version 9.0. © Australian Curriculum, Assessment and Reporting Authority (ACARA) 2010 to present, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). ACARA does not endorse any product that uses ACARA material. For the latest version, see the [Australian Curriculum website](https://www.australiancurriculum.edu.au).

Senior topics and criteria are modified from the QCAA General Mathematics, Essential Mathematics, Mathematical Methods and Specialist Mathematics syllabuses. © State of Queensland ([QCAA](https://www.qcaa.qld.edu.au/copyright)), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The QCAA does not support and is not affiliated with Math Grab.
