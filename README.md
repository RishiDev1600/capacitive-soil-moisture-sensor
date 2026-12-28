Capacitive Soil Moisture Sensor

Project Overview

Designed and developed a capacitive soil moisture sensor using a custom BJT-based oscillator and an STM32 microcontroller. The sensor uses two copper-foil electrodes to detect changes in soil moisture through variations in electrical capacitance.

The probe is connected to the oscillator's timing network. As soil moisture increases, the effective capacitance changes, causing the oscillator frequency to decrease. The STM32 NUCLEO-F401RE measures the output frequency to track changes in soil moisture.

Key Results
Built and tested the oscillator circuit on a breadboard.
Tested five soil moisture conditions with three trials per condition.
Measured an average frequency decrease of 1.42 kHz (2.79%) from dry to wet conditions.
Designed a custom 2-layer PCB in KiCad based on the breadboard circuit.

Tools and Components
Hardware: STM32 NUCLEO-F401RE, 2N2222 NPN transistors, 2N3906 PNP transistor, resistors, capacitors, and copper-foil electrodes.
Software: STM32CubeIDE, KiCad.

Documentation
Firmware: STM32 source code for oscillator frequency measurement.
Breadboard Testing: Experimental results, circuit calculations, and testing documentation.
PCB Design: KiCad schematic, PCB layout, and manufacturing files.
See the folders in this repository for the source code and full project documentation.

