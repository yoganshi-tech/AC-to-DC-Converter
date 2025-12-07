
AC to DC Converter – KiCad Project

This repository contains the complete design files for a 12V AC to DC Converter created using KiCad.
The project includes the schematic, PCB layout, and 3D visualization of the board.

📘 Project Overview

This circuit converts 12V AC to DC voltage using:

Full-wave bridge rectifier (4× 1N4007 diodes)

Smoothing capacitor (1000µF)

LED indicator with resistors

Terminal blocks for AC input and DC output

It is a basic, beginner-friendly AC to DC conversion module suitable for:

Power supply projects

DIY electronics

Learning KiCad PCB design

📐 Schematic Description

The schematic consists of:

🔹 AC Input

J1 – 2-pin screw terminal for AC input.

🔹 Full-Wave Bridge Rectifier

D1, D2, D3, D4 – 1N4007 diodes arranged as a rectifier.

🔹 Filtering Stage

C1 – 1000µF capacitor for smoothing DC ripple.

🔹 LED Indicator

R1 – 10kΩ bias resistor

R2 – 2.2kΩ LED current-limiting resistor

D5 – LED to show DC power output

🔹 Output

J2 – DC output terminal block

🖥 PCB Layout Description

The PCB is a compact single-layer board designed with KiCad PCB Editor:

Diodes placed centrally in a bridge shape

Big capacitor near the output terminal

LED and resistors on the right side

Input and output connectors clearly labeled

Routing with proper trace widths

Four mounting holes

Silkscreen text: “AC to DC Converter”, “AC in”, “DC out”

🎨 3D Visualization

The 3D viewer shows:

Green PCB

Black 1N4007 diodes

Blue electrolytic capacitor

Red LED

Yellow pads and mounting holes

Clean silkscreen and component markings

📦 Contents of This Repository
/Schematic
/PCB
/3D_View
project_name.kicad_sch
project_name.kicad_pcb
README.md

⚡ How It Works

AC voltage enters through J1.

Four diodes rectify AC into pulsating DC.

The capacitor filters the ripple to produce smooth DC.

LED indicates that the DC output is available.

Output is available at J2.

🛠 Tools Used

KiCad (v6 / v7 / v8)

3D Viewer inside KiCad

Standard through-hole components
