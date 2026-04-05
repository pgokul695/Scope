# 🔬 Scope — Live Python Variable Inspector

> A browser-native Python debugger with live variable inspection, built with Monaco Editor and Pyodide WASM. No backend. No install. Just open and run.

---

<div align="center">

![Python](https://img.shields.io/badge/Python-WASM%20%7C%20Pyodide-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Monaco](https://img.shields.io/badge/Editor-Monaco-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![HTML](https://img.shields.io/badge/Built%20With-HTML%20%2F%20CSS%20%2F%20JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 📚 Academic Context

| Field | Details |
|---|---|
| **Course** | CST302 — Compiler Design |
| **Institution** | APJ Abdul Kalam Technological University |
| **Guide** | Sabitha MG |
| **Topic** | Live Variable Analysis — a classical data-flow analysis problem in compiler optimization |

This project is a practical, visual demonstration of **live variable analysis**, a core concept in compiler design where the compiler determines which variables are "live" (i.e., will be used in the future) at each point in the program. Rather than a static analysis pass, Scope makes this dynamic and interactive — letting you *watch* variables come in and out of scope as your Python program executes, line by line.

---

## ✨ Features

- **Monaco Editor** — full-featured code editor with Python syntax highlighting, line numbers, and gutter indicators showing the currently executing line
- **Pyodide WASM Runtime** — runs real CPython in the browser via WebAssembly; no server, no Python install required
- **Line-by-line Execution Tracing** — uses Python's `sys.settrace()` to intercept every line execution and capture variable state
- **Live Variable Panel** — shows all in-scope variables in real time with name, type (color-coded badges), and current value
- **Change Animation** — variables flash when their value changes; new variables appear with a "new" badge; out-of-scope variables fade out
- **Execution Trace Log** — a scrollable timeline of every executed line with step count and elapsed time
- **Console Output** — captures all `print()` calls with timestamps, styled like a terminal
- **Speed Control** — adjustable execution speed slider (10ms–1000ms per step)
- **Pause / Resume / Reset** — full control over execution flow
- **Zero Dependencies at Runtime** — single HTML file, everything loaded from CDN

---

## 🖥️ How It Works

```
┌──────────────────────────────────────────────────────────┐
│  SCOPE  [▶ Run]  [⏸ Pause]  [↺ Reset]   status: ● ready │
├─────────────────────┬──────────────────┬─────────────────┤
│                     │  EXECUTION TRACE │  LIVE VARIABLES │
│   MONACO EDITOR     │                  │                 │
│                     │  Line 1 → ...    │  x   int   42   │
│  (Python code here) │  Line 2 → ...    │  name str "hi"  │
│                     │  Line 3 → ...    │  arr list [1,2] │
│                     │                  │                 │
├─────────────────────┴──────────────────┴─────────────────┤
│  CONSOLE OUTPUT                                           │
└──────────────────────────────────────────────────────────┘
```

### Execution Flow

1. User writes Python code in the Monaco Editor
2. On **Run**, the code is sent to the Pyodide WASM runtime
3. A custom `sys.settrace()` tracer is injected into the Python interpreter
4. Before each line executes, the tracer serializes `frame.f_locals` — all local variables — back to JavaScript
5. The UI updates the Variable Panel, Execution Trace, and Editor highlight in real time

### The Tracer (Core Logic)

```python
import sys

def make_tracer(callback):
    def tracer(frame, event, arg):
        if event == 'line':
            local_vars = {
                k: v for k, v in frame.f_locals.items()
                if not k.startswith('_')
            }
            callback(frame.f_lineno, local_vars)
        return tracer
    return tracer
```

This is analogous to how a compiler's **live variable analysis** pass walks through the program's control-flow graph — except here it happens at runtime, visually, step by step.

---

## 🧠 Compiler Design Connection

**Live Variable Analysis** is a backward data-flow analysis used in compilers to:

- Determine which variables are "live" at each program point
- Enable **dead code elimination** (if a variable is written but never read again, the write is useless)
- Guide **register allocation** (variables that are live simultaneously cannot share a register)

A variable `v` is **live** at a program point `p` if there exists a path from `p` to a use of `v` that doesn't pass through a definition of `v`.

Scope visualizes the runtime analogue of this: at every line, you can see exactly which variables exist, what they hold, and when they disappear — making the abstract concept of liveness concrete and intuitive.

---

## 🚀 Getting Started

Since Scope is a single HTML file with no build step, getting started is trivial:

### Option 1 — Open Directly
```bash
# Clone the repo
git clone https://github.com/<your-username>/scope.git
cd scope

# Open in browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 2 — Serve Locally (recommended for Pyodide)
```bash
# Python
python -m http.server 8080

# Node
npx serve .
```
Then visit `http://localhost:8080` in your browser.

> **Note:** Pyodide loads from CDN on first use (~10MB). An internet connection is required on first load; subsequent loads may be cached by the browser.

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| [Monaco Editor](https://microsoft.github.io/monaco-editor/) | Code editor (same engine as VS Code) |
| [Pyodide](https://pyodide.org/) | CPython compiled to WebAssembly |
| HTML / CSS / Vanilla JS | UI, animations, layout |
| Google Fonts — JetBrains Mono, DM Mono | Typography |

No npm. No build tools. No backend. Everything runs in a single browser tab.

---

## 📁 Project Structure

```
scope/
├── index.html        # Entire application — editor, runtime, UI
└── README.md         # This file
```

---

## 📖 Sample Program (Pre-loaded)

```python
def fibonacci(n):
    a, b = 0, 1
    result = []
    for i in range(n):
        result.append(a)
        a, b = b, a + b
    return result

numbers = fibonacci(8)
total = sum(numbers)
label = "Sum of Fibonacci"
data = {"label": label, "value": total, "series": numbers}
print(f"{label}: {total}")
```

Run this to watch `a`, `b`, `result`, `i`, `numbers`, `total`, `label`, and `data` appear, change, and evolve — one line at a time.

---

## 🙏 Acknowledgements

- **Sabitha MG** — for guidance and mentorship throughout the course
- **APJ Abdul Kalam Technological University** — CST302 Compiler Design curriculum
- The [Pyodide](https://pyodide.org/) and [Monaco Editor](https://microsoft.github.io/monaco-editor/) open-source communities

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.
