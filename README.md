# 💾 Digital Electronics Learning Lab

An interactive, beginner-friendly Streamlit web application for undergraduate
Physics and Electronics students learning number systems, combinational
logic, and sequential logic.

## 📖 Project Overview

This is a single-file Streamlit application built as a self-contained virtual
learning laboratory — the seventh module in a series alongside Logic Gates,
Electronic Components, Electrical Fundamentals, Measurements & Instruments,
Diodes & Rectifiers, and Transistors & Amplifiers. It builds directly on the
Logic Gates module by covering how digital circuits represent numbers and
text, how gates combine into useful **combinational circuits**, and how
digital circuits gain **memory** through **sequential circuits**.

It covers 7 number systems/codes and 14 combinational/sequential circuits,
each with a plain-English explanation and key facts, plus 13 live interactive
calculators and simulators driven by real Python logic (not hard-coded
results) — including genuinely stateful flip-flop, counter, and shift
register simulators that remember their state between clicks, just like real
sequential hardware.

No external APIs, AI models, databases, or internet services are used. The
whole app runs locally with just `streamlit`, `pandas`, and `matplotlib`.

## ✨ Features

- **🏠 Introduction** — analogue vs. digital, combinational vs. sequential
  logic, and why so many number systems exist.
- **🔢 Number Systems & Codes Explorer** — expandable cards for 7 systems/
  codes (Binary, Decimal, Octal, Hexadecimal, BCD, Gray Code, ASCII), each
  with a small illustrative SVG diagram, example conversion, plain-English
  explanation, applications, and — for 4 of them — a live interactive
  converter.
- **🔌 Digital Circuits Reference** — a filterable Pandas reference table of
  number systems plus expandable cards for 14 circuits: Half/Full Adder,
  Multiplexer, Demultiplexer, Encoder, Decoder, Digital Comparator, SR
  Latch, D/JK/T Flip-Flop, Asynchronous/Synchronous Counter, and Shift
  Register.
- **🎛️ Interactive Simulator** — a central hub with 9 live circuit
  simulators: Half Adder, Full Adder, 4:1 Multiplexer, 2-to-4 Decoder, SR
  Latch (with real memory — try setting both inputs low again and watch it
  hold its last state), D Flip-Flop and JK Flip-Flop (both only update on a
  simulated clock pulse, exactly like real edge-triggered hardware), a
  Binary Counter, and a Shift Register.
- **🔬 Practical Applications** — expandable cards showing these concepts at
  work in CPUs, digital clocks, rotary encoders, serial communication,
  keyboards, and computer memory.
- **🧪 Troubleshooting Lab** — 5 realistic beginner troubleshooting scenarios
  with multiple-choice questions and immediate, explained feedback.
- **📝 Quiz** — 10 multiple-choice questions (3 options each), scored out of
  100%, with a review of correct/incorrect answers, a progress bar, balloons
  for high scores, and a retake option.
- **Dashboard header** — quick stats shown via `st.metric()` on every page.

## 🎯 Learning Objectives

By the end of this module, a student should be able to:

1. Convert numbers between binary, octal, decimal, and hexadecimal.
2. Explain why BCD, Gray code, and ASCII exist and what specific problem
   each one solves.
3. Explain the difference between combinational logic (no memory) and
   sequential logic (has memory).
4. Trace the logic of a half adder and full adder, and explain how they
   chain together to build a multi-bit adder.
5. Explain how a multiplexer, demultiplexer, encoder, and decoder route
   digital signals.
6. Explain how an SR latch, D flip-flop, JK flip-flop, and T flip-flop each
   store one bit of memory, and how they differ.
7. Explain the difference between asynchronous (ripple) and synchronous
   counters, and how a shift register moves data.

## 🧩 Number Systems & Circuits Covered

**Number Systems & Codes:** Binary, Decimal, Octal, Hexadecimal, BCD
(Binary-Coded Decimal), Gray Code, ASCII.

**Combinational & Sequential Circuits:** Half Adder, Full Adder,
Multiplexer, Demultiplexer, Encoder, Decoder, Digital Comparator, SR Latch,
D Flip-Flop, JK Flip-Flop, T Flip-Flop, Asynchronous (Ripple) Counter,
Synchronous Counter, Shift Register.

## ⚙️ Installation

```bash
pip install -r requirements.txt
```

## ▶️ Running the Application

```bash
streamlit run app.py
```

Then open the local URL Streamlit prints in your terminal (usually
`http://localhost:8501`).

## 🗂️ Project Structure

```
.
├── app.py             # The complete Streamlit application (single file)
├── requirements.txt    # Python dependencies
└── README.md           # This file
```

Inside `app.py`, code is organised into clearly separated sections:

- Page config and custom CSS
- Pure calculation/logic functions (`decimal_to_binary`, `decimal_to_bcd`,
  `binary_to_gray`/`gray_to_binary`, `ascii_code`/`ascii_char`,
  `half_adder`, `full_adder`, `mux_select`, `decoder_outputs`,
  `sr_latch_next`, `d_ff_next`, `jk_ff_next`, `t_ff_next`, `counter_next`,
  `shift_register_next`, …)
- The `NUMBER_SYSTEMS` and `DIGITAL_CIRCUITS` data dictionaries
- SVG illustration generator (`draw_number_system_svg`) — every diagram is
  flattened to a single line of HTML before being injected, so Streamlit's
  Markdown renderer never mis-parses an embedded blank line as the end of
  the HTML block
- Interactive `render_*` functions (one per calculator/simulator), each
  reusable across the Explorer and Simulator pages via a `key_prefix` so
  widget keys never collide; sequential-logic simulators use
  `st.session_state` to genuinely remember state between clicks
- Quiz and troubleshooting data
- Session-state initialisation
- Sidebar navigation and the top dashboard
- One block per page (Introduction, Number Systems & Codes, Digital
  Circuits Reference, Simulator, Applications, Troubleshooting, Quiz)

## 🎓 Educational Use

This app is intended for classroom use, self-study, or as a lab companion
in an introductory digital electronics or computer engineering course,
ideally after (or alongside) the Logic Gates module — this material builds
directly on the AND/OR/NOT/etc. gates covered there.

## 🧪 Testing Notes

Every calculator and simulator in this app was directly executed (not just
loaded) through a realistic Streamlit stub during development — including
forcing toggles to their "on" state and simulating repeated clock-pulse
button clicks — specifically to catch runtime widget-type mismatches that a
simple "does it load" check would miss.

## 🚀 Future Improvements

- Add a small state-machine/timing-diagram visualiser showing a flip-flop's
  Q output over several clock cycles.
- Add a simple ALU (Arithmetic Logic Unit) simulator combining several full
  adders.
- Add printable/exportable student progress reports.
- Cross-link directly into the Logic Gates module's gate simulators.
