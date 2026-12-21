 # hexapod-pet-bot
# A mini six-legged companion robot built to bring comfort, routine, and play to elderly people and
children who spend time alone at home. It uses a 3D-printed body and leg assemblies printed in
lightweight eSUN PLA-LW Black filament, paired with 6 legs and 18 MG90 metal gear servos (3 joints
per leg) so it can balance steadily indoors, walk forward or backward, turn in any direction, and
perform dance movements
# In this v1.0 build, it works as a manual Wi-Fi companion driven by an ESP32, using a 2.0-inch
ST7789V SPI TFT display to show emotions, actions, charging status, and warnings. Two 16-channel
servo driver shields give 32 PWM channels total—enough for all 18 joints with 14 spare channels left
over.
# The ESP32 also hosts a web dashboard for complete control, including an alarm and task routine
system where users can add daily routines. At scheduled times, the TFT display shows the next task
and time for 10 seconds while the buzzer sounds for 5 seconds; once the timer ends, the buzzer
sounds again and automatically switches to the next task. Future roadmap plans include adding a
camera module (to see where the bot is and what it sees) and a GPS tracker module for location
tracking
# Why I Want to Build This Project: This is my favorite project and something I am genuinely
passionate about and deeply interested in. I am really excited to build this hexapod companion from
scratch—bringing together 3D printing, embedded electronics, and multi-leg robotics to create
something fun, helpful, and interactive.
# 3D-Printed Body & Leg Structure: Custom chassis, brackets, and legs using eSUN PLA-LW Black
filament to keep weight low while providing clean mounting points for servos, wiring, and the
display.
# Full 18-DOF Hexapod Motion: 6 legs with 3 MG90 metal gear servos each (18 active servos, plus
2 spares), supporting forward/backward walking, directional turning, and dance presets via 2 × 16
channel servo driver shields (32 channels total; assign separate I2C addresses).
# TFT Emotion & Status Display (2.0" ST7789V SPI, 240×320): Shows facial emotions, active
actions, charging indicators, and low-battery warnings.
# Manual Wi-Fi Control (v1.0): Commands sent from a phone or browser to the ESP32 for
interactive play and routine check-ins.
# Regulated Power Architecture: Dual 11.1V 3S battery packs (balance-charged via IMAX B3)
feeding a regulated 5V–6V servo rail through a SmartElex 5V 5A buck converter module.
1. Mechanical: 3D-print the hexapod body, brackets, and leg parts using eSUN PLA-LW Black
filament, then clean and test-fit servo horn clearances. Center/zero all ACEBOTT MG90 servos at
90° before mounting horns and attaching the 6 legs (18 active servos, 3 joints per leg) with the 33
in-1 screwdriver set.
2. Electronics: Mount the SmartElex ESP32-WROOM-32D-N4, both 16-Channel Servo Driver Module
Shields (32 PWM channels total), the 5V 5A Buck Converter Module, and the 2.0-inch ST7789V
SPI TFT display inside/on the body away from moving joints. Solder wire harnesses using the
Noel 60W soldering iron, 60/40 rosin-core solder, and Wembley flux paste. Secure the 11.1V 3S
LiPo/Li-Ion battery pack in the bay (balance-charged via IMAX B3).
3. Firmware: Install Arduino IDE (or PlatformIO) and required libraries for ESP32, I2C PWM servo
control, and the ST7789V TFT display. Connect the ESP32 via the USB Type-A to Type-C cable,
upload the Wi-Fi hexapod control firmware, and test neutral pose, walking, turning, dance presets,
and TFT emotion updates

<img width="1455" height="1081" alt="Hexapod Robot V1 2 Technical Sketch" src="https://github.com/user-attachments/assets/81b877dc-9f9c-46d5-9c6d-730148f89b70" />
 my journey for this project 

Hexapod Pet — 5-Day Build & Planning Journal
Day 1 — Finding the Platform (Hack Club & Fabricate)
I have always loved hexapod robots, but building just another ordinary walking bot didn't feel ambitious enough. I wanted a platform where real hardware fabrication, electronics, and honest documentation actually mattered. Exploring Hack Club and Fabricate made it clear that instead of simply snapping parts together, I could build and document a proper companion concept.

Day 2 — Project Research & Concept Selection
Once the platform was locked in, I did deep research on Hexapod Pet: six legs, 18-DOF motion (MG90 servos), a lightweight eSUN PLA-LW Black 3D-printed chassis, and dual PCA9685 servo driver shields (0x40 and 0x41). The goal was to make it more than a novelty walker for children and elderly users—something that could genuinely support daily routines and companionship.

Day 3 — Modifications & Feature Upgrades
I upgraded the baseline robot design with my own practical additions:

ESP32 Web Dashboard: Control movement, moods, and routines straight from a phone or browser.

Alarm & Task Routine System: Display the next task and time on the TFT for 10s with a 5s buzzer alert at scheduled times, then sound the buzzer again at timeout and advance to the next task.

Hardware Additions: Integrated 2× High Current Active Alarm Buzzer Driver Modules (GPIO 25 and GPIO 26) into the logic and power rail plan.

Future Roadmap: Scoped a camera module (for live view) and a GPS tracker (for location awareness) for upcoming revisions.

Day 4 — BOM Finalization & Sourcing
I put together and verified a clean Bill of Materials covering electronics, power rails, tools, and 3D-printing filament. With the buzzer modules added, the estimated BOM came to ₹18,299, alongside notes on power rail safety and buck-converter distribution.

Day 5 — Diagrams, Code & Submission Finalization
On the final day, I pulled the whole package together:

Power/Wiring Diagram & Schematic: Aligned dual buzzers and pinouts across both visuals.

Firmware & Docs: Prepared the complete ESP32 code, PDF documentation, and GitHub open-source licensing layout for code, hardware, and docs.

Submission Check: Completed the abstract, journal, links, and visual checks to finalize the repo for Fabricate.


<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/a2b49884-07fc-48e8-b34a-7cae26ce7604" />



