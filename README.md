# SAC-1027 on a 7-segment display

A Logisim-evolution circuit that spells **SAC-1027** on a single 7-segment display, one character per clock cycle. (The "S" looks like a 5.)

## How it works
- A 3-bit ripple (asynchronous) up counter made from J-K flip-flops steps through 8 states.
- AND, OR, NOT and XOR gates decode each state into the seven segments (a to g).

| Count (C B A) | a b c d e f g | Shows |
|---|---|---|
| 000 | 1 0 1 1 0 1 1 | S |
| 001 | 1 1 1 0 1 1 1 | A |
| 010 | 1 0 0 1 1 1 0 | C |
| 011 | 0 0 0 0 0 0 1 | - |
| 100 | 0 1 1 0 0 0 0 | 1 |
| 101 | 1 1 1 1 1 1 0 | 0 |
| 110 | 1 1 0 1 1 0 1 | 2 |
| 111 | 1 1 1 0 0 0 0 | 7 |

## How to run
1. Open `sac_1027_display.circ` in [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) (the file was saved with v5.1.0).
2. With the poke (hand) tool, click the input marked **high** so it reads 1. The counter will not move while it is 0.
3. Turn on **Simulate > Auto-Tick Enabled** (Ctrl+K).
