# Rail-to-Rail Input/Output CMOS Op Amp for a Low-Voltage Audio Driver (180 nm)

🗃️ Constant-g<sub>m</sub> two-stage RRIO op amp | Cadence Virtuoso, Spectre, SCL 180 nm CMOS<br>
📌 Analog Devices (ADI) – IIT Gandhinagar Mentorship Program | Prof. Tarun Kumar Agrawal (IIT Gandhinagar) and Staff Analog Design Engineer Aviral Singhal (ADI)<br>
🗓️ Oct '26 – Nov '26<br>
📄 [Detailed report (PDF)](docs/Detailed_Report.pdf) for the complete design write-up

A two-stage **rail-to-rail input/output CMOS operational amplifier** in SCL 180 nm CMOS at a 1.8 V supply, designed as the driver of a battery-powered audio system. It uses complementary differential pairs, constant-g<sub>m</sub> current control, a folded-cascode summing stage and a feed-forward class-AB output stage with cascoded Miller compensation. Developed for EE 651 CMOS Analog IC Design at IIT Gandhinagar under the ADI mentorship program.

## Reading Guide

- **This README** summarises the design. It gives the specifications and the reason behind each, the role of every block in brief, the final device sizes and bias voltages, all simulated results, and the changes made between the first and the final design.
- **The [detailed report](docs/Detailed_Report.pdf)** gives what this README only states. It derives the design equations (overlap condition, constant-g<sub>m</sub> mirror ratio, switch-voltage rules, translinear loop, pole and zero locations), explains the trade-off behind every sizing choice, and compares each design attempt in full.

**Sources.** The overall topology is that of Hogervorst et al. [1, Fig. 3], and the technique used in each block is credited where it appears. Our work is the adaptation of this topology to a 1.8 V supply and a 2 kΩ, 50–100 pF load. This covers the choice of specifications, the g<sub>m</sub>/I<sub>D</sub> sizing of every device, the derivation of the constant-g<sub>m</sub> mirror ratio from simulated device data, the placement of the current-switch voltages, and all simulations. All figures are our own drawings and Spectre results.

## Highlights

- Designed a two-stage **rail-to-rail input/output CMOS op amp** in SCL 180 nm CMOS at a 1.8 V supply, using complementary differential pairs, constant-g<sub>m</sub> current control, a folded-cascode summing stage and a feed-forward class-AB output stage.
- Applied the **g<sub>m</sub>/I<sub>D</sub> methodology** [8] for transistor sizing and derived a **1:2.1 current-mirror ratio** from simulated device characteristics, keeping the input transconductance constant within **10 %** across the 0.05–1.75 V input range.
- Achieved **79.3 dB** DC gain, **83.4°** phase margin, **7.98 MHz** unity-gain frequency and **0.0048 %** THD, with buffer error below 0.184 mV and 539 µA supply current while driving a 2 kΩ load with 50 pF to 100 pF capacitance.

## Specifications

The amplifier is evaluated as a unity-gain buffer, with its output tied to its inverting input. The input range, output swing and load are given. Every other target is derived from the audio application or taken from IEEE papers with the same topology and key specification.

| Parameter | Target | Basis |
|---|---|---|
| Supply voltage | 1.8 V | Given |
| ICMR and output swing | 0.05 V to 1.75 V | Given (key specification) |
| Load | R<sub>L</sub> = 2 kΩ to V<sub>DD</sub>/2, C<sub>L</sub> = 50 pF to 100 pF | Given |
| Buffer error \|V<sub>out</sub> − V<sub>in</sub>\| | ≤ 1 mV | Offset of a trimmed CMOS op amp [9] |
| Buffer gain flatness | ≤ 0.05 dB up to 500 kHz | Our choice, for the audio band (20 kHz) with margin |
| Unity-gain frequency | ≥ 5 MHz | Set by the flatness target; 6.4 MHz in [1, Table 1] |
| Phase margin | ≥ 60° | 65° in [2, Table 1], 66° in [6, Table 3] |
| DC open-loop gain | ≥ 70 dB | 73 dB at 1 kΩ and 100 pF [7, Table 1], 74 dB at 1 kΩ [6, Table 3]; 85–90 dB only at 10 kΩ [1], [3] |
| G<sub>m</sub> variation over the input range | ≤ 15 % | 6.5 % to 15 % for constant-g<sub>m</sub> stages [4, Table V] |
| Slew rate | ≥ 0.6 V/µs | [6, Table 3] |
| THD, 1 kHz, full swing | ≤ 0.1 % | About 0.05 % in [3, Fig. 16] |
| CMRR | ≥ 70 dB | [6, Table 3] |
| Supply current | ≤ 650 µA | [2, Table 1] |

