# 9.-Design-and-Implementation-of-Astable-Multivibrator

**Name:** Sivacharan S  |  **Register No.:** 212225060267  |  **Course:** 19EC537 – Analog Integrated Circuits

## AIM
To design a square wave generator circuit using an astable and a monostable multivibrator with the NE555 timer IC.

## APPARATUS REQUIRED
| S.No | Name of the Apparatus | Range | Quantity |
|---|---|---|---|
| 1 | Function Generator | 3 MHz | 1 |
| 2 | DSO | 30 MHz | 1 |
| 3 | Dual RPS | (0–30) V | 1 |
| 4 | IC 555 timer | NE555 | 1 |
| 5 | Bread Board | – | 1 |
| 6 | Resistors | 10K, 100K | 2 |
| 7 | Capacitor | 0.01µF, 0.1µF | Each 2 |
| 8 | Diode | 1N4007 | 2 |
| 9 | Connecting wires and probes | As required | – |

## THEORY – ASTABLE MULTIVIBRATOR
When the supply VCC is connected, the external timing capacitor C charges towards VCC with a time constant (RA + RB) C. During this time pin 3 is high (≈ VCC), as Reset R = 0 and Set S = 1, and this combination makes Q̄ = 0, which unclamps the timing capacitor C.

When the capacitor voltage equals 2/3 VCC, the upper comparator triggers the control flip-flop so that Q = 1. This turns transistor Q1 ON and the capacitor C starts discharging towards ground through RB and Q1 with a time constant RB C. Current also flows into Q1 through RA. Resistors RA and RB must be large enough to limit this current and prevent damage to the discharge transistor Q1. The minimum value of RA is approximately VCC / 0.2, where 0.2 A is the maximum current through the ON transistor Q1.

During the discharge of C, when it reaches VCC/3, the lower comparator is triggered, S = 1 and R = 0, which turns Q = 0. Now Q̄ = 1 unclamps the timing capacitor again. The capacitor C is thus periodically charged and discharged between 2/3 VCC and 1/3 VCC. The time for which the output remains HIGH is the time for the capacitor to charge from 1/3 VCC to 2/3 VCC.

The capacitor voltage for a low-pass RC circuit subjected to a step input of VCC volts is VC = VCC [1 − exp(−t/RC)].
Total time period T = 0.69 (RA + 2RB) C, so f = 1/T = 1.44 / ((RA + 2RB) C).

## DESIGN – ASTABLE MULTIVIBRATOR
Design an astable multivibrator for an operating frequency of 1 kHz and a duty cycle of 25% using the 555 timer IC.
Given f = 1000 Hz and duty cycle = 25%.
D = TLow / T = RB / (RA + 2RB) × 100, so 100 RB = 25 (RA + 2RB), i.e. 50 RB − 25 RA = 0  (1)
Given f = 1 kHz, T = 1/f = 1 ms.
T = THigh + TLow = 0.69 (RA + 2RB) C = 1 × 10⁻³. Let C = 0.1 µF.
0.69 RA + 1.38 RB = 1 × 10⁻³ / (0.1 × 10⁻⁶) = 10⁴  (2)
Solving (1) and (2): RA = 7.2 kΩ, RB = 3.6 kΩ.

## PROCEDURE
1. Calculate the values of R and C using the design procedure.
2. Connect the circuit as shown in the circuit diagram.
3. Apply negative triggering pulses at pin 2 at a frequency of 1 kHz.
4. Observe the output waveform and measure the pulse duration.
5. Theoretically calculate the pulse duration as T = 1.1 RA C.

---

# LAB RECORD PAGES

## AIM AND APPARATUS
![Aim and apparatus](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-01.jpg)

## MONOSTABLE MULTIVIBRATOR – PIN DIAGRAM AND CIRCUIT DIAGRAM
![Pin diagram and monostable circuit diagram](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-02.jpg)

## MONOSTABLE MULTIVIBRATOR – TABULATION, MODEL GRAPH AND GRAPH
![Tabulation and model graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-03.jpg)

![Graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-04.jpg)

## ASTABLE MULTIVIBRATOR – CIRCUIT DIAGRAM AND TABULATION
![Astable circuit diagram and tabulation](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-05.jpg)

## ASTABLE MULTIVIBRATOR – MODEL GRAPH
![Astable model graph](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-06.jpg)

## RESULT
![Result](https://raw.githubusercontent.com/SIVACHARAN-S-212225060267/AIC-LR---EXP-09/main/page-07.jpg)

Thus the astable and monostable multivibrators were designed and tested using the 555 timer IC.
