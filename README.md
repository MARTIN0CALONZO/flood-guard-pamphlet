FLOOD GUARD — Interactive User Instruction Manual

"Know the water before it reaches you."

An interactive, single-page web manual for Flood Guard, a low-cost flood detection device built for Filipino households. The page teaches users how the device works, lets them try a live flood simulator, walks them through installation, and previews the companion mobile app.

About the Project

Floods are a constant reality in the Philippines, especially during the rainy season. Floodwater can enter homes and buildings without anyone noticing. Flood Guard is an early-warning device that helps homeowners detect whether a flood is present and how high the water has risen, using three water-level sensors, three LED indicators, and a buzzer.

This repository contains the interactive user instruction manual, a single index.html file that works on desktop and mobile, with no build step and no backend.

Alert Levels
Level	LED	Meaning	What to do
—	None	All clear, no water detected	Stay alert during heavy rain
1	Blue	Build-up, water reached the lowest sensor	Start watching conditions and prepare
2	Yellow	Moderate, water reached the middle sensor	Move valuables and appliances higher, be ready to leave
3	Red + Buzzer	Heavy, highest sensor reached	Act immediately and follow evacuation advice
Features
Interactive Flood Simulator: tap preset water levels or drag a slider (or run "Simulate Rising Floodwater") and watch the sensor wires, LEDs, and control box respond in real time.
Buzzer Simulation: Web Audio API siren (about 2.9–3.7 kHz) that triggers at Level 3, with a sound on/off toggle, test alarm, and silence buttons.
10-Step Installation Guide: a checklist whose progress is saved in your browser (localStorage), with a reset option.
Package & Safety Notes: what's in the box, plus safety rules users tap to acknowledge.
Companion App Preview: mockups of the Flood Guard mobile app's Dashboard, Alert, and Control pages (v1.0, about 7.1 MB).
QR Code Sharing: generates a QR code client-side so the manual can be opened instantly on a phone.
Responsive, touch-friendly UI: dark "cyber" theme with LED glow effects and animations.
What's in the Box
Flood Guard Control Box (three LEDs and a buzzer)
Five-Wire Sensor Cable Set (Ground, Level 1, Level 2, Level 3, buzzer)
Flood Guard Mobile App (v1.0)
Power Supply (9V battery, can be rechargeable)
Safety Notes
Flood Guard is an early-warning aid and does not replace evacuation advice from local authorities.
Keep the control box and all electrical connections above any possible water level. Only the sensor tips should ever touch water.
Switch the device off and disconnect power before changing any wiring.
Do not let the control box get wet.
Tech Stack
HTML5 / CSS3 / vanilla JavaScript (single file)
Tailwind CSS via CDN
QRCode.js for QR generation
Web Audio API for the buzzer simulation
Google Fonts: Inter and Orbitron

An internet connection is needed on first load for the CDN scripts and fonts.