The constraints serve the following purposes.

- **Buffer error.** Measures the input range directly. While the input stage works and the gain is high, the output follows the input; the ICMR is the range over which the error stays within 1 mV, the offset a trimmed op amp would typically still show.
- **Gain flatness and unity-gain frequency.** With one dominant pole the buffer gain is 1/√(1 + (f/f<sub>u</sub>)<sup>2</sup>), so staying within 0.05 dB at 500 kHz needs f<sub>u</sub> ≥ 500 kHz/0.108 ≈ 4.65 MHz.
- **Phase margin.** Keeps the buffer, the worst case for stability since its feedback factor is one, free of ringing and peaking for every load capacitance.
- **DC gain.** Sets how closely the output follows the input; in a buffer the error changes by about 1/A<sub>OL</sub> of the change in input. The output-stage gain is about g<sub>m,out</sub>R<sub>L</sub>, so a 2 kΩ load caps the achievable gain.
- **G<sub>m</sub> variation.** f<sub>u</sub> and the gain are proportional to G<sub>m</sub>. A large variation over the input range changes them within each cycle of a large audio signal, which reduces the phase margin and distorts the output.
- **Slew rate.** A full-swing 20 kHz sine needs 2π × 20 kHz × 0.85 V ≈ 0.11 V/µs; 0.6 V/µs leaves margin.
- **Supply current.** Limits the battery drain.

## Architecture

Our schematic of the op amp, designed based on  the topology of Hogervorst et al. [1, Fig. 3].

<img src="images/schematic.png" alt="Complete schematic" width="760">

Our Virtuoso schematic with device sizes.

<img src="images/virtuoso_schematic.png" alt="Virtuoso schematic" width="760">

### Rail-to-rail input stage

An NMOS pair (M3, M2, tail M0) and a PMOS pair (M22, M21, tail M23) are placed in parallel, the standard rail-to-rail input of [1]–[3]. Near ground only the PMOS pair conducts, near V<sub>DD</sub> only the NMOS pair, and both conduct in the overlap region in the middle. Both pairs operate together only if V<sub>DD</sub> ≥ V<sub>GS,n</sub> + V<sub>SG,p</sub> + V<sub>DS,sat,n</sub> + V<sub>SD,sat,p</sub> [6, Sec. 2.1]. At 1.8 V this margin is small, so it sets the g<sub>m</sub>/I<sub>D</sub> of the input and tail devices.

- Input pairs at g<sub>m</sub>/I<sub>D</sub> = 15 with L = 1 µm and 10 µA per device, which gives G<sub>m</sub> ≈ 300 µS. Identical g<sub>m</sub>/I<sub>D</sub> and current for both pairs make g<sub>m,n</sub> = g<sub>m,p</sub> without further sizing adjustment. The 1 µm length improves matching, since input-referred offset is dominated by threshold mismatch, which scales inversely with √(WL).
- Tail sources sized for V<sub>DS,sat</sub> = 0.1 V at L = 2 µm (g<sub>m</sub>/I<sub>D</sub> = 10.8), each carrying 20 µA.

### Constant-g<sub>m</sub> control

Without control, G<sub>m</sub> in the overlap region is twice its value near the rails [1], [2]. The current-switch technique of [1], [4] is used. Current switches (M30, M17) divert the tail current of the pair that is turning off into current mirrors (M29:M28, M16:M15), which feed it to the other pair.

