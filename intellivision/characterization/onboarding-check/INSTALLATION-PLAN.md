# Sears Super Video Arcade composite installation plan

## Paused — 28 December 2026

The operator plans to pause installation and reassemble the Sears while the
design decisions are considered. Reassembly is planned, not yet reported as
complete. The assembled composite board has not been reported as connected or
tested in this console.

The operator reports that the current board is slightly too large for the RF
can frame. A likely direction is a smaller design that fits the frame and
performs the same functions as the Oghugo board, subject to understanding and
validating its circuit. Decisions remain open on the 12 V-to-5 V supply,
replacement RF video bias/shunt, board dimensions and mounting. The Oghugo
board's exact circuit has not been established; the available photos do not
show enough copper traces to reconstruct it reliably.

Oghugo reference photos: [populated board](../../images/oghugo.webp),
[unpopulated board](../../images/oghugo-free.webp), and
[example installation](../../images/oghugo-soldered.webp). Obtain a clear
solder-side photo and component markings, or other reliable circuit evidence,
before deciding how to reproduce its functions. Measure the actual available
space in the RF frame before a new layout. No redesign or installation is
approved by this note alone.

## Scope and status

Install the assembled Intellivision composite board in the space vacated by
the RF modulator. Reuse the original RCA connector for composite video and add
a separate 3.5 mm mono female jack for audio. The RF can has already been
removed. This is a first test: the replacement video bias and a working picture
have not yet been established.

References: [Sylvania service manual](../../doc/Sylvania_Intellivision_Service_Manual.pdf)
(printed pages 21–25), [post-removal session](../post-rf-can/2026-12-27-sears-session.md),
[motherboard photo](../post-rf-can/1798400735067.jpg),
[assembled composite board photo](../post-rf-can/1798407941233.jpg),
and [RF removal notes](../../doc/guide/RF-MODULATOR-REMOVAL.md).

## Connections

The operator identified former RF-modulator pin 1 as video, pin 2 as audio,
and the other two signal pins as +5 V and +12 V. Verify the physical pin
identities and orientation against the manual and with a meter before wiring;
the positions of the two supply pins have not been independently established.

| Source or destination | Composite board pad | Check |
| --- | --- | --- |
| Former modulator pin 1, raw video | VIDEO IN | Confirm continuity to waveform point ① / left side of R24, as previously reported. |
| Former modulator pin 2, audio | AUDIO IN | Confirm the pin and its orientation. |
| Verified regulated +5 V | +5V IN | Identify against motherboard ground; do not connect +12 V. |
| Verified motherboard ground | GND IN | Confirm continuity to known ground; check any former can mounting point before using it. |
| Reused RCA center contact | VIDEO OUT | Disconnect it from any remaining RF circuitry. |
| RCA shell | GND OUT | Verify board ground continuity. |
| 3.5 mm mono jack tip | AUDIO OUT | Identify with a plug and continuity meter. |
| 3.5 mm mono jack sleeve | GND OUT or verified common ground | Leave any switched contacts unconnected. |

Leave the former modulator's +12 V connection unused and insulated. The RCA
connector carries composite video, not RF; use a composite-video input on the
display. Secure and insulate the jack and wiring.

## Installation and first test

1. Disconnect mains power and work with the console unpowered. Identify and
   label the connections; verify +5 V and ground with respect to the correct
   reference before connecting the composite board.
2. Check the assembled board's solder joints, component orientation and
   capacitor polarity against the actual board design. Wire the pads above.
   Keep the board accessible for measurements and insulated from the metal
   enclosure; secure the wiring against strain.
3. Before applying power, check continuity of each intended connection and
   check for unintended shorts between +5 V and ground and between the RCA
   center and shell.
4. Use the previously identified stable supply and check that the board
   receives regulated +5 V. Use one verified 75 Ω termination at the video
   output, normally the display's composite input. Check picture and audio;
   record the cartridge, display and observations.
5. If the picture is absent or poor, measure the raw-video node and board
   output, including sync and signal levels, before final mounting. Confirm
   the scope's grounding and common-mode arrangement before connecting it.

## Open video-bias question

The RF removal notes indicate that the original modulator supplied part of
the raw-video bias/pull-up. The composite board's input coupling capacitor
does not necessarily replace that motherboard-side DC bias. The previous
post-removal capture at point ① was very small; its cause has not been proven.

The removal notes mention a 3–10 kΩ pull-up to +5 V as a diagnostic aid, not
as a validated final circuit for this console and board. Do not install a
permanent pull-up or shunt based on that range alone. Evaluate the waveform
and a suitable board-specific bias circuit before finalizing the installation.
The supply card with the previously reported hot C502 remains set aside for
separate diagnosis.

## Candidate 12 V-to-5 V regulator

The [AS78Lxx datasheet](../../datasheets/AS78Lxx.pdf) specifies the AS78L05
as a 5 V regulator with up to 100 mA output. For its TO-92 Z package, pin 1
is output, pin 2 is ground and pin 3 is input; check the manufacturer's
package diagram and actual footprint orientation. Its typical application
shows 0.33 µF from input to ground and 0.1 µF from output to ground. The
[Diotec DI78LxxZAB datasheet](../../datasheets/di78l00zab.pdf) is a separate
manufacturer's reference; confirm the exact part before using its details.

The existing board's [nominal simulation](../../gerbers/evidence/README.md)
estimates Q1 and Q2 collector currents of 3.29 mA and 38.24 mA, respectively.
Together with bias currents, this suggests a supply current above 41.5 mA,
below the regulator's 100 mA rating. This is not a measured total, a
worst-case limit, or an estimate for a redesigned board. Measure the assembled
board from a current-limited 5 V supply and reassess after any circuit changes.

At 12 V input, 5 V output and approximately 42 mA load, regulator dissipation
is approximately 0.29 W, plus its own operating current. Check junction and
enclosure temperatures and component tolerances in the intended mounting;
the 100 mA current rating alone does not establish thermal suitability.
The regulator powers the amplifier and does not by itself establish the
required motherboard-side video bias or shunt.
