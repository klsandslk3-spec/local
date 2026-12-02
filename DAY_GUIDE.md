# Day 31 / 648 — VS Code Interactive Debugger: Breakpoints, Variables & Step Controls

- **Week / Month / Module:** Week 6 • Month 2 • `S1-03`
- **Video:** [Tech With Tim: How to Use a Debugger (VS Code Breakpoints)](https://www.youtube.com/watch?v=7qZBwhSlfOo) (12m 45s | TIMELESS / ULTIMATE (Do NOT Replace))
- **Official Lab Portal:** https://code.visualstudio.com/docs/python/debugging
- **Watch Strategy:** WATCH FULL (12m 45s — Timeless skill skipped by 90% of beginners!).
- **Lookup Markers:** 00:00–03:30 setting red breakpoints; 03:30–07:30 Continue / Step Over / Step Into; 07:30–12:45 inspecting Call Stack & Watch panel.

## Daily Objective
Permanently end blind `print()` guessing. Master VS Code's interactive debugger to pause live execution, inspect every variable in RAM, and step line-by-line.

## Concepts & Real-World Use
Breakpoints, Step Over (`F10`), Step Into (`F11`), Step Out (`Shift+F11`), Local/Global Variables pane, Call Stack frames, Watch expressions. Real-world use: The #1 skill separating real software engineers from panicked copy-pasters; transfers directly to GDB in C (Phase 2 & 5) and ESP32 JTAG (Phase 6).

## 3-Tier Retention
- **Must Remember:** Step Over (`F10`) runs a function call as one step; Step Into (`F11`) enters INSIDE the function; Call Stack shows exact caller chain.
- **Do NOT Memorize:** Memorizing raw `launch.json` JSON syntax (VS Code generates it automatically).
- **Practice-Only Goal:** Step through a 3-function loop script 3 times watching variables mutate on every iteration.

## Step-by-Step Drills
1. Open VS Code, place a red breakpoint inside a `for` loop, press `F5` (Python Debugger), and inspect variable values each step.
2. Add a Watch expression (`len(results) > 2`) and step with `F10` and `F11` into a helper function.
3. Closed-tab test: inspect a function that accidentally returns `None` using ONLY the debugger (ZERO `print()` lines allowed!).
