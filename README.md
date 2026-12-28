# LogicLab Pro

Build logic circuits in the browser and see them work as you connect them. Teachers set challenges, and students get their answers checked automatically.

**Patent published:** Indian Patent Office, No. 202641035966 (real-time Boolean synthesis).

<img alt="LogicLab Pro circuit editor" src="https://github.com/user-attachments/assets/09ed89e5-0d1a-48d8-b79b-dcead641f4e8" />

## Demo

https://github.com/user-attachments/assets/d4896771-1280-4e55-86d0-43aaa59a54a0

## What it does

- **Build:** drag gates, switches and LEDs onto a grid and wire them together.
- **See it live:** signals move through the wires, and the truth table and Boolean expression come from your circuit.
- **Go further:** half and full adders, multiplexer, encoder, decoder, comparator and binary clock.
- **Teach:** teachers create challenges and follow student progress on a leaderboard.
- **Practise:** students solve a challenge, press check, and get a result and a score.
- **Share:** export a circuit as a file or send it as a link.

## How it works

`src/utils/circuitEvaluator.js` works out every gate from its inputs, `expressionGenerator.js` turns the circuit into a Boolean expression, and `circuitValidator.js` compares a student's circuit with the expected truth table. Accounts, challenges and scores are stored in Firebase.

## Built with

React 18, Vite, React Flow, Firebase.

## Run it

```bash
git clone https://github.com/Saket207/LogicLab-Pro-.git
cd LogicLab-Pro-
npm install
npm run dev
```

Sign up as a student or a teacher to start. Teachers can also create challenge files from the terminal with `npm run teacher`.
