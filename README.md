# Digital-Storage-Oscilloscope-LPC1768
ARM Cortex-M3 based Digital Storage Oscilloscope using NXP LPC1768, featuring 12-bit ADC signal acquisition, LCD interfacing, UART communication, and real-time waveform visualization using Python.
# Digital Storage Oscilloscope Using ARM LPC1768

## Project Overview

An embedded systems mini-project focused on the design and implementation of a low-frequency Digital Storage Oscilloscope (DSO) using the NXP LPC1768 ARM Cortex-M3 microcontroller.

The system acquires analog signals, converts them into digital samples, stores the captured data, displays voltage parameters on an LCD, and transfers samples to a computer for waveform visualization using Python.

## Objectives

- Acquire analog signals using the 12-bit ADC.
- Store captured samples in microcontroller memory.
- Implement trigger-based waveform acquisition.
- Display measured parameters using a 16x2 LCD.
- Transfer captured data through UART communication.
- Reconstruct and visualize waveforms using Python.

## Hardware Components

- mbed NXP LPC1768 microcontroller
- ARM Cortex-M3 processor
- 16x2 LCD display
- Signal conditioning circuit
- Function generator
- Breadboard and connecting wires
- Trigger switch

## Software and Technologies

- Embedded C
- Keil uVision
- Python
- Jupyter Notebook
- NumPy
- Matplotlib
- PySerial
- UART Serial Communication

## System Architecture

Analog Input
→ Signal Conditioning
→ LPC1768 ADC
→ Sample Storage
→ UART Communication
→ Python Waveform Visualization

## Block Diagram

![System Block Diagram](block-diagram.png)

## Working Principle

1. The analog input signal is conditioned before being applied to the microcontroller.
2. The 12-bit ADC converts the analog signal into digital values.
3. Captured samples are stored in a memory buffer.
4. Voltage parameters are calculated and displayed on the LCD.
5. The captured samples are transferred to a computer through serial communication.
6. Python processes the received samples and reconstructs the waveform.

## ADC Configuration

- ADC Resolution: 12-bit
- ADC Channel: AD0.0
- Input Pin: P0.23
- Reference Voltage: 3.3 V

Voltage conversion:

Voltage = (ADC Value x 3.3) / 4095

Peak-to-peak voltage:

Vpp = Vmax - Vmin

## Hardware Implementation

![Hardware Setup](hardware-setup.png)

## Experimental Results

| Parameter | Reported Value |
|---|---|
| Microcontroller | LPC1768 |
| ADC Resolution | 12-bit |
| Captured Samples | 1000 |
| UART Baud Rate | 115200 |
| LCD Peak-to-Peak Voltage | 1.845 V |
| Python Peak-to-Peak Voltage | 1.841 V |
| LCD Frequency Reading | 62.7 Hz |
| Waveform Visualization | Python / Matplotlib |

## Experimental Waveform

![Waveform Output](waveform-output.png)

## Limitations

- Designed for low-frequency signal acquisition.
- Noise and sharp spikes were observed during testing.
- Sampling interval accuracy was not independently verified.
- Not intended to replace a commercial oscilloscope.

## Skills and Concepts

- ARM Cortex-M3 architecture
- Embedded systems development
- ADC interfacing
- GPIO and LCD interfacing
- Timer and interrupt concepts
- Serial communication
- Digital signal acquisition
- Python data visualization
- Hardware debugging

## Future Scope

- Improved signal conditioning and noise reduction
- Adjustable voltage and time scales
- Improved trigger accuracy
- Multi-channel signal acquisition
- Graphical user interface for waveform analysis
- Improved frequency measurement

## Project Documentation

[View Project Report](project-report.pdf)

[View Project Presentation](DSO_LPC1768_Presentation.pptx)

## Source Code Availability

This repository currently contains project documentation,
hardware photographs and experimental results.
The complete firmware and Python source files are
not currently included.

## References

- NXP LPC176x/5x User Manual (UM10360)
- NXP LPC1768 Microcontroller Datasheet
- ARM Cortex-M3 Technical Reference Manual
- Mbed LPC1768 Platform Documentation

## Acknowledgements

This project was developed collaboratively as part of
the Microprocessor Laboratory mini-project at the
Department of Electronics and Communication Engineering,
Manipal Institute of Technology, Manipal.
