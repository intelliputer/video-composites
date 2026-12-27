# Sears Super Video Arcade — post-RF-can bench session, 27 December 2026

## Scope and status

The operator worked on a disassembled Sears Super Video Arcade for the
Intelliputer composite-video project. The project notes describe it as a Sears
system with a 2609 board. The exact motherboard revision, full console model,
and relationship of this motherboard to the separate Intellivision 2609 unit
remain to be confirmed. The former RF modulator was already removed. No
same-unit, RF-installed baseline was recorded in this session.

The operator reported that the seller said the board did not produce video.
The session investigated power, the former RF input and the colour-processor
network. The assembled composite board was photographed, but connection,
power-up, output measurements, picture and audio tests were not reported as
completed. The operator expressed confidence in the assembled board; its
underside, polarity and component markings were not independently verified from
the available photograph.

## Setup and constraints

- The disassembled unit had a replacement power plug or fitting; the operator
  reported secure wiring but slight play in its opening. The exact fitting,
  retention and inspection status remain unresolved.
- A variac was set to 120 VAC. A separate isolation transformer was not
  confirmed; a variac alone does not provide isolation.
- Digilent Analog Discovery 2, WaveForms device name `laboratory`; direct clip
  leads, channel 1 DC coupled. The operator confirmed channel 1 negative on
  motherboard ground; the separate AD2 GND lead was not used. Verify the
  instrument's common-mode and grounding arrangement before further captures.
- Major League Baseball and NFL Football cartridges were used at different
  stages. No controllers were connected. Captured game scene, console boot
  status and display path were not established. Cartridge for each saved CSV
  was not explicitly recorded.
- The post-removal point labelled waveform ① in the Sylvania manual was
  identified by the operator. Continuity from this point to the left side of
  R24 was confirmed. Ground continuity was reported. The raw-video node was
  not intentionally loaded with 75 Ω. No output termination was used for a
  composite-board output test.

## Power supply observations

The operator initially reported readings for yellow, blue and three green wires
of 10.0 V DC, 19 V, 0 V, 0 V and 0 V respectively. Reference points and
measurement mode for all readings were not fully established; do not treat them
as a connector pinout.

An initial measurement across U13 pins 14 and 7 was approximately 2.8 V on the
scope and 2.7 V by meter. Power cards were swapped and a connection problem was
found; the operator later reported that both cards behaved the same after the
connection issue was sorted. A later U13 measurement was 4.95 V. Some
intermediate measurements varied around 2.9–2.95 V; these do not establish a
persistent chip-specific supply fault.

The operator reported approximately +4.97 V and −2.1 V at the supply card,
and, at the motherboard connector, +4.94 V, +11.85 V, +19.48 V and −2.1 V on
the rails labelled +5 V, +12 V, +16 V and −3 V respectively. Pin-reference
discussion included an inconsistent reported 11.85 V at the point called P3
pin 4: resolve the physical connector and meter reference before using that
observation diagnostically. Figure 7 labels P3 pin 1 +5 V, pin 2 +12 V, pin 3
+16 V, pin 4 GND and pin 5 −3 V.

The −3 V-labelled rail was approximately −2.1 V on both cards and remained at a
similar level with the motherboard disconnected. The unregulated supply was
reported as 24 V unloaded; the pictured supply has a 2200 µF, 25 V capacitor.
Do not treat the unloaded condition as a normal long-duration test. The manual
labels the negative rail −3.3 V and depicts a diode string; the measured
−2.1 V alone does not prove a fault. Its expected value for the actual board
revision remains to be verified.

C502, marked 100 µF 16 V, became noticeably hot on one power card. That card
was set aside; on the other card the operator reported the capacitor stayed cool
and logic voltages were near 5 V. Card identity and exact cause of the hot
capacitor remain unconfirmed. Inspect and test the suspect card with power
disconnected before returning it to service. The pictured supply underside is
marked Mattel 2609-3229 revision A; which of the two cards it represents was
not explicitly confirmed.

## Video network and scope observations

The original scope export reported a 10× probe setting despite direct clip
leads. The operator changed the setting to 1× and replaced that export. The
original 10×-scaled CSV is no longer available. Later 1× captures have the
following saved headers: 33.3333 MS/s, 8192 samples, 100 mV/div, 0 V offset,
average sample mode and channel 1 rising-edge trigger at 0 V. The direct leads
and separate ground configuration are as described above; exact lead lengths
and instrument common-mode conditions were not recorded.