- **Mirror ratio.** The conventional 1:3 ratio of [1], [4, Sec. II.D] assumes the square law, and weak inversion would need 1:1 [4, Sec. II.C]. At g<sub>m</sub>/I<sub>D</sub> = 15 the devices lie between these limits, so we derived the ratio from the simulated g<sub>m</sub> against I<sub>D</sub> of each input device, requiring g<sub>m</sub>(10(1 + k) µA) = 2g<sub>0</sub>, where g<sub>0</sub> is the transconductance of one input device at 10 µA. This gave k<sub>n</sub> = 2.07 and k<sub>p</sub> = 2.13, and **k = 2.1** is used for both mirrors.
- **Switches.** Each switch is as wide as the two devices of its pair together, so the handover happens at the switch gate voltage and both switches never conduct at once.
- **Switch voltages.** With both switches disabled, the input was swept to find the lowest input at which the NMOS pair carries 95 % of its tail current and the highest input at which the PMOS pair still does. v<sub>b5</sub> = 0.817 V and v<sub>b3</sub> = 1.129 V were placed inside this overlap so that each handover completes while its tail is still saturated.

### Folded-cascode summing stage

The drains of each input pair fold into the branch near the opposite rail, so the input devices stay saturated over the full input range, which a telescopic cascode cannot provide. The floating current source of [1], [5] keeps the output quiescent current constant over the input range [5, Sec. II.B]; here I<sub>F</sub> = 35 µA. The cascodes use L = 0.5 µm to raise the first-stage output resistance, R<sub>out1</sub> ≈ (g<sub>m9</sub>r<sub>o9</sub>r<sub>o6</sub>) ∥ (g<sub>m11</sub>r<sub>o11</sub>r<sub>o10</sub>), and hence the first-stage gain A<sub>1</sub> = G<sub>m</sub>R<sub>out1</sub>.

### Feed-forward class-AB output stage

Common-source output devices M13 (PMOS) and M14 (NMOS) let the output reach within 50 mV of either rail, whereas a source follower loses one gate-source voltage at each rail [1], [6]. At V<sub>out</sub> = 0.05 V the output must sink (0.9 − 0.05)/2000 = 0.425 mA from the load.

The class-AB control of [1], [5], [6] is used. The control devices M27 and M25 are biased by the translinear loop V<sub>SG13</sub> + V<sub>SG27</sub> = V<sub>SG31</sub> + V<sub>SG32</sub> [5, Eqs. (11)–(13)]. With M27 identical to M32 this gives V<sub>SG13</sub> = V<sub>SG31</sub>, so the quiescent current is set by a width ratio, I<sub>q</sub> = I<sub>B</sub> W<sub>13</sub>/W<sub>31</sub> [5, Eq. (13)], with no additional feedback loop, and a minimum current is kept in the idle device to avoid crossover distortion. Drain-induced barrier lowering raises the output current by about 1.2 times, so we adjusted the ratios in simulation to obtain I<sub>q</sub> ≈ 250 µA.

### Cascoded Miller compensation

The cascoded Miller compensation of [1] is used. C<sub>4</sub> = C<sub>5</sub> = 3 pF are connected from the output to the sources of the cascodes M9 and M11. The cascode carries the compensation current to the high-impedance first-stage nodes, which splits the poles and removes the right-half-plane zero of plain Miller compensation [1]. The unity-gain frequency is f<sub>u</sub> = G<sub>m</sub>/2π(C<sub>4</sub> + C<sub>5</sub>), and the second pole is approximately p<sub>2</sub> ≈ g<sub>m,out</sub>C<sub>c</sub>/(2πC<sub>1</sub>C<sub>L</sub>), higher than the conventional Miller value by about C<sub>c</sub>/C<sub>1</sub>, so a higher f<sub>u</sub> is reached for the same phase margin [1]. In [1, Table 1] this raised f<sub>u</sub> from 2.6 MHz to 6.4 MHz for the same current. We chose C<sub>c</sub> = 3 pF as about ten times the parasitic capacitance at each folding node, and I<sub>q</sub> ≈ 250 µA to keep p<sub>2</sub> at two to three times f<sub>u</sub> with 100 pF.

## Device Sizes and Bias

Sized with the g<sub>m</sub>/I<sub>D</sub> method [8] from our simulated g<sub>m</sub>/I<sub>D</sub>, I<sub>D</sub>/W and g<sub>m</sub>/g<sub>ds</sub> curves of the SCL nmos_18 and pmos_18 devices.

