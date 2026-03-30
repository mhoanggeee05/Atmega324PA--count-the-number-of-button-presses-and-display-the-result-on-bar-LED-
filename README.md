# Button Counter – ATmega324PA (Assembly)

A simple embedded program written in AVR Assembly for the ATmega324PA microcontroller. Each time a button is pressed and released, a counter increments and the current value is displayed in binary on a bar LED connected to PORTD.

---

## Core Idea

A single 8-bit counter register (R21) is incremented on each valid button press. The value is written directly to PORTD, so each bit of the register maps to one LED in the bar — naturally displaying the count in binary from 0 to 254.
```
Button (PA0) → increment R21 → OUT PORTD, R21 → Bar LED
```

The program uses **pin polling** (not interrupts) to detect press and release, which also provides basic hardware debounce by waiting for the pin to fully return high before counting.

---

## Features

-  **Button input** on PA0 with internal pull-up resistor enabled
-  **Binary display** on 8-bit bar LED via PORTD
-  **Press-and-release detection** — counts only after the button is fully released, preventing multiple counts per press
-  **Max count lock** — halts at 255 and loops forever, preventing overflow

---

## How It Works

1. On startup, PORTD is set as output and PA0 as input with pull-up enabled.
2. The program polls PA0 waiting for it to go LOW (button pressed).
3. It then waits for PA0 to return HIGH (button released).
4. R21 is incremented and written to PORTD.
5. If R21 reaches 255, the program enters an infinite halt loop.
