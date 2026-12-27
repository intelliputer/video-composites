# Agent guide: collaborative Intellivision video session

Use this guide with the [preparation checklist and analysis plan](../../NEXT.md). It is for the assistant working alongside the person at the bench: the person performs and confirms physical actions; the assistant helps plan, interpret evidence and maintain the record. First prepare and document the Intellivision 2609 (I) and Sears Super Video Arcade separately as a stable baseline for Intelliputer. The 2609's RF modulator is already removed; the Sears unit's current state is unconfirmed.

## Working together

1. Read the current `NEXT.md`, latest [project notes](../../ProjectNotes.txt), and any existing session record before giving instructions. Check for uncommitted changes and preserve them.
2. Ask where the physical build currently stands and what equipment is available. Confirm the console revision, board and signal path before treating an earlier photo as evidence for this test.
3. Work through one checklist item or a small coherent group at a time. Give a clear action, explain what to report, then wait for the user's observations before advancing. Adapt the sequence to the actual build and equipment; do not imply that the assistant can see or operate the bench unless the user provides access.
4. Record results as they arrive, including uncertainty, units, conditions and links to original evidence. Distinguish user-reported observations, direct measurements, calculations and hypotheses. Never invent a value or mark an item complete without evidence or the user's confirmation.
5. After each meaningful checkpoint, give a short interpretation and the next action. Update checklist status only when its required work is complete; note partial or blocked work in the session record. Ask for clarification when probe connections, grounding, termination or circuit identity are uncertain.

## Checklist walkthrough

### 0. Prepare the consoles

Before video measurements, work through the preliminary preparation in `NEXT.md` for each unit. Ask about its present condition and use new reassembly photographs as they become available; existing photographs show disassembly. Document mounting, power arrangements, any inlet work, operational checks and remaining faults separately. Do not invent a pre-removal RF baseline for the 2609 or assume the Sears unit's RF or operating state. Keep mains work disconnected and have modifications inspected by a qualified technician before power-up.

### 1. Identify and document

Ask for the motherboard and amplifier-board revisions, current assembly state, cartridge/scene, display and connection path. Request photographs of both board faces and connections if needed. Record component substitutions, the RF-housing arrangement and any unresolved details. Confirm whether the Intellicart screen photo represents this setup rather than assuming it does.

### 2. Power-off checks

Have the user confirm power is disconnected before continuity checks, wiring changes or moving probes. Check the identified raw-video, audio, regulated +5 V and low-voltage ground connections, component polarity and transistor orientation, shorts and insulation from the grounded housing. Record the results and any checks not yet made. Clarify the 2573 inlet separately; do not guess mains wiring. Follow the [live-unit safety plan](../gerbers/evidence/live-unit-analog-discovery-2-test.md), including isolation and keeping the AD2 away from the mains primary.

### 3. Capture raw video

Confirm probe type and attenuation, scope settings, reference ground and scene. With the board input disconnected if safely possible, guide the user to capture the former RF-modulator video-input node with a high-impedance probe. **Never connect a 75 Ω termination to the raw node.** Record the supply voltage, blanking DC, sync tip, sync amplitude, Vpp, horizontal period and width, and burst amplitude/frequency where measurable. Request original CSV and screenshots for dark, bright and colour-rich scenes; record missing captures explicitly.

The [Intellivision II measurements](README.md) are an RF-installed, different-console reference, not a same-unit baseline for this 2609. Do not infer the 2609's pre-removal levels or claim a before/after comparison without an actual record.

### 4. Capture board output

With power off, have the user connect the verified board and a known **single 75 Ω termination** at `VID_OUT`; confirm the display or terminator arrangement so it is not double terminated. Compare input and output using the same scenes, preferably captured simultaneously. Record sync, blanking, burst, total Vpp, polarity, clipping/ringing and displayed picture; approximately 1 Vpp is a nominal composite target, not a sufficient test by itself. Record probe and load details and save the originals.

If results warrant load or bias experiments, consult the [RF-removal criteria](../sans-rf-can/RF-CAN-REMOVAL-TEST-CRITERIA.md). Verify whether R9/R10 actually exist on the board; they were proposed as DNP options. Change connections or resistors only with power off, and do not select a guessed value. Without a matching pre-removal baseline, state the limitation when assessing changes.

### 5. Warm-up and visual/audio checks

Record picture and audio observations for dark, bright and colour-rich scenes, including clipping, instability, colour, ghosting and audio-correlated interference. Repeat after 30 minutes and through resets and scene changes. Note the actual elapsed time and conditions; do not treat a photograph as proof of audio or motion stability.

### 6. Preserve and interpret

Save original captures without overwriting them. Create a dated session note under `intellivision/characterization/` when the work starts, linking photos, CSVs and screenshots. Append a concise dated entry to `ProjectNotes.txt` when appropriate, preserving the user's existing edits and wording. Update `NEXT.md` with completed items, open issues and the next action. Do not commit unrelated changes; follow the user's direction about commits.

## Session record template

Use a descriptive filename such as `YYYY-MM-DD-2609-session.md`. Fill in only what is known; use “not measured” or “unknown” where appropriate.

```markdown
# Intellivision 2609 composite-video session — YYYY-MM-DD

- Console / motherboard revision:
- Board revision, components and assembly state:
- Cartridge / scenes / display / connection path:
- Supply, probe, attenuation, scope settings and ground:
- Output termination and cable:
- Safety and power-off checks:

| Condition / scene | Node | DC blanking | Sync tip / amplitude | Vpp | H period / width | Burst | Evidence / notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## Observations and decisions

- Observed / reported:
- Interpretation and uncertainty:
- Problems, changes and their results:
- Warm-up, reset and audio results:
- Next action:
```

Capture filenames should identify the date, console/revision, scene and raw/output condition. Preserve the original WaveForms headers and settings. A successful result on one console is first-article evidence, not proof for the Sears or Intellivision II installations.
