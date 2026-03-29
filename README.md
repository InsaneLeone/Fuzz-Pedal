# Discrete Fuzz Pedal (Two-Stage BJT Design)
<img width="785" height="918" alt="image" src="https://github.com/user-attachments/assets/669a3326-a146-47b7-b9ba-a963ad3e6ce9" /> <img width="790" height="914" alt="image" src="https://github.com/user-attachments/assets/093722cb-8ebe-4d39-9236-619ac7f3c0bc" />
<img width="1293" height="837" alt="image" src="https://github.com/user-attachments/assets/829975cc-fa3e-4894-a98c-4721d6c22958" />


## Overview
This project implements a discrete transistor-based fuzz pedal using a two-stage amplification topology. The design is inspired by classic analog fuzz circuits and focuses on signal clipping, harmonic generation, and dynamic response using simple BJT stages.

The circuit operates from a 9V supply and uses NPN transistors (2SC1815) to amplify and distort the guitar signal.

---

## Circuit Description

### Input Stage
- **C1 (2.2 µF)**  
  AC coupling capacitor that blocks DC from the guitar and passes the audio signal into the circuit.

- **C4 (220 pF)**  
  High-frequency filter used to reduce unwanted noise and tame excessive high-frequency content.

- **Q1 (2SC1815)**  
  First gain stage in a common-emitter configuration.  
  - Provides initial amplification of the guitar signal  
  - Begins shaping the waveform for distortion  

- **R1 (33k)**  
  Biasing resistor that sets the base voltage of Q1.

---

### Interstage Feedback Network
- **R4 (120k) + R5 (2k)**  
  Feedback network from the second stage back to the first stage.  
  - Controls overall gain and stability  
  - Influences the fuzz character and sustain  

---

### Second Gain Stage
- **Q2 (2SC1815)**  
  Second amplification stage.  
  - Drives the signal into heavier clipping  
  - Responsible for the majority of the fuzz effect  

- **R3 (4.7k)**  
  Collector resistor for Q2, setting gain and output voltage swing.

---

### Fuzz Control
- **RV2 (1k potentiometer)**  
  Adjusts emitter degeneration of Q2.  
  - Lower resistance increases gain and produces more fuzz  
  - Higher resistance reduces gain for a cleaner tone  

- **C3 (22 µF)**  
  Bypass capacitor across RV2.  
  - Increases AC gain  
  - Enhances low-frequency response and saturation  

---

### Output Stage
- **R2 (330Ω)**  
  Limits current and helps stabilize the output stage.

- **C2 (10 nF)**  
  AC coupling capacitor for the output signal.  
  - Blocks DC  
  - Contributes to high-frequency shaping  

- **RV1 (500k potentiometer)**  
  Output volume control.

- **TP2 (Output Test Point)**  
  Provides a convenient location for signal probing or output wiring.

---

### Power Supply and Clipping Network
- **R6, R7 (330Ω)**  
  Current-limiting resistors for the clipping diodes.

- **D1, D2**  
  Clipping diodes to ground.  
  - Introduce nonlinear distortion  
  - Create the characteristic fuzz waveform  

---

## Biasing

The circuit is biased for proper transistor operation:

- Q1 Collector ≈ 1.5V  
- Q2 Collector ≈ 4.5V  

This provides:
- Adequate headroom  
- Controlled clipping behavior  
- Stable operation across input signal levels  

---

## PCB Design Notes

- The PCB uses all through-hole components, making it easy to assemble and modify.

- Additional power and ground vias are included:
  - Useful for diagnostics and probing  
  - Improve grounding and current return paths  

- The board is implemented as a 4-layer PCB:
  - Dedicated power and ground planes  
  - Reduced noise and interference  
  - Improved signal integrity  

---

## Summary

This fuzz pedal design combines a simple discrete analog topology with adjustable gain and output control, along with diode-based clipping for classic fuzz behavior. The design is supported by a robust PCB layout to ensure low noise and reliable performance.
