# Wordle

Guess the 5-letter word in 6 tries. After each try the letters change color: green is a correct letter in the correct place, yellow is a letter that's in the word but in the wrong place, and gray is a letter that isn't in the word.

Live here: https://wordle-rho-rust.vercel.app

<img width="886" height="888" alt="image" src="https://github.com/user-attachments/assets/306e4293-54da-454b-8578-88edf5bbddb7" />

<img width="1004" height="958" alt="image" src="https://github.com/user-attachments/assets/cc9607c2-bc60-4f0f-b71e-1d5d3374bf9c" />

## Features

- picks a random word from a built-in list, works entirely offline
- typing from a physical keyboard or the on-screen keyboard
- the on-screen keyboard colors letters that have already been guessed
- "Not enough letters" message when the word is too short
- after a win or a loss it shows the result and a "Play again" button
- a few tests in Vitest

## Stack

React 19, TypeScript, Vite 8, Vitest

## Running locally

```bash
git clone https://github.com/EepySoldier/wordle.git
cd wordle
npm install
npm run dev
```

Tests: `npm test`.

## Technical decisions

- **Vite instead of Next.js**: the game runs entirely in the browser and needs no server, routing or data fetching, so Next.js wouldn't add anything here
- **Logic in a single hook**: the whole game state lives in `useWordle`, and the components only display it
- **Guess evaluation in a pure function**: `evaluateGuess` marks the green letters first and only then the yellow ones, so repeated letters don't get a color more times than they appear in the word. It's a pure function, so it's easy to test
- **Keyboard colors computed from the guess history**: I don't keep them in a separate state, so they can't get out of sync with the board
- **No dictionary check**: the word list is short, so I accept any 5 letters so the game doesn't reject real words

<img width="669" height="713" alt="image" src="https://github.com/user-attachments/assets/621eb5a2-0cfc-4eb4-b097-3a5d92719ac8" />
