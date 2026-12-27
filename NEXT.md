# Next session: prepare two consoles for composite-video work

First establish a stable, documented foundation for the Intellivision 2609 (I)
and the Sears Super Video Arcade. These are separate units and each needs its own
record before its composite modification is evaluated for the Intelliputer project.

## Preliminary console preparation

- [ ] Record each unit's exact model, motherboard revision, condition, existing modifications, power arrangement and known faults. Photograph parts and connections during reassembly; the existing case photos document disassembly, not necessarily the current state.
- [ ] Establish a stable case foundation for each unit: inspect mounting posts and hardware, secure the transformer, power board and motherboard on appropriate supports, and check cable routing and clearance. Record missing or damaged parts and any work still needed.
- [ ] For the 2609, identify the exact 2573 inlet and assess its fit, mounting, insulation and protection of mains connections before modifying the cord or case. Confirm the Sears power arrangement separately. Keep the units unplugged during mechanical and wiring work; have mains modifications inspected by a qualified technician before power-up.
- [ ] Once each unit is safely assembled for testing, document its power supply and operational baseline, test equipment, cartridge, display and signal path; record actual results, unresolved faults and evidence. Where original RF remains available, record its picture and audio before removal. Do not remove an RF modulator merely to establish the baseline.
- [ ] Record baseline limitations separately: the 2609's RF modulator has already been removed, so a same-unit pre-removal baseline cannot be recreated. The Sears unit's present RF and operating state are unconfirmed. Resolve faults or document them before interpreting composite results.

Proceed to the video checklist for each unit after its preparation and baseline
are documented. The two Intellivision IIs remain later, separate targets.

## Bench checklist

- [ ] Record the 2609 motherboard and composite-board revisions, cartridge, wiring and display setup; photograph the board and connections.
- [ ] **Power off:** verify video, audio, +5 V and low-voltage ground; check polarity, transistor orientation, shorts and insulation from the RF housing. Confirm the inlet separately before any mains work.
- [ ] **Raw video:** with a high-impedance probe, capture dark, bright and colour scenes; record DC level, sync, burst and Vpp. Do not connect 75 Ω to the raw node.
- [ ] **Board output:** connect the verified board with power off, then measure its output with one confirmed 75 Ω termination. Save input/output waveforms and check sync, colour and clipping.
- [ ] Check the picture and sound, then repeat after 30 minutes and through resets and scene changes.
- [ ] Save captures, photos and results; note problems and next steps. Test other console revisions separately.

See the sections below for measurement details, limitations and the full safety references. The [agent session guide](intellivision/characterization/SESSION-AGENT-GUIDE.md) explains how we will work through and document each checkpoint together.

## Objective and current state

Continue the first composite-video installation on the **Intellivision 2609 (I)**. The 26 December entry in [ProjectNotes.txt](ProjectNotes.txt) says the RF modulator has been removed and the new assembled video-composite board is intended to replace it. The installation concept reuses the grounded RF housing and RCA jack, with the board insulated from the metal, and adds a separate 3.5 mm audio jack. The project note also calls for a 2573 connector inlet; confirm its exact type and installation requirements before making any mains-side changes.

The Sears Super Video Arcade is the second immediate preparation target. Treat
each motherboard revision as a separate validation, not as proven interchangeable.

The [latest screen photo](intellivision/images/1798314990876.jpg) shows a legible Intellicart title screen and colour bars. Record the console, signal path, amplifier/board, display input, and when the photo was taken before using it as evidence of this particular installation. A photo alone cannot establish levels, termination, clipping, or the cause of colour fringing.

## 1. Establish the exact first-article setup