| Capture | Recorded point | Approximate observation | Evidence |
| --- | --- | --- | --- |
| Raw video | Former RF-modulator waveform point ① | Repeating feature about 64 µs apart; principal level change roughly 12 mV with noise. This is not a validated composite waveform. | [point ① CSV](sears-point1-raw-video.csv) |
| Upstream | Left side of R3, opposite the common video node | Principal level change roughly 100 mV in a separate capture; noisy. | [R3 CSV](sears-r3-input-1x.csv) |

Amplitudes are approximate interpretations of separate captures, not a
simultaneous gain measurement. Screenshots shared in chat included differing
samples at the same R3 connection; different frame regions, triggering and
noise are possible explanations, not confirmed causes. No reliable sync-tip,
blanking, burst, clipping, picture or audio assessment was established.
The manual's illustrated R3 waveform was produced under its own test
conditions; it is not proof of what this modified unit must produce. The
original modulator's loading and bias are absent, and the AD2's separate ground
was not connected.

## Power-off network checks and cartridge comparison

Operator-reported measurements, with units as clarified in the session:

| Check | Result | Interpretation / limitation |
| --- | --- | --- |
| Point ① to motherboard ground | 17.5 kΩ | No obvious short; the manual depicts an 18 kΩ path in the network. In-circuit reading. |
| Across R3 | 21.8 kΩ | Close to the manual's 22 kΩ nominal value; in circuit. |
| R24 left side to point ① | Continuity | Confirms the reported node association. |
| Both ends of R24 to ground, powered | Approximately +0.013 V each | Measured with a cartridge installed; exact cartridge not recorded. |
| R23 left / right to ground, powered | +4.95 V / +0.022 V | Cartridge installed; exact cartridge at this step was not explicitly recorded. |
| Across R23, unpowered | 89 Ω | In-circuit reading; not its isolated value. |
| R23 right to ground, Major League Baseball installed | 1.2 Ω | Operator reported probe leads shorted together read 0.000 Ω. |
| R23 right to ground, no cartridge | 500 Ω | Different cartridge condition. |
| R23 left / right to ground, no cartridge, powered | +4.95 V / +4.69 V | Supply-side and downstream voltage after removing the cartridge. |
| R23 left / right to ground, NFL Football installed | 103 Ω / 2.0 Ω | In-circuit resistance readings with power off. |
| R23 right to J1 contact 8 | Continuity | Operator confirmed connection; schematic labels J1-8 EXT. VIDEO. |

The two cartridges produced a low measured resistance at R23's downstream
node. Whether this is normal for these cartridges or an installation/board
fault has **not** been established. The manual ties the path to EXT. VIDEO;
do not label the cartridges defective or select a replacement component on
these measurements alone. The operator suggested the loading may be normal.

## Photo index and tags

Original Bluetooth files are preserved under their received names. Tags are
descriptive and do not imply that each pictured part is verified or currently
installed.

| Photo | Tags / visible subjects |
| --- | --- |
| [1798400735067.jpg](1798400735067.jpg) | `sears`, `motherboard`, `former-rf-modulator`, `post-removal`, `video-network`, `component-side` |
| [1798403957071.jpg](1798403957071.jpg) | `power-supply-board`, `component-side`, `electrolytic-capacitors`, `7805`, `heatsinks`, `connector` |
| [1798404128091.jpg](1798404128091.jpg) | `power-supply-board`, `solder-side`, `pcb-traces`, `mattel-2609-3229`, `revision-a` |
| [1798407941233.jpg](1798407941233.jpg) | `composite-board`, `populated`, `component-side`, `unwired`, `transistors`, `electrolytic-capacitors` |

## Next actions

1. Establish a stable case and verified power-fitting arrangement; retain the
   suspect hot-C502 supply card for separate diagnosis. Confirm the cooler
   supply and its connector remain stable under load.
2. Confirm composite-board wiring, component polarity, solder joints,
   isolation from metal and +5 V/GND before powering it. The operator reports
   confidence in the board; photographic independent verification is incomplete.
3. If proceeding with a first composite test, connect raw video, regulated
   +5 V and low-voltage ground with power off. Keep raw input high impedance;
   use exactly one verified 75 Ω termination at the board output. Compare the
   input and output and record the actual cartridge, scene and display path.
4. Verify scope grounding/common-mode conditions and save new original CSVs
   without overwriting prior captures. Investigate J1-8 and cartridge loading
   against a suitable known-working reference before calling it a fault.
5. Record whether the console boots and its picture/audio, then repeat after
   warm-up and resets. The baseline and composite modification remain open.

Reference: [Sylvania service manual](../../doc/Sylvania_Intellivision_Service_Manual.pdf),
printed pages 21–22 (layout/waveforms), 23–24 (logic schematic), and 25
(power supply). Page labels refer to printed pages, not PDF page numbers.
