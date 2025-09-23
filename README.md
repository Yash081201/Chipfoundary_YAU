# EXTENDING A MICROWATT WITH A 4-TAP DSP ACCELERATOR

## Introduction:

Microwatt is an open-source 64-bit POWER ISA core designed as a reference implementation of the POWER architecture.
Digital signal processing (DSP) is fundamental in IoT, robotics, and edge devices, where tasks such as noise filtering and feature extraction are often performed inefficiently in software. To address this, our project integrates a 4-tap FIR (Finite Impulse Response) filter accelerator into the Microwatt SoC. The FIR block functions as a hardware co-processor, offloading DSP tasks from the CPU to specialized hardware.

## Aim:
The aim of this project is to design, verify, and integrate a Wishbone-attached 4-tap FIR filter block with Microwatt. Specifically, the project will:

•	Implement a 4-tap FIR filter with Q1.15 fixed-point arithmetic.

•	Expose programmable coefficients and simple control/status registers to the CPU.

•	Verify functionality with impulse response and DC gain tests.

•	Demonstrate filtered outputs for simple test vectors (e.g., noisy sine input).

•	Deliver reproducible RTL, testbenches, documentation, and OpenLane synthesis results.


## DSP Tasks Offloaded from the CPU:

The FIR accelerator takes over repetitive math-heavy work that would otherwise slow down Microwatt. Instead of the CPU looping through hundreds of multiplications and additions, the accelerator filters directly in hardware. This is especially useful for:

•	Noise reduction: Cleaning up raw sensor signals (like accelerometer, gyroscope, or ECG data) by smoothing out high-frequency noise. For example, a noisy sine wave comes out much cleaner after passing through the FIR.

•	Moving average smoothing: Averaging the last few readings to reduce random spikes. This is common in IoT sensors, such as temperature or pressure monitors, where data can fluctuate a lot.

•	Feature extraction for AI/ML: Preparing signals (like audio or vibration data) by isolating certain frequency bands. This gives Microwatt or higher-level ML models easier, cleaner data to work with.


## Why it matters:
On its own, Microwatt would need to run thousands of operations to filter even a small batch of data. For example, filtering 256 samples with a 4-tap FIR requires nearly 1,800 multiplications and additions in software. With the FIR accelerator, that same job is handled in hardware, giving about a 4–5× speedup while leaving the CPU free to handle higher-level logic.


<img src="https://raw.githubusercontent.com/Yash081201/Chipfoundry_YAU/main/20.07.21_80199935.jpg" width="450">










# OpenFrame Overview

The OpenFrame Project provides an empty harness chip that differs significantly from the Caravel and Caravan designs. Unlike Caravel and Caravan, which include integrated SoCs and additional features, OpenFrame offers only the essential padframe, providing users with a clean slate for their custom designs.

<img width="256" alt="Screenshot 2024-06-24 at 12 53 39 PM" src="https://github.com/efabless/openframe_timer_example/assets/67271180/ff58b58b-b9c8-4d5e-b9bc-bf344355fa80">

## Key Characteristics of OpenFrame

1. **Minimalist Design:** 
   - No integrated SoC or additional circuitry.
   - Only includes the padframe, a power-on-reset circuit, and a digital ROM containing the 32-bit project ID.

2. **Padframe Compatibility:**
   - The padframe design and pin placements match those of the Caravel and Caravan chips, ensuring compatibility and ease of transition between designs.
   - Pin types are identical, with power and ground pins positioned similarly and the same power domains available.

3. **Flexibility:**
   - Provides full access to all GPIO controls.
   - Maximizes the user project area, allowing for greater customization and integration of alternative SoCs or user-specific projects at the same hierarchy level.

4. **Simplified I/O:**
   - Pins that previously connected to CPU functions (e.g., flash controller interface, SPI interface, UART) are now repurposed as general-purpose I/O, offering flexibility for various applications.

The OpenFrame harness is ideal for those looking to implement custom SoCs or integrate user projects without the constraints of an existing SoC.

## Features

1. 44 configurable GPIOs.
2. User area of approximately 15mm².
3. Supports digital, analog, or mixed-signal designs.

# openframe_timer_example

This example implements a simple timer and connects it to the GPIOs.

## Installation and Setup

First, clone the repository:

```bash
git clone https://github.com/efabless/openframe_timer_example.git
cd openframe_timer_example
```

Then, download all dependencies:

```bash
make setup
```

## Hardening the Design

In this example, we will harden the timer. You will need to harden your own design similarly.

```bash
make user_proj_timer
```

Once you have hardened your design, integrate it into the OpenFrame wrapper:

```bash
make openframe_project_wrapper
```

## Important Notes

1. **Connecting to Power:**
   - Ensure your design is connected to power using the power pins on the wrapper.
   - Use the `vccd1_connection` and `vssd1_connection` macros, which contain the necessary vias and nets for power connections.

2. **Flattening the Design:**
   - If you plan to flatten your design within the `openframe_project_wrapper`, do not buffer the analog pins using standard cells.

3. **Running Custom Steps:**
   - Execute the custom step in OpenLane that copies the power pins from the template DEF. If this step is skipped, the precheck will fail, and your design will not be powered.
