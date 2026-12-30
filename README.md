<img src="assets/banner.svg" alt="Abhishek Rana, CS and AI student at Newton School of Technology" width="100%">

I'm a CS and AI student at Newton School of Technology. I build computer-vision and full-stack
projects, and I care about the part where the whole thing actually runs end to end.

Most of my time right now goes into reading number plates on Indian vehicles.

## Featured projects

**[platesight-tracker](https://github.com/ranaabhishek0702-dotcom/platesight-tracker)** - video in, plate events out. A YOLOv8 detector runs on ONNX, plates are tracked across frames, and each sighting is read once and logged as one event with a confidence state, instead of one row per frame. [Live demo](https://platesight-tracker.onrender.com) (free instance, the first load can take up to a minute).

**[ThemeInspector](https://github.com/ranaabhishek0702-dotcom/ThemeInspector)** - paste a URL and get that site's design spec: colours, type scale, spacing and component styles, exportable as Markdown, JSON or CSS variables. [Live](https://theme-inspector.vercel.app).

**[MIPS-Assembler](https://github.com/ranaabhishek0702-dotcom/MIPS-Assembler)** - a MIPS assembly editor and simulator that runs entirely in the browser: Monaco editor, assembler, step execution and unit tests, no server.

**[Parking_System_AD](https://github.com/ranaabhishek0702-dotcom/Parking_System_AD)** - ParkSense, a street-parking system for Indian cities: a citizen app for bay booking and payment, a municipal dashboard with live occupancy and dynamic pricing, and a telemetry simulator.

## What I'm working on

The plate project is the one I keep pushing. Next up: multi-frame voting per track, tiling so distant plates get read, and a queue so two uploads cannot fight over one CPU. The detector's training and evaluation work lives in an archived repo, [LicensePlateReader-LPR-](https://github.com/ranaabhishek0702-dotcom/LicensePlateReader-LPR-).
