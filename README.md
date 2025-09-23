 <h2 align="center"> # Extending a Microwatt with a 4-TAP Acceleration</h1>

# Extending a Microwatt with a 4-TAP Acceleration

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


# DSP Tasks Offloaded from the CPU:

The FIR accelerator takes over repetitive math-heavy work that would otherwise slow down Microwatt. Instead of the CPU looping through hundreds of multiplications and additions, the accelerator filters directly in hardware. This is especially useful for:

•	Noise reduction: Cleaning up raw sensor signals (like accelerometer, gyroscope, or ECG data) by smoothing out high-frequency noise. For example, a noisy sine wave comes out much cleaner after passing through the FIR.

•	Moving average smoothing: Averaging the last few readings to reduce random spikes. This is common in IoT sensors, such as temperature or pressure monitors, where data can fluctuate a lot.

•	Feature extraction for AI/ML: Preparing signals (like audio or vibration data) by isolating certain frequency bands. This gives Microwatt or higher-level ML models easier, cleaner data to work with.


## Why it matters:
On its own, Microwatt would need to run thousands of operations to filter even a small batch of data. For example, filtering 256 samples with a 4-tap FIR requires nearly 1,800 multiplications and additions in software. With the FIR accelerator, that same job is handled in hardware, giving about a 4–5× speedup while leaving the CPU free to handle higher-level logic.


<img src="https://raw.githubusercontent.com/Yash081201/Chipfoundry_YAU/main/20.07.21_80199935.jpg" width="256">


# Proven Metrics to be Delivered

## 1. **Functional Correctness:**

   - We will design the FIR accelerator to generate the correct impulse response, so that the outputs directly match the four programmed coefficients. This is the most basic but important check of filter correctness.


   - With constant input values, we will ensure the output stabilizes at the input value multiplied by the sum of coefficients. This confirms that the DC gain is correct and that the filter is stable under steady inputs.
Performance


   - We will implement an iterative single-MAC design, where each tap is processed in sequence. This approach allows each sample to be processed within ~4–6 cycles, which is efficient enough for our scope while keeping the design area small.


   - By comparing results against a software FIR loop running on Microwatt, we expect to demonstrate at least a 3–4× speedup for a block of 256 samples. This proves that hardware acceleration brings real benefits even for a simple DSP task.
Resource Utilization


   - Based on synthesis with SKY130 standard cells, we expect the FIR accelerator to fit within ~3.5k–5k standard cells, which is very small compared to the 15 mm² user project area of OpenFrame.


   - The design will be synthesized to operate reliably at 25–40 MHz, which is a practical range for FPGA simulation and chip implementation. This shows that our design is both area-efficient and timing-friendly.
Accuracy


   - We will use the Q1.15 fixed-point format (1 sign bit + 15 fractional bits), which balances precision and hardware cost. This gives us 16-bit signed fractional values, commonly used in DSP.


   - Outputs will be verified against Python golden models (e.g., NumPy-based FIR filtering), with an expected error margin no greater than ±1–2 LSB. This ensures correctness despite fixed-point rounding.


   - To handle overflow, we will implement saturation logic so that values clamp at maximum/minimum rather than wrapping around. This is important for stability in practical use.
Verification Coverage


   - We will create Verilog testbenches to exercise the design with impulse, DC, and sine/noisy waveforms. This covers the most important real-world cases for a small FIR filter.


   - We will also validate all register paths and control signals (START, BUSY, DONE, RESET) in simulation, to show that the accelerator integrates cleanly with the Microwatt system.


   - Our aim is not exhaustive coverage like in an industry project, but a clear demonstration that the design works for representative test cases and passes functional checks.

## 2. **FUTURE SCOPE:**

   - Scaling the FIR design – Extend from 4 taps to 8 or 16 taps for sharper filtering and improved performance in real-world DSP tasks such as audio or sensor data processing.

   - Adding an RMS Core – Integrate a Root Mean Square (RMS) accelerator to measure signal energy, complementing the FIR filter and enabling more advanced DSP applications like vibration analysis or health monitoring.


<p>&nbsp;</p> <!-- blank space -->


 
<h2 align="center">Team_YAU</h1>

1. Kodanda Rama Yaswanth Kumar Ramadugu (kodandaramayaswanthkumar1@gmail.com)

2. Aditya Bhaskaran (adityabhaskaran29@gmail.com)

3. Uday Teja Bandaru (udayteja1502@gmail.com)  


 
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->

 <h2 align="center">THE END OF PROPOSAL</h1>







<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->
<p>&nbsp;</p> <!-- blank space -->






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
