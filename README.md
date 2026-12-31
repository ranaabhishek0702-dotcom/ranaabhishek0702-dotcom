<p align="center">
  <img src="assets/header.svg" width="100%" alt="Abhishek Rana, CS and AI student at Newton School of Technology">
</p>

I'm a CS and AI student at Newton School of Technology. I build computer-vision and full-stack
projects, and I care about the part where they actually run: a model that holds up on a plain CPU,
a browser tool with no backend to fall over, a simulator that has to be right instruction by
instruction.

I like the unglamorous half. Getting inference fast enough to feel instant, stopping one bad frame
from becoming one bad row, writing the error that names the line that broke.

Right now most of that time goes into reading number plates on Indian roads.

## Selected work

<a href="https://platesight-tracker.onrender.com"><img src="assets/01-platesight.png" width="100%" alt="PlateSight Tracker dashboard: an upload panel, the four pipeline steps, counters, and a table of tracked plate events"></a>

**01 · PlateSight Tracker** — video in, plate events out. A plate visible for 36 frames is one
event, not 36: YOLOv8 on ONNX detects it, IoU matching keeps one track per plate, OCR reads it once
on its best frame, and one SQLite row records the sighting. FastAPI and a server-rendered dashboard,
no frontend build.

[Live demo](https://platesight-tracker.onrender.com) (free instance, the first load can take a minute) · [Source](https://github.com/ranaabhishek0702-dotcom/platesight-tracker)

<a href="https://airwrite-calculator.vercel.app"><img src="assets/02-airwrite.png" width="100%" alt="AirWrite: a hand-tracking calculator with the sum 7 + 8 worked out to 15"></a>

**02 · AirWrite** — a calculator you write in the air. The webcam tracks your hand, a small MNIST
network reads the digits you draw, and the operators are read from the shape of the stroke. The
arithmetic happens in the tab: no backend, and the video never leaves the page.

[Live](https://airwrite-calculator.vercel.app) · [Source](https://github.com/ranaabhishek0702-dotcom/airwrite-calculator)

<a href="https://mips-assembler.vercel.app"><img src="assets/03-mips.png" width="100%" alt="MIPS IDE: an assembly editor on the left, registers and program output on the right"></a>

**03 · MIPS IDE** — an assembler and simulator that runs entirely in the browser. Assemble, run,
step, set a breakpoint, and watch the registers and memory change. Errors name the line that broke.
No server, no install.

[Live](https://mips-assembler.vercel.app) · [Source](https://github.com/ranaabhishek0702-dotcom/MIPS-Assembler)

<a href="https://theme-inspector.vercel.app"><img src="assets/04-themeinspector.png" width="100%" alt="ThemeInspector: enter a URL and get that site's design system back"></a>

**04 · ThemeInspector** — a site's design system, extracted. Paste a URL or its HTML and get the
colours, type scale, spacing and component styles back as Markdown, JSON or CSS variables. Needs
your own Gemini API key.

[Live](https://theme-inspector.vercel.app) · [Source](https://github.com/ranaabhishek0702-dotcom/ThemeInspector)

<a href="https://parkingsystemad.vercel.app"><img src="assets/05-parksense.png" width="100%" alt="ParkSense municipal dashboard: occupancy, revenue, violations and a zone heatmap, in simulation mode"></a>

**05 · ParkSense** — a street-parking system for Indian cities, built as a working local demo:
simulated bay sensors feed occupancy into Firebase, a pricing engine moves the hourly tariff with
demand, a citizen web app holds and pays for a bay, and a municipal dashboard shows occupancy,
revenue and violations. The deployed page you can open is the dashboard running in simulation mode.

[Live](https://parkingsystemad.vercel.app) · [Source](https://github.com/ranaabhishek0702-dotcom/Parking_System_AD)

## Reach me

Open an issue on any of the repos above.