- Record motherboard revision, supply condition, cartridge/test scene, board revision, fitted components, and whether the composite board has already been assembled and connected. Photograph both board faces and wiring.
- Identify raw video, regulated +5 V, audio and low-voltage ground against the actual motherboard and board; check continuity and component values, electrolytic polarity, transistor orientation, and for shorts with power off. Confirm the RCA centre and shield connections and isolation from the grounded housing.
- Verify whether the fitted board actually has R9/R10 or provision for them. The [input-network proposal](intellivision/sans-rf-can/RF-INPUT-CHARACTERIZATION-PROPOSAL.md) is a proposal, not proof that the existing board includes those parts. Leave any experimental bias/load network unfitted initially.
- Resolve the intended 2573 inlet and mains wiring separately; do not infer a wiring scheme from the name. Keep measurement equipment and hands clear of mains circuitry. Follow the [live-unit safety and connection plan](intellivision/gerbers/evidence/live-unit-analog-discovery-2-test.md).

## 2. Capture the 2609 raw source after RF removal

- With the board input disconnected if safely possible, use a high-impedance probe on the former modulator's raw-video input node and the console's low-voltage video ground. Do **not** put a 75 Ω load on the raw node. Record probe type, attenuation, loading, grounding, scene and WaveForms settings.
- Measure regulated supply, blanking DC voltage, sync tip, blanking-to-sync amplitude, overall captured Vpp, horizontal period and sync width, and burst amplitude/frequency. Save CSVs and screenshots for dark, bright and colour-rich scenes; record actual sample rates and probe scaling.
- The [Intellivision II captures](intellivision/characterization/README.md) were made with its RF modulator connected and no 75 Ω load. They show approximately 63.7 µs line spacing, 4.8 µs sync and 0.359 Vpp for the narrow-sync capture. Use them as a cross-model reference only, not a same-unit pre-removal baseline.
- The 2609's RF can is already removed: do not claim a before/after result or a former UM1285 pin-1 DC measurement unless a genuine pre-removal record is found. If needed, obtain a separately identified baseline from a comparable unmodified 2609; differences between units remain a limitation.

## 3. Test the assembled amplifier and output

- With power off, connect the verified board input and supply; then capture raw input and board output under the same test scenes, preferably simultaneously. Use a confirmed **single 75 Ω termination** at `VID_OUT`; avoid double termination. Note cable, display/scaler, termination, supply and test conditions.
- Record output sync tip and blanking, sync amplitude, total Vpp, burst, polarity, and evidence of clipping, ringing or unstable sync. Inspect dark, bright and colour-rich scenes for correct colour, edge smearing, ghosting and audio-correlated interference. A nominal composite signal is approximately 1 Vpp including sync; evaluate waveform and picture together rather than judging by Vpp alone.
- If a raw-source change or output defect warrants it, use the staged high-value load tests and candidate R9/R10 experiments in the [RF-removal criteria](intellivision/sans-rf-can/RF-CAN-REMOVAL-TEST-CRITERIA.md). Power off before changes. Do not select or solder a guessed replacement resistor or apply a 75 Ω load to the raw node. Without a comparable pre-removal baseline, assess results as absolute and cross-unit observations, not proof of no degradation.
- Repeat after 30 minutes, resets and scene changes. Save captures, photos and an observation table; log anomalies and stop short of declaring production readiness on one unit.

## 4. Review and expand

- Compare the recorded measurements with the schematic and the actual populated board. Reconcile the stale statement in [CIRCUIT-ANALYSIS.md](intellivision/doc/CIRCUIT-ANALYSIS.md) that the modern schematic is a placeholder with the current KiCad source and validation reports before changing design documentation.
- Update the analysis or simulation from measured waveforms, clearly distinguishing estimates, observations and untested assumptions. Repeat on the Sears and Intellivision II units before generalising any input-network or component choice.
- Record the session, filenames, measurements, decisions and next action in project notes. Preserve the existing [RF-removal test criteria](intellivision/sans-rf-can/RF-CAN-REMOVAL-TEST-CRITERIA.md) and [live-unit capture plan](intellivision/gerbers/evidence/live-unit-analog-discovery-2-test.md) as detailed references.
