# Spin That Wheel

[Play a round](https://elliottmkinsley.github.io/Spin-That-Wheel/) · [View the repository](https://github.com/elliottmkinsley/Spin-That-Wheel)

I built this for game nights with friends. Two to eight people play on one phone. You spin for a category, hand the phone to someone else, and try to answer as many questions as they can read before the timer runs out.

## A good question has to work out loud

Some of the quiz show clues I imported made perfect sense with a category on screen. Read one aloud on its own and suddenly nobody knows what “this planet” refers to.

I used a local language model to rewrite clues as short questions. I added checks for missing context and answers that slipped into the wording, then ran a second pass on the rejected clues. That pass recovered 6,158 questions. The December 2026 question bank has **77,199 entries across 75 categories**.

The game pulls questions from the phone's local copy. I use a hash of each question's text to remember what we've played in that browser, so I can reorder the bank without losing our history.

## Making the wheel feel mechanical

The wheel winds back a little before it spins, then slows until the last few pegs creep past the pointer. I modeled the pointer as a spring and damper so each peg pushes it out of the way and it snaps back. On phones that support vibration, you can feel each click.

I built the game in React and TypeScript with help from AI coding tools.

[Back to my profile](../../README.md)