| Role | Devices | W/L (µm) | g<sub>m</sub>/I<sub>D</sub> |
|---|---|---|---|
| NMOS input pair | M3, M2 | 6.425/1 | 15 |
| PMOS input pair | M22, M21 | 31.83/1 | 15 |
| NMOS, PMOS tail | M0; M23 | 10.445/2; 53.285/2 | 10.8 |
| Current switches | M17; M30 | 12.855/1; 63.655/1 | |
| NMOS mirror (1:2.1) | M29 : M28 | 5.735/2 : 12.045/2 | 8.1 |
| PMOS mirror (1:2.1) | M16 : M15 | 29.85/2 : 62.685/2 | 8.1 |
| Bias sources | M34; M33 | 9.14/2; 46.555/2 | 10.8 |
| Top sources | M7, M6 | 2 × 86.2/0.18 | ≈ 20 |
| PMOS cascodes | M8, M9 | 45.9/0.5 | ≈ 15 |
| NMOS cascodes | M4, M11 | 11.1/0.5 | 15 |
| Bottom sources | M5, M10 | 25.5/0.18 | ≈ 20 |
| Floating source, class AB (P) | M26, M27, M32 | 20.8/0.18 | 18 |
| Floating source, class AB (N) | M24, M25, M36 | 4.58/0.18 | 18 |
| Class-AB references | M31; M35 | 68.6/0.18; 10.1/0.18 | ≈ 20 |
| Output devices | M13; M14 | 9 × 90.7/0.18; 2 × 60.3/0.18 | ≈ 20 |
| Compensation | C4, C5 | 3 pF each | |

Bias voltages (V): v<sub>bn</sub> = 0.553, v<sub>bp</sub> = 1.239, v<sub>cn</sub> = 0.736, v<sub>cp</sub> = 1.072, v<sub>b5</sub> = 0.817, v<sub>b3</sub> = 1.129.

## Results

All results are our Spectre simulations in unity-gain configuration with R<sub>L</sub> = 2 kΩ to 0.9 V and C<sub>L</sub> = 50, 75 and 100 pF. The worst case over the three loads is listed.

| Parameter | Target | Achieved (worst case) | Status |
|---|---|---|---|
| Buffer error at 0.05 V / 1.75 V | ≤ 1 mV | +0.043 mV / −0.184 mV | ✅ |
| Gain flatness at 20 kHz / 500 kHz | ≤ 0.05 dB | +0.00001 dB / −0.015 dB | ✅ |
| Full-swing 1 kHz sine | 0.05–1.75 V | Reaches both rails, no clipping | ✅ |
| DC open-loop gain | ≥ 70 dB | 79.3 dB | ✅ |
| Phase margin | ≥ 60° | 83.4° | ✅ |
| Unity-gain frequency | ≥ 5 MHz | 7.98 MHz | ✅ |
| G<sub>m</sub> variation over the input range | ≤ 15 % | 10.0 % | ✅ |
| THD, 1 kHz, full swing | ≤ 0.1 % | 0.0048 % | ✅ |
| Slew rate | ≥ 0.6 V/µs | 6.90 V/µs | ✅ |
| CMRR | ≥ 70 dB | 77.9 dB | ✅ |
| Supply current | ≤ 650 µA | 539 µA | ✅ |

| Parameter | 50 pF | 75 pF | 100 pF |
|---|---|---|---|
| Unity-gain frequency (MHz) | 8.19 | 7.98 | 7.98 |
| Phase margin (°) | 85.4 | 84.5 | 83.4 |
| Gain margin (dB) | 13.3 | 12.8 | 12.7 |
| Closed-loop −3 dB bandwidth (MHz) | 8.77 | 9.05 | 9.35 |
| THD, 1 kHz, full swing (%) | 0.0046 | 0.0046 | 0.0048 |
| Slew rate (V/µs) | 6.90 | 6.93 | 6.94 |

CMRR = A<sub>dm</sub> − A<sub>cm</sub> = 80.43 dB − 2.50 dB = 77.9 dB. Supply current measured in open loop at V<sub>CM</sub> = 0.9 V. Slew rate measured between 10 % and 90 % of a 0 to 1.8 V input step.

**Input transconductance against input common-mode voltage.** The variation of 10.0 % lies inside the 6.5 % to 15 % reported in [4]. The two small maxima are at the handovers, where the arriving pair conducts at a high g<sub>m</sub>/I<sub>D</sub> while the leaving pair loses k times as much current at a lower one.

<img src="images/gm_vs_vcm.png" alt="gm against VCM" width="620">

**DC buffer error.** The output follows the input within 0.18 mV over 0.05–1.75 V, and the error exceeds 1 mV only above 1.77 V.

<img src="images/buffer_error.png" alt="Buffer error" width="620">

**Full-swing transient and THD.** A 1 kHz sine from 0.05 V to 1.75 V passes without clipping for all three loads.

<img src="images/full_swing_transient_thd.png" alt="Full-swing transient" width="620">

**Loop gain.**

<img src="images/loop_gain.png" alt="Loop gain" width="620">

**Closed-loop gain.**

<img src="images/closed_loop_gain.png" alt="Closed-loop gain" width="620">

## Design Iterations

The first design used input pairs at g<sub>m</sub>/I<sub>D</sub> = 18, tails at g<sub>m</sub>/I<sub>D</sub> ≈ 15 and the conventional 1:3 mirrors. Its constant-g<sub>m</sub> control already gave 10 % variation, with a 10.0 MHz unity-gain frequency and 66.6° phase margin, but the DC gain was only about 46 dB, so the buffer error grew to about −8 mV at 1.75 V. The final design reached 79.3 dB and 0.18 mV through the following changes.

- **Mirror ratio.** With 1:3 mirrors the pair remaining at a rail received too much current and over-compensated G<sub>m</sub>. The ratio of 1:2.1 derived from the simulated device characteristic brought the rail values close to the overlap value.
- **Input devices.** g<sub>m</sub>/I<sub>D</sub> = 15 was chosen over 18. At 18 the overlap is wider, but the devices are closer to weak inversion, where the required k depends more strongly on process.
- **Current switches.** With the original widths both handovers moved into the overlap region and both switches conducted at once, giving one large peak in G<sub>m</sub>. Making each switch as wide as its pair removed the peak. With the earlier switch voltages the PMOS tail left saturation after M30 took over and G<sub>m</sub> near the positive rail fell by about 14 %, which the new switch voltages corrected.
- **Tail saturation voltage.** Tails at V<sub>DS,sat</sub> = 0.2 V left only about 0.43 V of overlap and about 12 % variation. Tails at 0.1 V widen the overlap by 0.2 V, at the cost of about one third more tail-current error from threshold mismatch.

## References

[1] R. Hogervorst, J. P. Tero, R. G. H. Eschauzier and J. H. Huijsing, "A compact power-efficient 3 V CMOS rail-to-rail input/output operational amplifier for VLSI cell libraries," in *IEEE ISSCC Dig. Tech. Papers*, 1994, pp. 244–245.

[2] J. H. Botma, R. J. Wiegerink, S. L. J. Gierkink and R. F. Wassenaar, "Rail-to-rail constant-Gm input stage and class AB output stage for low-voltage CMOS op amps," *Analog Integr. Circuits Signal Process.*, vol. 6, pp. 121–133, 1994.

[3] S. Sakurai and M. Ismail, "Robust design of rail-to-rail CMOS operational amplifiers for a low power supply voltage," *IEEE J. Solid-State Circuits*, vol. 31, no. 2, pp. 146–156, Feb. 1996.

[4] M. K. Hati and T. K. Bhattacharyya, "A power efficient and constant-gm 1.8 V CMOS operational transconductance amplifier with rail-to-rail input and output ranges for charge pump in phase-locked loop," in *Proc. ICDCS*, 2012.

[5] Y. Zhang, Q. Meng, Z. Wang and S. Chen, "Constant-gm low-power rail-to-rail operational amplifier," in *Proc. WCSP*, 2009.

[6] J. Citakovic et al., "A 0.8 V, 7 µA, rail-to-rail input/output, constant Gm operational amplifier in standard digital 0.18 µm CMOS," in *Proc. NORCHIP*, 2005, pp. 54–57.

[7] G. C. Cardarilli et al., "A low-voltage low-power rail-to-rail constant-Gm adaptive biased CMOS operational amplifier," in *Proc. ICM*, 1998.

[8] P. G. A. Jespers and B. Murmann, *Systematic Design of Analog CMOS Circuits Using Pre-Computed Lookup Tables*. Cambridge, U.K.: Cambridge Univ. Press, 2017.

[9] Analog Devices, "Op amp input offset voltage," Tutorial MT-037, Rev. 0, Oct. 2008. [Online]. Available: https://www.analog.com/media/en/training-seminars/tutorials/MT-037.pdf
