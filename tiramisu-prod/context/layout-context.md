# Tiramisu — layout context (placement and routing)

Every rule the PCB layout must follow, in one place (created 2026-11-25). The schematic's front page carries a summary of this file: update it when a rule here changes. The electrical reasons and the values live in `electrical-context.md` (its "§" numbers are cited here as "E§"). Where the two disagree, report it rather than guessing.
Coordinates: mm, top view (sensor side up), origin on the centre sensor column, +y toward the electronics strip and USB connector, +x to the right. Die plane = z 0. "(est.)" marks unmeasured figures.
Board state: `tiramisu-prod-pcb.kicad_pcb` is still empty, with no stack-up. The first step is to enter the stack-up (§1, Board Setup > Board Stackup), then "Update PCB from Schematic"; the schematic was last verified on 2026-11-25 (ERC 0; 1,268 symbols + H1–H9 = 1,277 footprints; netlist 2026-11-25 23:52).

Distances, unless a rule says otherwise:
- "n mm from a die": in-plane (ignore z), from the die to the nearest point of the part's body. The die is the SOT-23 footprint origin, which is the Hall element (E Part C m1). The §5 and H9 (§2) limits and the §13 capacitor script use this.
- USB-C shell "beyond the last sensor row": along y, from the top row's dies at y +46.75 to the nearest point of the shell.
- "≤n mm from pin P" (ADC filter, crystal, TVS D1) and U19 "≤5 mm" from J1: routed track length from P's pad to the part's nearest pad, counting through any series part between them (100 Ω, R341). This also caps the in-plane distance.
- The tenth temperature sensor "≤2 mm from LDO-A's pad": in-plane gap from the sensor's body to the pad edge.
- Pogo pad grid and spacing: centre to centre.

## 1. Fabrication and stack-up
- JLC 4-layer, JLC04161H-3313, 1.6 mm, ENIG (decided). ENIG is needed for the flat pogo pads (§10) and the fine-pitch parts.
  - Order: select stack-up JLC04161H-3313 explicitly and turn impedance control on (±10 %). It is not JLC's default: the "no requirement" 4-layer stack is JLC04161H-7628 (0.2104 mm 7628 prepreg, εr 4.4, 1.065 mm core), on which the 0.15 / 0.15 USB pair would be ≈115 Ω (est.), outside USB 2.0's 90 Ω ±15 %. On 3313 the same formula gives ≈88 Ω (est.), against the calculator's 89.8 Ω (§4, §9).
  - Build (JLC impedance page): 3313 prepreg εr 4.1, core εr 4.6; solder mask εr 3.8, 1.2 mil (≈0.03 mm) over the substrate and 0.6 mil over the traces. Copper 1 oz finished outside, 0.5 oz inside (JLC's default): keep it, the POWER widths (§4) assume 15 µm. Finished thickness 1.6 mm ±10 % (1.44–1.76 mm).
  - KiCad: the .kicad_pcb has no stack-up yet, so KiCad falls back to its 2-layer default. Before "Update PCB", open Board Setup > Board Stackup, set 4 copper layers, enter this build and set the copper finish to ENIG. Board thickness, the 3D view, the fab outputs and any impedance or delay calculation then use the real build.

| Layer | Copper | Dielectric below |
|---|---|---|
| L1 top | 35 µm | prepreg 3313, 0.0994 mm |
| L2 | 15 µm | core 1.265 mm |
| L3 | 15 µm | prepreg 3313, 0.0994 mm |
| L4 bottom | 35 µm | — |

- Six layers only if the trial route of the bottom sensor row, the right-hand groups and the sixteenth Z fails. The six-layer stack would be signal / GND / signal / power+signal / GND / signal, with one GND net. Every extra solid plane under the array adds eddy-current lag: this stack's two solid GND planes roughly double it, ≈4.4 → ≈9 µs (est., E§10.E).
- KiCad layer names: L1 = F.Cu, L2 = In1.Cu (the 3V3A comb and the strip islands, 0.0994 mm under L1), L3 = In2.Cu (solid GND, 0.0994 mm above L4), L4 = B.Cu. "On L4" means the footprint is flipped to B.Cu. Use these names in every .kicad_dru condition, zone and rule area. Swapping In1.Cu and In2.Cu would put the comb 0.10 mm over the L4 USB pair and Z nets, which need solid GND there (§3, §9).
- Copper to Edge.Cuts ≥0.5 mm on every layer, including the L2 comb, GND strips and pours and the L3 plane. The project DRC already enforces it (min_copper_edge_clearance 0.5, error): keep it, never lower it to JLC's minimum (≥0.2 mm routed, ≥0.4 mm V-cut).
  - Edge tolerance is ±0.2 mm routed and ±0.4 mm V-cut. The USB-C edge has only 0.46 mm between Edge.Cuts (footprint y +3.19) and the body front (+3.65, §2), so keep JLC's 5 mm rails off the top (USB-C) edge, or have that edge routed, never V-cut. Check the rail placement on the order.
  - The USB-C shell pads reach footprint y +1.93, 1.26 mm inside the edge: they pass.

## 2. Outline, regions and mechanics
- KiCad coordinate entry: pcbnew is y-down by default, and this file is y-up.
  - Before typing any coordinate from this file (holes, lattice, cell centres, temperature sites), set Preferences → PCB Editor → Origins & Axes to "Display origin: grid origin" and "Y axis: increases up". Put the grid origin and the drill/place origin on the frame origin (0, 0). After that, every value here can be typed as written.
  - The .kicad_pcb file and the pcbnew Python API ignore that setting and stay y-down. A placement script (lattice, sensor_map.csv) must write x_kicad = x_origin + x and y_kicad = y_origin − y.
  - Typing the values unchanged under the default settings mirrors the board. With the strip turned to the top, the wide side of the outline (x up to +96.5) and H2/H4/H8 land on the left, and each cell's parts land at x − 4.25. The board then no longer matches sensor_map.csv or the firmware frame.
  - Put a fab-layer origin cross with +x/+y arrows at (0, 0). After placement, check that H3, H4, H6 and J1 are on the strip side and that the wider margin is on the right.
- Outline ≈189 × 158 mm (x −92.5…+96.5, y −71.25…+86.75) if the present borders are kept.
  - A 40 mm electronics strip runs along the top edge: MCU, regulators, USB.
  - The usable pen area is x ±69.5, y −47.75…+39.25.
  - Shape (Developer, 2026-11-25): the strip stays along the top edge, so the board stays nearly square. The enclosure gives the tablet its rectangular outer shape. For comparison, a Wacom CTL-472 is 210 × 146 mm outside with a 152 × 95 mm active area; ours is 139 × 87 mm (E§1).
  - Because the enclosure sets the outer shape, size the board for cost alone.
    - JLC prices the bare board by area: about 0.5 % per mm off the width and 0.6 % per mm off the height.
    - Order it as a single board, never a panel: Standard PCBA panels are limited to 250 × 250 mm.
    - Standard PCBA needs edge rails and fiducials (JLC: "Necessary"), and JLC adds both: 5 mm rails on two sides, with the fiducials and tooling holes on them. The board itself needs no fiducials. If you add some, add them through the schematic first (§15).
      - In the order remark, ask for the rails on the two 158 mm (±x) edges. That gives (board width + 10) × 158 mm, ≈199 × 158 mm at the present outline.
      - Put no rail on the USB-C (+y) edge. J1's face overhangs Edge.Cuts by 0.49 mm (HRO: edge 5.79 mm and face 6.28 mm in front of the posts; footprint edge +3.19, F.Fab body +3.65, courtyard +4.15; E Part C m3), so a rail, mouse bite or V-cut on that edge would hit the connector.
      - No mouse bites near J1 or the mounting holes: the H1/H3/H7 and H2/H4/H8 keep-outs end 1.5 mm from the ±x edges.
      - Assembled boards ship with the rails still attached by default. Either order JLC's panel-removal service or cut the rails off with a saw. Never snap them by hand: that bends the freshly soldered board.
    - Edge clearances (est.; check JLC's capability page at order):
      - Copper stays ≥0.5 mm from Edge.Cuts on every layer, including the L2/L3 pours (§1; the project DRC already enforces it).
      - Keep part bodies ≥1.0 mm from the edge, except J1.
      - Any MLCC within ≈5 mm (est.) of a rail edge lies with its long axis parallel to that edge.
      - The 1206 parts follow the flex-cracking rules in §8 (1206 parts): centre ≥5 mm from J1, the board edges and the mounting holes, long axis parallel to the nearest edge.
  - Smallest outline the hole keep-outs allow (checked 2026-11-25, not yet adopted): 178.5 × 158 mm, x −86.5…+92.0, with H1/H3/H7 at x −81.5 and H2/H4/H8 at x +87.0.
    - It reaches further right than left because each cell's parts sit at (x + 4.25, y − 4.25).
    - The bottom edge is already within ≈1 mm of its minimum. The top edge waits for the strip placement.
  - The enclosure must stay within the magnetic rules (§11): no steel, magnets or aluminium plate within 25 mm of the dies; nylon or bare brass hardware.
  - Buttons SW1 (BOOT1, U1 pin 18 / PA03) and SW2 (BUTTON, U1 pin 82 / PA26), XUNPU TS-1088-AR02016:
    - Place both behind plastic actuators in the case, so the user never touches switch metal or a terminal (E Part B F4-09). A direct arc flashes over any 0201/0402 chip resistor, so a larger R does not help. IEC 61000-4-2 on a touchable button would need a TVS or ESD diode. Only EN 55035, a later market, requires it, and none is fitted (F4-10).
    - Put R32 / R338 (1 kΩ) right at the switch, so the switch-side node (SW1/SW2 pin 1) stays short. Put C42 / C601 (22 nF) at U1 pin 18 / pin 82 (E§7 "at the pin"), each on its own GND via.
    - TP9 (rig cluster, §10) joins the SW1 / R32 node on the switch side of R32, so R32 also protects PA03 from the rig.
    - The footprint has no GND pad for the switch cover plate, and the cover plate's ESD path is still unverified (E Part B, unverified items).
- USB-C (HRO TYPE-C-31-M-12, project footprint `…_HRO2020`): the board edge is 5.79 mm in front of the posts. Put Edge.Cuts on the Dwgs.User line at footprint y +3.19, never ahead of +3.65.
  - J1 goes on L4 with the rest of the strip. It is 3.26 mm tall (HRO drawing 2020-12-08), far over the L1 limit. On L4 its D+/D− pads sit on the pair's own layer, so the pair needs no vias (§9).
  - The receptacle hangs below the board, with its axis ≈1.6 mm below the L4 surface (≈3.2 mm below the board top, est.). Its face is ≈0.5 mm proud of the edge (HRO 0.49 mm; KiCad's F.Fab outline gives 0.46 mm). The shell is 8.94 × 3.26 mm outside, and the receptacle opening is 8.34 × 2.56 mm.
  - Case opening: centre it on the receptacle axis and size it for the plug overmold, not the receptacle. The USB Type-C reference overmold is ≤12.35 × 6.5 mm (est., not checked against the spec), so allow ≈13 × 7 mm (est.). Because the face is only ≈0.5 mm proud, a tighter opening stops the plug before it seats.
- Height on the top side (L1), under the glass:
  - The SC4702 Hall sensors (SOT23-3L, ≤1.25 mm, SC470X datasheet §13 p.11) set the glass height. Their tops sit 1.02 mm under the glass (E§9), so the glass underside is ≈2.0–2.3 mm above the board top.
  - Every other L1 part ≤1.0 mm (M601Z DFN-8 ≤0.60 mm, 0201/0402 passives). Taller parts (0805 1.25 mm, 1206 1.6 mm) go on L4.
  - Nothing on the top side under the glass may be taller than 1.5 mm. That includes H9's M2 nylon cheese head (1.3 mm). The M3 pan heads are taller, so the glass stops short of them (Mounting, below).
  - For a 3D or glass-clearance check, use a custom SOT23-3L model (1.6 mm body, ≤1.25 mm tall). KiCad's SOT-23-3.step is the same as SOT-23.step (E Part C m1).
- Below the board (L4): the tallest parts are J1 at 3.26 mm (HRO drawing), the TS-1088-AR02016 switches at 2.0 mm (XUNPU height code 020) and the 1206 parts at ≈1.6 mm (est.).
  - The case floor must clear them. Thermal model G (E§10.G) assumed ≈4.0 mm of air below the board and 4.5 mm above it. If the case gives different gaps, re-run the model, because the ≈11 °C top-row rise depends on them.
  - The pogo block (§10) needs pockets for every L4 part inside its footprint, J1 above all.
  - Record the die-to-desk distance the case gives. A steel desk 9 mm below the dies costs 52 / 63 / 328 µm (contact / hover / edges) unless it is fitted as an image plane (E§9, model).
- Mounting: 9 non-plated holes (Developer, 2026-11-24/25), symbols H1–H9 on the root sheet.

| Ref | Position (x, y) | Size | Footprint |
|---|---|---|---|
| H1 | (−87.5, −66.25) corner | M3, Ø3.2 | `tiramisu-footprints:MountingHole_3.2mm_M3_NPTH_KeepOut7mm` |
| H2 | (+91.5, −66.25) corner | M3 | same |
| H3 | (−87.5, +81.75) corner | M3 | same |
| H4 | (+91.5, +81.75) corner | M3 | same |
| H5 | (4.25, −66.25) bottom middle | M3 | same |
| H6 | (4.25, +81.75) top middle | M3 | same |
| H7 | (−87.5, −8.5) left middle | M3 | same |
| H8 | (+91.5, −8.5) right middle | M3 | same |
| H9 | (4.25, −8.5) centre support, a cell centre | M2, Ø2.2 | `tiramisu-footprints:MountingHole_2.2mm_M2_NPTH_KeepOut5mm` |

  - USB-C holes: the top edge has three holes, H3, H6 and H4. H3 and H4 stay at the corners: H4 is a rig datum with H1, and the corner positions feed the outline and plate figures. Move H6 to one side of J1, ≤15 mm from it (est.). The other side also needs a hole ≤15 mm away (est.).
    - Developer to decide: (a) the nearer corner hole, if the strip layout puts J1 that close to the H3 or H4 corner; or (b) a tenth M3 hole, H10. Option (b) changes the 9-hole decision: add its symbol on the root sheet, then Update PCB.
    - Write the chosen refs and positions in the table.
    - Plug forces on J1 (HRO TYPE-C-31-M-12 drawing, note 3): insertion 0.5–2.0 kgf, removal 0.8–2.0 kgf (≈5–20 N).
  - Keep-outs are built into the footprints, on all copper layers: no tracks, vias, pads, pours or other footprints. They are Ø7 mm for M3 (use Ø8 with an ISO 7089 washer) and Ø5 mm for M2. Courtyards are on both sides: Ø7.5 mm for M3 and Ø5.5 mm for M2.
  - Hardware is nylon or acetal: M3 pan heads into unplated-brass heat-set inserts at the edge holes. H9 is an M2 nylon cheese head (Ø3.8 × 1.3 mm) into a plastic post (≤Ø4 mm) or a nylon nut; nothing metal under the array.
  - The M3 pan heads sit on L1: the footprint's F.Fab circle is Ø5.6 mm, and the B.Fab Ø6 mm circle is the case boss. An ISO 7045 M3 pan head is up to 2.4 mm tall and Ø5.6 mm (est.; DIN 7985 heads are Ø6.0 mm; nylon heads are often 2.1–2.4 mm). That is taller than the ≈2.0–2.3 mm under the glass.
    - Stop the glass outline ≥0.5 mm (est.) short of every head circle, leaving Ø6.6 mm clear around H1–H8. If the glass must reach further, Developer to decide: a case lid that clears the heads, or those screws inserted from L4.
    - H9's 1.3 mm cheese head is not affected.
    - Fix the glass outline together with the final outline (§14).
  - H9's cell: its 1 kΩ, 22 nF and 100 nF cannot stay at the cell centre. Put them in three of the cell's four axis arms, toward the edge midpoints. Each part sits between the hole and the 4.0 mm die rule: outside the Ø5 mm copper keep-out and the Ø5.5 mm courtyard (r 2.75 mm, both sides). Allowed centre distance r from the cell centre (KiCad courtyards 0402 ±0.91 × ±0.46 mm, 0201 ±0.70 × ±0.35 mm; geometry re-checked 2026-11-26):
    - Use maximum bodies here, as everywhere (§5): 0402 1.05 × 0.55 mm, 0201 0.70 × 0.40 mm.
    - 22 nF 0402: no position is both DRC-clean and ≥4.0 mm from the dies. Radial, the die rule allows r ≤3.28 mm but the courtyard needs r ≥3.66 mm. Tangential, it allows r ≤2.52 mm against ≥3.21 mm. Only the nominal 1.00 × 0.50 mm body fits, radially at r 3.66–3.99 mm, with its edge exactly 4.00 mm from two dies. Developer to decide (§14): (a) put it in a neighbouring cell's keep-in on the same Y*_RAW run, as the one extra 0402 there (§5); (b) accept the nominal body, radial at r 3.66–3.99 mm; or (c) change H9's position or keep-out.
    - 1 kΩ and 100 nF 0201: radial r 3.45–3.99 mm, or tangential r 3.10–3.16 mm. The 4 mm rule binds only the 100 nF; the 1 kΩ follows it for margin.
    - Radial parts must lie exactly on the axis, rotated exactly radially. A radial 0201 at maximum body is ≈4.05–4.08 mm from two dies, so it tolerates only ≈0.05 mm of lateral offset (est.).
    - Toward the diagonals nothing may go beyond 2.0 mm. Here that is inside the keep-out, so nothing goes on a diagonal.
    - Check with the 4 mm script (§13) and the courtyard DRC.
  - Plate model with these supports (2026-11-24; FR4 1.6 mm, 20 GPa est., own weight 35 Pa): sag ≤4.3 µm, 0.6 µm rms bending across the dies, worst 26 µm per 1 N anywhere over the array. For comparison, 4 corner holes only: 97 µm sag and 153 µm/N; 8 edge holes + 4 inner supports: 1.5 µm and 15 µm/N.
  - Flatness: the sensor tops are only 1.02 mm under the glass (E§9). IPC-6012 allows 0.75 % bow and twist on SMT boards, ≈1.4 mm over 189 mm (est., standard not in the project), so the bare board cannot hold that gap alone.
    - The case sets flatness: the nine bosses coplanar to ≤0.1 mm (est.), and the glass carried by the case, never resting on board parts.
    - Balance the copper between L1 and L4 in the strip: match a large L4 pour with an L1 GND pour stitched to L3 (est.).
    - Measure bow and twist on arrival, before screwing the board down. After assembly, re-check the glass gap at the array corners.
- Rig datum (gantry tray and pogo block, §10):
  - H1 is the primary datum: a round pin, and the origin of the 2.54 mm test-pad grid.
  - H4 is the secondary datum: a diamond or slotted pin that sets rotation only.
  - The H1→H4 offset (179.0, 148.0) is not a multiple of 2.54 mm, so dimension the grid and the probe positions from H1 alone.
  - JLC holes are +0.13/−0.08 mm in size and ±0.075 mm in position, so a Ø3.2 hole finishes at 3.12–3.33 mm. Make the datum pins ≤Ø3.10 mm and non-magnetic (brass or PEEK, §11), and push the board against them in one direction.
  - If the final outline moves H1 or H4 (the smallest outline puts H1 at x −81.5 and H4 at x +87.0), re-derive the offset and the grid.

## 3. Layer use
- "The array" in these rules = the lattice box plus one pitch (8.5 mm, est.) all round: x −85…+85, y −63.75…+55.25. It holds every die, every cell centre (x −72.25…+80.75, y −59.5…+42.5) and every mux. Strip pours start at y +55.25. The side and bottom margins lie between the box and the board edge.
- **L1 (top):**
  - The 247 Hall sensors, all in the same orientation.
  - The nine array temperature sensors, their 1-Wire lines and their 3V3D feed (§5).
  - The S-bus trunk (§7). Inside the array an L1 S-bus run goes only along y, in a tine gap over its L2 GND strip. A strip cannot cross a tine, so x runs go in the strip; §7 covers an unavoidable x run inside the array.
  - No pours inside the array, and parts ≤1.0 mm high.
  - In the strip, L1 tracks reference L2 (0.10 mm below), not L3. An L1 track with fast edges (crystal, USB, JTAG TCK, UART, TIMING/SYNC/SOLVER_BUSY, the INJ PWM, LED drive) never crosses a boundary between L2 GND and a 3V3D or 1V2 island or the 3V3A spine. Route those nets on L4 over L3 instead. If a crossing cannot be avoided, put a 100 nF 0201/0402 from the island (or spine) to GND within ≈1 mm of the crossing (est.).
  - Exempt: DC nets (the 3V3D tree, §5) and the 1-WIRE0–9 lines (≈0.3 µs rise, E§11). They may cross the spine on L1 into the array, at 90°. The S-bus follows §7.
- **L2: 3V3A comb under the array** (Developer, 2026-11-25):
  - A spine in the strip, and one ≈1–2 mm tine under each sensor column (19 tines), centred on the column x.
  - Spine ≥3 mm wide (stricter than the §4 POWER minimum), spanning all 19 tines (x −76.5…+76.5, ≈153 mm). Feed it once, near its middle (x ≈ 0), from the 3V3A star point (§8), by a POWER-class trunk if the star 10 µF is not right there. At the 256 mA worst 3V3A load (E§4) it drops ≈2 mV end to end. A 1.0 mm spine fed from one end would drop ≈22 mV (≈0.7 % of 3.3 V, a column-dependent ratiometric error against VREFH and the trim taken at the star). Static figures, 15 µm Cu at ≈1.15 mΩ/sq (est.).
  - Tines ≥1.0 mm wide everywhere, after anti-pads (POWER class, §4). A 1.0 mm tine drops ≈0.8 mV to its far sensor (13 sensors at the 1.0 mA design bound, E§4, est.): negligible.
  - Tines join only at the spine. Their far ends are never connected by a bar, pour or trace: closed loops carry eddy currents and lag the pen field (E§10.E: ≈4.4 µs with one solid plane, ≈9 µs if the comb closes).
  - Vias onto a tine (3V3A only; 0.20/0.45, tented, never in a pad, §4):
    - Each Hall sensor's VDD (pin 1): one via under the body, centred between the pad rows (the stock SOT-23-3 pad inner edges are 0.95 mm apart). An L4 trace from it feeds the cell's 100 nF at the cell centre. The cell centre is 4.25 mm off the tine, above a GND strip, so the 100 nF cannot drop onto the tine where it sits. Where a mux covers the sensor's L4 side, give the 100 nF its own tine via outside the mux footprint (§5).
    - Keep the VDD via → 100 nF → GND via loop short. Above ≈100 kHz the comb puts all 247 capacitors in parallel, and the ≈1–5 nH via loop sets the HF impedance (resonance 8–24 MHz, E Part B F1-03, est.).
    - One via per mux for VCC pin 24 and the 3V3A ends of its 1 µF + 100 nF. Pin 24 lies off the tine, so run a ≥0.25 mm L4 stub (POWER single-part branch, §4) from pin 24 past the capacitors' 3V3A pads to that via. Capacitor placement and GND vias are in §5.
    - The 3V3A tops of U17's reference dividers, R228 (VHALF) and R226 (BOARD_ID).
  - Every other via sits in a tine gap with its anti-pad fully clear of the tine: sensor OUT and GND, cell RC GND, mux GND and signal pins, S-bus, 1-Wire and 3V3D. The M601Z temperature sensors and their 100 nF are on 3V3D: never via them to a tine (§5).
    - A 0.45 mm via with 0.20 mm plane clearance cuts a 0.85 mm hole (est.). Its centre must therefore be ≥0.93 mm from the column x beside a 1.0 mm tine, or ≥1.43 mm beside a 2.0 mm tine.
    - Take each sensor's OUT (pin 2) and GND (pin 3) vias out beyond the pads' outer ends, away from the column centreline.
  - Sensor OUT: run it short from its via to the 1 kΩ at the cell centre (≈6–9 mm, est., §4), with no other part or branch on the net. The 22 nF goes only after the 1 kΩ (SC4702 DS §9.1: COUT ≤470 pF).
  - Feed each mux only from its tine. A second 3V3A trace from the strip to a tine-fed mux closes a loop with the comb (§11).
  - GND strips in the tine gaps, only under L1 S-bus runs, never as a fill. Centre each strip under its run and take it ≥0.4 mm past each outer trace edge (the return current stays within ≈3 × the 0.10 mm L1–L2 height, est.). That is ≈2.0–2.5 mm under the five-track trunk (1.143 mm wide at 0.127 / 0.127) and ≈1.0 mm under a single track. Leave the rest of each ≈6.5–7.5 mm gap empty on L2: a whole gap filled with GND and stitched to L3 acts as a second plane under the array and raises the eddy lag from ≈4.4 µs toward ≈9 µs (E§10.E, est.).
    - Stitch each strip to L3 at its strip-side end, beside every S-bus layer-change via (§7), and at least once per cell (≤8.5 mm, est.), off the L4 cell-centre parts.
    - Where H9's Ø5 keep-out (x 1.75…6.75 around y −8.5) cuts a strip, stitch both pieces at the cut.
    - The L1 1-Wire lines and the 3V3D tree (§5) need no strip: they reference L3.
  - In the strip, L2 is GND with 3V3D and 1V2 islands at U1 (LQFP-100 on L4, no exposed pad):
    - 1V2: one island under the package body, inside the pad ring. Each VDD_SOC pin (7, 17, 20, 44, 57, 69, 83, 94) reaches it by one via just inside the ring, next to that pin's 100 nF. Bring the core-LDO trunk to the island on L4 and via up. Never run the trunk on L2 through the 3V3D island or the GND at pins 36–75.
    - 3V3D: an island outside the pad ring along pins 1–35 and 76–100 (VIO_B00 9, 15, 85, 96; RESETN 26; VPMC 31), joined to LDO-D's output.
    - L2 stays GND outside the ring along pins 36–75. This covers the ADC corner (VIO_ADC 42/55, on 3V3A through R17; PB00–PB15; VREFL 64; VREFH 65; VANA 67), USBVBUS 68, VPLL 71 (fed from 3V3D through R33 by an L4 trace), USB 72/73 and the crystal 74/75. L2 is also GND under J1, D2, U19 and FL1 and under Y1, C23, C24 and R341 (§8, §9).
    - VSS and decoupler GND vias pass through the islands with anti-pads.
    - Pull the 3V3D and 1V2 islands and the 3V3A spine back ≥1 mm (est.) from Edge.Cuts, inside GND copper.
    - Keep the islands round U1. Never extend them toward the array: copper near the dies adds eddy lag (E§10.E).
  - No per-group cuttable necks (decided 2026-11-25).
- **L3:** solid GND, one GND net for everything, unbroken under the USB pair, the Z nets and the S-bus. No slots.
- **L4 (bottom):**
  - Every other part: the per-cell RC stacks, the 16 muxes under the array, the whole electronics strip and all test pads (§10).
  - The Z nets.
  - No pours inside the array.
- **Pours and stitching:**
  - Strip (y ≥ +55.25): pour GND on L1 and L4 around the parts. Stitch the pours to L3, and to L2 wherever L2 is GND (avoid the 3V3D and 1V2 islands and the spine). The thermal model assumes 70–95 % copper fill outside the array (E§10.G). Zone clearances (≥0.45 mm to the USB pair) and thermal reliefs follow §4 and §9. Pours stay out of the hole keep-outs.
  - Put a GND via fence along the strip's board edges and round J1, at ≤5 mm pitch (≈λ/20 at 1.5 GHz in FR4, est.), for FCC 15B Class B (E§1).
  - Side and bottom margins (between the array box and the board edge): no pour on L1, L2 or L4, and no GND ring trace; L3 covers them. A margin pour joined to the strip pour would ring the array (§11).
  - Developer to decide on the margins:
    - (a) keep them bare (default);
    - (b) GND pours on L1/L4 in the margins (and on L2, clear of every tine end), broken by at least one gap so no closed ring forms round the array. This brings the margins nearer the 70–95 % fill the thermal model assumes (E§10.G).
- **KiCad implementation (§11):**
  - L2: draw the spine, the 19 tines and every GND strip as tracks. If zones are used instead, give each tine, the spine and each strip a zone of its own, and never draw one 3V3A or GND zone across the array. A strip drawn as a zone needs a stitching via in each piece (e.g. both sides of H9's keep-out), or island removal deletes it.
  - Strip GND zones: the L2 zone ends at the spine, with clearance. The L1 and L4 zones cover only the strip (y ≥ +55.25), never the whole board, which would also fill the margins and close a ring round the array.
  - Safeguard: a rule area over the array box with only the copper-pour keep-out ticked (copperpour not_allowed). Put it on F.Cu and B.Cu, and on In1.Cu only if the comb and strips are tracks. If any comb or strip part is a zone, leave In1.Cu out.
  - L3: one GND zone over the whole board outline. The hole keep-outs void it by themselves.
  - Island removal "Always" (the KiCad default) on every zone.
  - After the final fill, inspect F.Cu, In1.Cu and B.Cu over the array and round it (§13):
    - In1.Cu shows only the tines, the spine and the GND strips.
    - F.Cu and B.Cu show only tracks and pads.
    - No zone fill, no unconnected copper, and no pour in the margins.

## 4. Track, gap and via sizes (create as KiCad net classes before routing)

| Class | Nets | Track / gap (mm) | Rules |
|---|---|---|---|
| Z | /Multiplexers/Z_A … Z_P | 0.10 / 0.20 | L4 only, so no vias anywhere (both ends, mux pin 1 and the 100 Ω, are on L4); ≥2 mm from parallel S-bus runs; ≥5 mm from the USB pair and the crystal (Y1 and the nets Net-(U1-XTALI), Net-(U1-XTALO) and Net-(C24-Pad2); exception at U1 below); ≤5 fF to any asynchronous signal (L4 rule below) |
| SBUS | /Multiplexers/S0–S3, ~{E} | 0.127 / 0.127 | Trunk order S0, S1, S3, S2, E̅; continuous GND under (L2 strips); ≥2 mm from parallel Z |
| SENSOR | The 247 sensor OUT nets, global (no sheet path): Y0A…Y15O, Y0P–Y3P, Y5P–Y7P (there is no Y4P or Y8P–Y15P net) | 0.127 / 0.127 | Inside the cell, no branches: SC4702 pin 2 (L1) → via → its 1 kΩ at the cell centre on L4 (≈6–9 mm, est.). This keeps the OUT load far below the sensor's ≤470 pF (E§3) |
| SENSOR_RAW | /Multiplexers/Y*_RAW (251 nets: the 1 kΩ / 22 nF node → mux Yn) | 0.127 / 0.127 | L4 (both ends are on L4), from the cell's 22 nF to its mux input, around the cell-centre parts, no pours. These nets leave the cell by design: ≈30–36 mm in a 4 × 4 group, and up to ≈65–70 mm if the bottom row shares one mux (E§6) (est.). No length limit (≈0.1 pF/mm against 22 nF, est.): report the longest. U17's reference channels have no cell: Y4P_RAW (R342 0 Ω to GND, C612 DNP), Y12P_RAW (INJ, R287 / C331), Y13P_RAW (VHALF, R273 / C317) and Y15P_RAW (BOARD_ID, R274 / C318). Put their RC beside U17 and keep these four short |
| ADC_IN | /Processor/ADC*_IN* (16 nets: R1–R16 pin 2 → C1–C16 → U1 PB00–PB15) | 0.15 / 0.15 | Each ≤3 mm and identical on all 16 (§6), checked by a DRC length rule (below). Report the 16 lengths with the Z lengths |
| USB | /Power and Interface/USBC_D+, USBC_D-, USB_D+, USB_D- | 0.15 / 0.15 pair | 89.8 Ω differential on L4 over unbroken L3; §9. Skew, length and the ≥0.45 mm spacing are custom DRC rules (below) |
| POWER_IN | VBUS_IN, connector VBUS (Net-(D2-K)), 5V, LDO-A input (LDOA_IN) | ≥0.8 / 0.2, or pour | Carries up to the 1.27 A current limit |
| POWER | 3V3D, 3V3A spine and trunks, 1V2 | ≥0.5 outer, ≥1.0 on the 15 µm inner layers, or pour / 0.15 | Single-part branches ≥0.25; the class width is only the routing default (below) |
| Default | everything else (UART, JTAG, BOOT, LEDs, buttons, 1-Wire, TIMING/SYNC, INJ, dividers) | 0.15 / 0.15 | |

- Z at U1: on the same LQFP side, PB00 (pin 63, Z_A's ADC_IN) is 4.5 mm centre to centre (4.2 mm pad to pad) from USB_D+ (pin 72) and 5.5 mm from XTALI (pin 74). PB01 (pin 62) is 5.0 mm from pin 72.
  - Escape R1/C1 and Z_A toward pin 62, and the USB pair and the crystal toward pin 75, in opposite directions. The pin 64–71 parts (VREFL, VREFH, VANA, USBVBUS, VDD_SOC, VPLL) go between them.
  - Within the ≤3 mm ADC_IN segment the package sets the distance; from R1 on, the Z_A net keeps the full 5 mm (§6).
- Asynchronous signals (not timed by the scan), and the static or scan-synchronous nets that need only the class rules, are listed in §6.
  - The ≤5 fF limit as geometry (≈0.2 fF/mm for 0.10 mm tracks 2 mm apart over the 0.10 mm prepreg, est.): on L4, keep ≥2 mm gap and ≤20 mm of parallel run per Z net, summed over all asynchronous nets (§6). Closer only where the other net meets the Z at 90°, with no parallel run. The USB pair and the crystal keep their ≥5 mm.
  - On the other layers the solid L3 shields Z, so no extra rule applies. Keep L3 unbroken under every Z (§3).
  - 1-Wire stays on L1 inside the array (§5). Where it drops to L4 in the strip, it follows the L4 rule.
- Current capacity (IPC-2221, +10 °C, est.): 0.8 mm on 35 µm outer ≈2.0 A; 0.5 mm outer ≈1.45 A; 1.0 mm on 15 µm inner ≈0.65 A. The worst loads are 3V3A 256 mA, 3V3D 215 mA, 1V2 160 mA, and the input path ≤0.5 A with a 1.27 A limit (E§4).
- 1V2 drop budget: R306 senses 1V2 at U21, so all copper from U21 pin 1 to the MCU-end 4.7 µF and the eight VDD_SOC pins comes out of the 27 mV core margin (worst LDO output 1.177 V against the MCU's 1.150 V minimum, E§4/E§13).
  - Keep that path ≤30 mΩ including vias, ≤5 mV at 160 mA (est.; the same limit as §8).
  - Rough figures (est.): 0.5 mm on 35 µm ≈1.0 mΩ/mm; 1.0 mm on 15 µm ≈1.15 mΩ/mm; one 0.20 mm via ≈2.4 mΩ, one 0.3 mm via ≈1.6 mΩ. Use parallel vias at each layer change.
  - After routing, compute the path resistance and report it with the Z lengths (§13).
- Vias: 0.20 mm drill / 0.45 mm pad, tented, never in pads (regulator and eFuse thermal pads: vias around them, not in them).
  - At JLC, 0.20 mm is the preferred minimum hole and costs nothing extra with a ≥0.45 mm pad. Holes of 0.10/0.15 mm, and 0.20/0.25 mm holes with a pad under 0.45 mm, cost more (capabilities page, Min. via hole notes ② and ③).
  - Never let a via pad drop below 0.45 mm, and select the matching via option at order. 0.3 / 0.6 mm is optional for power paths outside the array.
- Via current and count (IPC-2221, +10 °C, est.; JLC average hole plating 18 µm, confirm at order): one 0.20 mm via carries ≈0.5 A (internal rating) to ≈1 A (external) and is ≈2.4 mΩ through 1.6 mm. A 0.3 mm via carries ≈0.7–1.4 A.
  - Run VBUS → U18 → 5V → the LDO inputs on L4, as pours, with no layer change where possible.
  - Each POWER_IN layer change: ≥3 vias of 0.20 mm (≈1.6 A against the 1.27 A limit) or ≥2 of 0.3 / 0.6 mm.
  - Each layer change of the 3V3D, 3V3A (U22 → star point → L2 spine) and 1V2 trunks: ≥2 vias. One would carry the worst 256 mA; two add redundancy and lower the inductance.
  - Single-part branches and the per-sensor VDD drops to the tines: one via.
- GND vias: give every decoupling and filter capacitor's GND pad its own via, ≤0.5 mm from the pad, joined by a short trace (TPS2553 §9.4.1).
  - Use ≥2 vias for TVS D1 and D2, for the eFuse input and output capacitors and the regulator capacitors, and for each regulator's and the eFuse's GND return to L3.
  - U19: one via beside each GND pad (3 and 8), never in the pad (TPD4E05U06 layout example; E§15 m4).
- Antipads: every via passes through L2 and L3. Set the L2/L3 zone clearance to 0.2 mm.
  - Leave ≥0.2 mm of plane copper between neighbouring antipads, so a via row never slots L3. With 0.45 mm pads, that means centres ≥1.05 mm apart (est.).
  - No via row alongside the USB pair or a Z run: its antipads would cut the L3 return path beside the track.
  - On L2, put every via that is not 3V3A in a tine gap (§3), not in a tine. If one must cross a tine, leave ≥0.5 mm of tine copper on each side of its antipad (≥1.0 mm in total, est.).
- JLC multilayer 1 oz minimums (capabilities page, checked 2026-11; check again at order). Every class above has margin.
  - Track / gap 0.09 / 0.09, built to ±20 % (a 0.10 Z track ends up 0.08–0.12). Pad to track 0.1. SMD pad to pad, different nets, 0.15.
  - Via 0.15 hole / 0.25 pad, with the pad ≥0.1 larger than the hole (0.15 preferred). Via hole to hole 0.2; via hole to track 0.2; inner-layer via hole to copper 0.2.
  - PTH hole to track ≥0.28 (0.35 recommended); inner-layer PTH hole to copper 0.3; PTH annular ring 0.15 minimum, 0.20 recommended. NPTH ≥0.5.
  - Copper ≥0.2 from a routed edge. Silk line ≥0.15, text ≥1.0 mm high, pad to silk 0.15. Mask is imaged 1:1 (expansion 0); mask bridge 0.10 (0.13 for black or white mask).
- Board Setup still has KiCad's defaults (tiramisu-prod-pcb.kicad_pro): min track 0.2, min via 0.5, min hole 0.3, min clearance 0, text 0.8 / 0.08, and only a Default class of 0.2 / 0.2 with 0.6 / 0.3 vias. DRC would flag the Z, SBUS, SENSOR, USB and Default classes and every 0.45 / 0.20 via. Before routing, set:
  - Constraints: min clearance 0.1; min track and min connection 0.09; min via diameter 0.45 and min through-hole 0.20, so DRC also catches vias that cost extra; min annular ring 0.1; min silk clearance 0.15; min text 1.0 high / 0.15 thick; solder-mask expansion 0 and minimum mask web 0.10. Keep copper-to-edge 0.5, hole clearance 0.25 and hole-to-hole 0.25.
  - Defaults: silk line width 0.15 (now 0.1); silk text 1.0 / 0.15 (now 1.0 / 0.1). Predefined vias 0.45 / 0.20 and 0.6 / 0.3.
  - Net classes per the table. Edit the existing Default class to 0.15 / 0.15 with 0.45 / 0.20 vias.
  - Violation severity: set missing courtyard from 'ignore' to 'error'. The hole keep-outs and the probe spacing rely on courtyards, and courtyard overlap is already an error.
- Net-class patterns: none exist yet (`netclass_patterns` is empty). KiCad matches each pattern against the whole net name. Nets named by a local or hierarchical label carry their sheet path; global labels and power symbols do not. A bare `USB_D*` matches nothing, and the pair then silently stays in Default, losing the §9 spacing and skew rules.
  - Z: `/Multiplexers/Z_*`. SBUS: `/Multiplexers/S?` and `/Multiplexers/~{E}`.
  - SENSOR: `Y*` (no other net starts with Y). SENSOR_RAW: `/Multiplexers/Y*_RAW`. ADC_IN: `/Processor/ADC*_IN*`.
  - USB: `/Power and Interface/USB*_D*` (USBVBUS does not match).
  - POWER_IN: `VBUS_IN`, `Net-(D2-K)`, `5V`, `/Power and Interface/LDOA_IN`. POWER: `3V3D`, `3V3A`, `1V2`.
  - After Update PCB, check each class's net count in Board Setup: Z 16, SBUS 5, SENSOR 247, SENSOR_RAW 251, ADC_IN 16, USB 4, POWER_IN 4, POWER 3.
  - Net-(D2-K) (the connector VBUS; VBUS_CONN was not added, E§15 A17) is a KiCad auto-name: it changes if D2 is renumbered or rewired, so re-check it after any re-annotation. LDOA_IN, LDOA_EN and ~{FAULT} are named by labels on the power sheet (2026-11-27).
- Class widths are only routing defaults, and DRC does not check them. 3V3A (556 pads), 3V3D and 1V2 are each one net, so the POWER class cannot tell a trunk from a stub.
  - Set the POWER width to 0.5. Route the per-sensor and per-mux 3V3A stubs (pad → tine via) and the other single-part branches at ≥0.25 as a width override.
  - Add a custom rule track_width min 0.2 on POWER and POWER_IN. That floor allows the necks into small pads: 0201 ≤0.20, WSON 0.375 × 0.4, J1 VBUS 0.6.
  - Check the ≥0.25 branches and the ≥0.5 / ≥0.8 / ≥1.0 trunks by eye.
- Custom DRC rules (.kicad_dru; create them with the classes, E§15 m5):
  - USB: diff pair 0.15 / 0.15; skew ≤0.15; length ≤30; uncoupled ≤≈2 mm (est.). The project already treats skew and uncoupled length as errors.
  - USB ≥0.45 mm to all non-USB copper, zones included (§9). This is a separate rule, not the class clearance, which also applies between D+ and D−. It cannot hold at the 0.5 mm-pitch pads: J1 B7/B6 sit 0.2 mm from A5 (CC1) and A8 (SBU1); U19 pads 2/9 sit 0.2 mm from GND pads 3/8; U1 pins 72/73 sit beside pins 71 (VPLL) and 74 (XTALI). Exempt those footprints' pads, so the rule applies from the fan-out on. FL1 needs no exemption, since all its pads are USB nets.
  - Z: tracks on B.Cu only and no vias. ≥5 mm to the USB class, Y1's pads and the crystal nets Net-(U1-XTALI), Net-(U1-XTALO) and Net-(C24-Pad2) (all on L4). The Z ≥2 mm from the L1 S-bus is a plan-view distance that DRC cannot check across layers: check it by script or by eye. An optional L4 Z-to-SBUS clearance covers the drops to the muxes.
  - ADC_IN: length ≤3 mm, e.g. (rule ADC_IN_len (condition "A.NetClass == 'ADC_IN'") (constraint length (max 3mm))).
  - Plated holes (J1's four SH slots): hole_clearance 0.3 on all layers. The 0.25 default covers neither JLC's PTH-to-track 0.28 (0.35 recommended) nor its inner-layer PTH-to-copper 0.3.
  - Via to SMD pad, any net: physical_clearance ≥0.15. This makes "never in pads" checkable; the gap leaves a mask dam, and a trace joins the via to the pad.
- Zones: clearance 0.2 (≥0.45 to the USB pair, rule above); solid fill with minimum width 0.2 (JLC's 0.25 applies to hatched fills).
  - Thermal reliefs on every 0201, 0402 and 0603 pad inside a pour (strip only), never solid, so the parts do not tombstone: spoke 0.2, gap 0.2, ≥2 resolved spokes (est.). KiCad's default 0.5 / 0.5 relief is wider than an 0201 pad and acts as solid.
  - J1's SH (shell) PTH pads: reliefs on every layer, 4 spokes ≥0.4 mm, so the L3 plane does not soak up the heat when the THT joints are soldered.
- Exposed pads, all GND, connected solid (the footprints' zone_connect 2; keep it): WSON-6 pad 7 of U18 and U20–U22, and M601Z pad 9.
  - Bridge pad 7 straight across the 0.2 mm gap to its GND pin: pin 3 on the LDOs, pin 5 on the eFuse (TPS2553: "connect PowerPAD to GND pin externally"). Then run it wide and short into the GND pour (TPS2553 §9.4.1; TLV759P: "large area GND plane").
  - The eFuse gets a GND pour around it like the regulators' (§8; size est.).
  - Thermal vias go around the package, ≥0.15 mm from the pad and within ≈2 mm of the outline (est.), never in the pad: a via in the pad wicks solder (TLV759P §10.1).
  - In the array (no pours), M601Z pad 9 joins GND by a short track to a via beside it.
- 0201 / 0402 pads (tombstoning; general SMT practice, est.):
  - Connect both ends alike, with the same track width and length on each end. Never a bare track on one end and a pour on the other.
  - A track entering a pad is at most half the pad edge: 0201 (0.46 × 0.40 pad) ≤0.20 mm; 0402 (0.56 × 0.62) ≤0.30 mm. POWER branches (≥0.25) neck to 0.20 for the last ≈0.3 mm into an 0201 pad, e.g. the 0201 100 nF on 3V3A (C351, C54) and on 3V3D (C602).
  - Per-cell 100 nF: its 3V3A via (to the L2 tine) and its GND via (to L3) each join it through a short necked track (≈0.2–0.3 mm, est.).
  - Teardrops: none on 0201 / 0402 pads, or check that both ends of each chip got the same one (td_onsmdpad = true is KiCad's default, not a choice).

## 5. Sensor array placement
- Array order (est.; by script where possible, and lock each step before the next): (1) the outline and holes, H9 included (§2); (2) the 247 Hall sensors on the lattice, from `sensor_map.csv`; (3) the nine M601Z and C602–C610 on L1 (Temperature sensors, below); (4) after Q6, the 16 muxes at their sites, then each mux's 1 µF + 100 nF (Muxes, below); (5) U17's special-channel parts; (6) the 247 cell stacks by script from connectivity, then by hand H9's cell (§2), the cells round each mux and the nine M601Z cells; (7) the 4 mm script (§13) and the courtyard DRC. Then route, Z corridors first (§6).
- Lattice 19 × 13, pitch 8.5 mm: x = −76.5 + 8.5·i (i 0…18), y = −55.25 + 8.5·j (j 0…12). Array centre (0, −4.25).
- Each lattice point is a sensor's footprint origin. For `Package_TO_SOT_SMD:SOT-23-3` the origin is the body centre, which is the Hall element (SC470X DS Rev.A1.2 p.11; E Part C). Place every origin exactly on its lattice point by script. These are the "dies" of the 4 mm rule.
- All 247 sit on L1 (F.Cu) at one rotation, a multiple of 90°, never flipped to B.Cu. The field sign is set by the marked face, so a flipped part inverts its sign against board ID code 1 ("N-positive", E§6).
  - Choose the rotation once and record it here before placement. Suggested: 180°, which turns pads 1/2 (VDD, OUT) to +x, toward the cell centre (est.).
  - Check the rotation and pin 1 once in JLC's placement preview.
- The cell centre (x + 4.25, y − 4.25) belongs to the sensor at (x, y). Its three parts sit there on L4: 1.00 kΩ 0201, 22 nF 0402 and 100 nF 0201.
  - Use one arrangement and rotation (multiples of 90°) of the three parts in every cell, so the placement script repeats one pattern and JLC's AOI sees one pattern per part. Exceptions only where this section names them: H9's cell (§2), the four cells around each mux, and the cells that also hold mux or U17 capacitors.
- Capacitors stay ≥4 mm in-plane from every die (nickel is magnetic). A cell centre is 6.01 mm from its four dies, so every capacitor body stays inside a keep-in disc of r 2.01 mm about it, or along the cell's axes beyond it (§2, H9).
  - Check with maximum body sizes, not nominal: 0402 1.05 × 0.55 mm (FH 22 nF, Samsung 1 µF), 0201 0.70 × 0.40 mm (CCTC 100 nF).
  - Any orientation: an 0402 centre ≤1.41 mm from the cell centre, an 0201 ≤1.60 mm (est.; nominal bodies give 1.45 / 1.67 mm, E Part B F1-03).
  - Along a cell axis (toward the midpoint between two dies): 0402 radial (length along the axis) to a centre 3.28 mm, tangential 2.52 mm; 0201 radial with no limit inside the cell, tangential 3.16 mm (est.).
  - Toward the diagonals nothing may go beyond 2.0 mm. No 0402 at an axis midpoint between two dies: it is only 4.25 mm from both, which leaves ≤0.25 mm for a body (E Part B F2-05).
  - Resistors are not MLCCs: the 4 mm rule does not apply to them (E Part B F1-01).
  - The 4 mm script (§13) must use these maximum bodies.
- GND returns in the array: every GND pad gets its own through-via at the pad.
  - Each Hall sensor's GND pin (L1 to L3): the via goes in the tine gap, never through a 3V3A tine.
  - The GND end of each cell's 22 nF and 100 nF (L4).
  - Each mux's pin 12, and the GND ends of its 1 µF + 100 nF. Pin 12 is at the far end of the TSSOP-24 from pin 24, so this loop closes through L3.
  - Only non-GND through-vias cut L3: the sensor VDD and 100 nF vias to the tines, the sensor OUT vias (L1 to L4) and the S-bus vias at the muxes. Set the L3 GND zone clearance to 0.20 mm (anti-pad Ø0.85) and its minimum width to 0.20 mm (est.); KiCad's default 0.5 mm gives Ø1.45 anti-pads.
  - Beside Z routes keep these vias ≥1.05 mm apart centre to centre (est.), so the copper web between anti-pads survives the fill and L3 never turns into slots. Check the filled L3 for merged anti-pads (§13).
- Which sensor goes to which mux input comes from `sensor_map.csv` (still to generate). Never place from the schematic drawing, which is raster order.
  - Build `sensor_map.csv` from net names, never from component-class numbers. Each sensor's OUT is the global net Y<n><mux> (e.g. Y1A: U39.2 → R34.2); the mux side is /Multiplexers/Y<n><mux>_RAW (R34.1 → C58 + U2.8).
  - Classes cover only the sensor and its 100 nF; the 1.00 kΩ and the 22 nF have none (E Part C m37), so a class-based repeat layout would leave out the 494 RC parts. Either give each 1 kΩ and 22 nF its cell's class first, or script-place them from connectivity: sensor → OUT net → 1 kΩ → _RAW net → 22 nF → cell centre. Y4P_RAW has no sensor (U17, below).
  - Run the 4 mm script (§13) after the RC parts are placed.
  - Snake rule: inside each group, consecutive Gray steps (Y = s XOR (s >> 1)) land on neighbouring sensors.
  - Groups: twelve 4 × 4 blocks Bcr (c 0…3 from the left, r 0…2 from the bottom) on PB00…PB11, in the order B00, B01, B02, B10 … B32. The bottom row and the two right-hand groups go on PB12–PB14 (assignment not fixed). The sixteenth mux on PB15 takes the seven bottom-right corner sensors (E§6).
  - Halves: Gray steps s0–s7 select only Y0–Y7 (Y = 0, 1, 3, 2, 6, 7, 5, 4), which are pins 9…2 on one long side of the 74HC4067; s8–s15 select only Y8–Y15 (12, 13, 15, 14, 10, 11, 9, 8), pins 23…16 on the other (74HC4067 Table 2).
    - Generate the map so that each group's snake covers one contiguous half of the group in s0–s7 and the other half in s8–s15.
    - Turn each mux so that its pin 2–9 side faces the s0–s7 half: its Y*_RAW runs then never cross the package. This sets the mirror; the end-to-end rule under Muxes sets the axis.
- Muxes (U2–U17, `Package_SO:TSSOP-24_4.4x7.8mm_P0.65mm`): on L4 under the array, each near its group. Get Nexperia's lead-frame material declaration before placing (E§15 Q6). Place the muxes before the RC stacks.
  - Fit (est.): the pads span ±3.60 × ±3.78 mm and the courtyard ±3.85 × ±4.03 mm (±2.45 × ±4.15 at the notch), nearly a whole 8.5 mm cell. Centre each mux under a die, between four cell centres. Developer to decide, after the one-cell trial (§14):
    - (a) Axis-aligned, which keeps every rotation a multiple of 90°. The courtyard corners come within ≈0.46 mm of the four cell centres. Keep those four cells' parts out of the quadrant facing the mux (courtyards clear, which also gives JLC's 0.4 mm chip-to-SOP spacing), in the other three quadrants and the outward axis arms, within the limits above.
    - (b) Rotated 45°. The four cell centres then lie on the footprint axes, 1.86 mm (long axis) and 2.16 mm (short axis) beyond the courtyard; put those cells' parts on the far side of their centres. Pin 24 is then ≈3.75 mm from the nearest cell centre.
  - Mux sites: never centre a mux under one of the four dies round H9's cell: (0, −4.25), (8.5, −4.25), (0, −12.75) and (8.5, −12.75). In (a) its pad corner comes ≈0.8 mm and its courtyard corner ≈0.46 mm from H9's centre; in (b) its courtyard comes ≈1.86–2.16 mm and its nearest pad ≈2.4 mm from it. All of these lie inside H9's Ø5 keep-out (r 2.5) or Ø5.5 courtyard (r 2.75).
    - Where the group allows, also avoid the four dies round an M601Z cell (Temperature sensors, below): that cell's L4 stack already has to keep its vias out from under the M601Z.
    - Block B21 (i 8–11, j 5–8) holds both H9 and the (4.25, 0) site; B22 holds the (4.25, +34.0) site. Fix the mux sites before `sensor_map.csv` sets the Gray halves (§14).
  - Decoupling: each mux's 1 µF 0402 (C50–C53, C122–C125, C194–C197, C266–C269) and 100 nF 0201 (C54–C57, C126–C129, C198–C201, C270–C273) go in the keep-in of the cell centre nearest pin 24 (VCC), beside that cell's RC stack, on a short trace from pin 24 (≤4 mm, est.). The ≥4 mm rule outranks "at the pin" (E Part B F2-05, F2-06).
    - Orient the mux so that pin 24 lands near a cell centre: in (a) its pad end is ≈0.8 mm from one (est.).
    - Each 1 µF has ≈100 electrode layers (est.), several times the nickel of a 22 nF. It adds ≈1.8 mm² of courtyard to the ≈42 % of the keep-in already used. Never put it at an axis midpoint between two dies.
  - Pins: pin 12 gets its own GND via (above). Take VCC pin 24 by a short trace to a via onto the tine above, just outside the pin-1/24 end of the footprint. Turn the pin-1/24 end (Z, VCC) toward the Z route and the pin-12/13 end (S0–S3 and E̅ on pins 10/11/13–15) toward the S-bus branch.
  - The sensor above the mux: its through-vias land inside the mux land on L4, where the 0.25 mm pad gaps leave no room for a track.
    - Put its VDD and GND vias tented under the body, between the pad rows: via centres |x| ≤1.7 mm from the mux centre (est.; the pad rows start at |x| 2.125).
    - Run its OUT on L1 to a via outside the footprint, at its displaced RC stack.
  - Prove the fit on one mux cell in the §14 trial route (courtyard against the four displaced RC stacks, pin-24 decoupling in the keep-in, the overhead sensor's vias), and run the 4 mm script (§13).
  - If Q6 reports an Alloy-42 frame, revisit the under-die position: the frame then sits ≈2.3–3.0 mm below that die (est., E Part C Q6).
- Sixteenth mux U17 (Z_P, PB15): besides the seven corner sensors (Y0–Y3, Y5–Y7) it carries channels with no sensor cell, so their parts go at U17 (E§6).
  - Pin 5 (Y4, the s7 GND reference): R342 (0 Ω 0402) from Y4P_RAW to a GND via, with the unfitted C612 (22 nF 0402) beside it. Keep both footprints: fitting 1.00 kΩ 0402 (C11702) as R342 plus C612 gives this channel the standard RC as a BOM-only change (Q5, Developer 2026-11-25).
  - Pin 19 (Y12, INJ): R287 (1.00 kΩ 0201) + C331 (22 nF 0402). C331 is the online k reference: the same part as the 247 sensor capacitors (C1532), laid out exactly like a sensor-cell RC.
  - Pin 18 (Y13, 3V3A/2): R273 + C317, fed from VHALF by R228/R229 (10.0 kΩ 0.1 %, 25 ppm/K). Place R228 and R229 side by side, in the same orientation, away from heat sources. The ratio budget is ±0.1 % plus 0.125 % for TCR mismatch over 50 K (E Part B F2-07); any temperature gradient between the two adds to it.
  - Pin 16 (Y15, board ID): R274 + C318, fed from BOARD_ID by R226/R227 (20.0 kΩ 0.1 % / 1.50 kΩ 1 %). No matching rule: the ratio error is far inside the code-1 window.
  - Dividers R226–R229: no position is set. Placing them near U17 keeps VHALF and BOARD_ID short (suggestion).
  - Pins 17 and 20–23 (Y14, Y11–Y8, spares) go straight to GND vias.
  - C317, C318, C331 and C612 go in cell-centre keep-ins, ≥4 mm in-plane from every die (E Part B F2-11). Spread them: at most one extra 0402 per keep-in, and not in the cell that holds U17's pin-24 decoupling (est.). R273, R274, R287, R342 and the dividers are resistors: no magnetic rule.
  - Turn U17's pin 2–9 side toward the corner sensors and R342/C612 (pin 5); the pin 16–23 side takes the reference parts and the spare-input GND vias.
- INJ (PA21 → R310 1.00 kΩ → INJ → C598 1 µF and R287 → U17 pin 19):
  - R310 and C598 go at PA21 in the strip, and the filtered INJ (a DC level) runs to R287/C331 at U17: placement and routing in §6 (INJ) and §7 (crossing the Z fan-in).
  - If C598 ever has to go near U17, keep it ≥4 mm from every die: it carries more nickel than a 100 nF (E Part B F2-13).
- Temperature sensors (test builds, E§11):
  - Nine on L1 at cell centres, x = −55.25 / +4.25 / +55.25 and y = −42.5 / 0 / +34.0 (U270–U278 on 1-WIRE0–8, left to right, bottom row first). Their 100 nF (C602–C610, 0201) sits beside them, radial on a cell axis: ≥4 mm from every die and ≥1.0 mm from the M601Z (JLC chip-to-QFN spacing).
    - Put each 100 nF on its cell's ±y axis, the mid-gap line between two tines, centre ≈2.8–3.99 mm from the cell centre (§15), with its GND via on the same line. On the ±x axis a via more than ≈2.8 mm from the cell centre lands on a 3V3A tine (§3).
    - This replaces E Part B F4-04's "tangential 0201 centred 1.6–1.8 mm". That placement leaves only ≈0.4–0.6 mm to the M601Z body, under JLC's 1.0 mm. Report it so that F4-04 is updated.
    - The cell's RC stack lies under the M601Z on L4, and every via is a through-via. Keep all of its vias out of the M601Z courtyard on L1 (±1.45 × ±1.13 mm, ±1.25 × ±1.25 at the ends). That covers the 22 nF and 100 nF GND vias, and the sensor OUT via if it lands at the 1 kΩ (§6).
      - Via centres go ≥1.7 mm from the cell centre along the M601Z's pad axis or ≥1.5 mm across it, and ≤≈2.8 mm in x (tine). Join them by short L4 traces.
      - On L1 inside that courtyard: only the M601Z's own pads, their tracks and the pin-5–pad-9 bridge.
  - Pads (all ten): ALERT (pin 2) and NC 4/6/7/8 stay open, as drawn. Join the thermal pad (pin 9) to GND (M601 datasheet v4.4 §4.1 note 1). The datasheet's Fig. 13.1-2 puts two Ø0.2 mm vias in the pad; the footprint leaves them out (§4: no vias in pads). On L1, bridge pin 9 to pin 5 (0.25 mm gap) and give both one GND via beside the package, in the tine gap, not in the pad.
  - The M601Z lead-frame material is not stated (E§11). Before fitting the nine array parts at 6.01 mm from four dies, check a loose part with a magnet. If it is clearly attracted, report it before placement; a weak cling may be only Ni plating.
  - The tenth (U279, 1-WIRE9 on PY01) goes on the bottom beside LDO-A (U22). Keep its package edge 1.0–1.5 mm from U22's package edge: that keeps it ≤2 mm from U22's thermal pad (E§11) and keeps JLC's 1.0 mm QFN-to-QFN spacing.
    - Put its GND pin 5 and thermal pad 9 on U22's own GND pour (the heat path it measures) by short traces and vias beside the pad, not in it. It reads the regulator board temperature for the ≥95 °C analog shutdown (test builds, E§7).
    - Its 100 nF C611 (0402 X7R, for the ≈89 °C pour, E Part B F4-05) goes on the far side from U22, ≥1.0 mm from U279, on the same pour. Keep clear of U22's input resistors R298–R300 and its FB divider (R308/R309, C343).
    - Its VDD is 3V3D, not the 3V3A beside it: route 3V3D and 1-WIRE9 to it.
  - If a mounting hole takes a site, move one cell along x. H9 at (4.25, −8.5) is the cell below the (4.25, 0) site, so there is no clash.
  - Supply (Developer 2026-11-21, E§15 Q3 option b, E§11): VDD of U270–U278, their 100 nF (C602–C610) and the 10 kΩ DQ pull-ups are on 3V3D, never 3V3A. Never via an M601Z VDD or its 100 nF to an L2 3V3A tine: the §3 tine-via rule is for the Hall sensors only.
    - Feed the nine sites with dedicated 3V3D copper from a strip 3V3D island, as an open tree: one branch per site column, x = −55.25 / +4.25 / +55.25, along y on the cell-centre line, mid-way between two tines. Each branch is ≈90–100 mm, ≈280–300 mm for the three (est.; E§11 gives ≈90–150 mm).
    - It needs no L2 GND strip under it: it is a DC net, and the strips go only under L1 S-bus runs (§3).
    - Never close the branches into a loop or ring, and never join branch ends: a closed loop under the array is an eddy loop (§11).
    - Route it on L1 beside the 1-Wire lines, so it stays off L4 with the Z nets. Plan it together with the L1 S-bus trunk.
    - Width (POWER class, §4): ≥0.5 mm where a run feeds several sites, ≥0.25 mm on the run to a single site.
    - Where it or a 1-Wire line must cross the L1 S-bus trunk, jump on L4 with two tented vias, as short as possible: between the Z runs, never along them, ≥2 mm from parallel Z (est.), clear of the RC stacks, no pours. The Z nets themselves stay on L4 with no vias in the array (§4).
    - Never feed the (4.25, −42.5) site along x across the array: an L1 x-run there crosses the S-bus y-branches.
    - H9: the x = +4.25 branch and the 1-WIRE1 line beside it, both heading for the (4.25, −42.5) site, pass H9 at (4.25, −8.5). Its Ø5 keep-out (x 1.75…6.75, y −11.0…−6.0) bars copper on every layer.
      - Detour both on L1 around one side of the keep-out, ≥0.3 mm outside it (est.).
      - In any 90° orientation the nearest pads of the four neighbouring sensors (x 0 / 8.5, y −12.75 / −4.25) stay ≈3.87 mm from H9's centre. That leaves a ≈1.37 mm band outside the keep-out, enough for 0.5 mm 3V3D + 0.15 mm gap + 0.15 mm 1-Wire with 0.15 mm to the pads (est.).
      - Keep those sensors' OUT/GND fan-out vias out of the band, including the OUT via of the sensor at (0, −4.25), which owns H9's cell.
    - This copper (the 3V3D tree and 1-WIRE0–8) ships on Sale boards too, bare where the parts come off (E§15 Q3).
- 1-Wire (test builds, E§7, E§11):
  - Each line: MCU pin → 100 Ω 0201 at the pin (open-drain, never driven high) → DQ net → M601Z pin 3, with a 10 kΩ pull-up to 3V3D on the sensor side of the 100 Ω. Any point on the DQ net works for the pull-up; beside its 100 Ω in the strip is simplest.

| Net | MCU pin | 100 Ω | 10 kΩ | Sensor |
|---|---|---|---|---|
| 1-WIRE0 | PA18 (U1.93) | R313 | R323 | U270 |
| 1-WIRE1 | PA19 (U1.92) | R314 | R324 | U271 |
| 1-WIRE2 | PA28 (U1.80) | R315 | R340 | U272 |
| 1-WIRE3 | PA29 (U1.79) | R316 | R335 | U273 |
| 1-WIRE4 | PA22 (U1.89) | R317 | R327 | U274 |
| 1-WIRE5 | PA23 (U1.88) | R318 | R328 | U275 |
| 1-WIRE6 | PA24 (U1.87) | R319 | R326 | U276 |
| 1-WIRE7 | PA10 (U1.5) | R312 | R329 | U277 |
| 1-WIRE8 | PA31 (U1.77) | R320 | R322 | U278 |
| 1-WIRE9 | PY01 (U1.40) | R321 | R325 | U279 (bottom, by LDO-A) |

  - 1-WIRE0–8 go to the nine sites left to right, bottom row first.
  - The nine array DQ lines run on L1 beside the 3V3D branches, where the solid L3 shields them from the L4 Z nets (§4). Any L4 segment follows the Z rule: ≥2 mm from parallel Z runs, crossing them at right angles (est.).
  - No length limit: the longest run (≈150 mm) rises in ≈0.3 µs against the 15 µs sample point (est., E§11).
  - Pins may be swapped for routing, but never onto PA16/PA17, PA20/PA21 or PA25–PA27. Change the schematic first (§13): the pin identifies the site in firmware (Developer, E§11).

## 6. Z nets and ADC filters
- Each Z runs Z → 100 Ω 0201 (R1–R16) → ADC pin, with the 47 pF C0G 0201 (C1–C16) from the pin node to GND. This is the radiated-immunity filter (E§6, E Part B F2-01).
  - Put both parts ≤3 mm from the ADC pin, with the capacitor nearest the pin: it supplies the ADC's sample kick (≈13 mA for 5 ns, est.).
  - Give each capacitor its own GND via (0.20 / 0.45 mm), ≤0.5 mm from its pad and never shared (est.).
  - Lay out one channel and copy it to all 16 pins: same parts, same orientation relative to the pin, same trace lengths and via position. Pins 45–50 sit on the other side of the package corner, so there the copy is rotated 90°.
- Z_A → PB00 … Z_P → PB15. ADC input numbers are in E§7.
- ADC corner of U1. U1 is on L4 (§3), so its footprint is flipped and the pin numbers run clockwise in top view.
  - The ADC pins are 45–50 (PB15–PB10) on the 26–50 side, and 51–54 plus 58–63 (PB09–PB06, PB05–PB00) on the 51–75 side. Turn the 50/51 corner toward the array and the muxes. The 75/76 corner (USB 72/73, crystal 74/75) then faces the strip and USB-C.
  - PB00 (pad 63) is 4.5 mm from USB_DP (pad 72; 4.2 mm pad edge to pad edge), 5.0 mm from USB_DM (73) and 5.5 mm from XTALI (74). Pins 64–71 between them are VREFL, VREFH, VSS, VANA, USBVBUS, VDD_SOC, VSS and VPLL, with their decoupling (§8).
  - Take USB_D± and the crystal nets out of pins 72–75 straight out from the package edge or toward the 75/76 corner, never back along pins 63–71. Put Y1, C23, C24 and R341 beyond the 75/76 corner, still ≤5 mm from pins 74/75 (§8).
  - Offset every filter from its pin toward the next lower-numbered pin, the same way on all 16 (R1/C1 from pin 63 toward 62). That keeps R1's Z_A pad and the Z_A track ≥5 mm edge to edge from the USB pair and the crystal (≈1 mm offset if the pair runs straight out, est.).
  - The 16 pin-side nets /Processor/ADC0_IN*, ADC1_IN* (pin, 47 pF and the pin end of the 100 Ω; ≤3 mm) are part of the Z node. Give them their own class (ADC_IN, §4) under the Z coupling rules. Measure the ≥5 mm USB/crystal rule from R1–R16 outward: within 3 mm of the pins the package sets the distance.
- Supply pins inside the ADC run: VIO_ADC 42/55 (C20/C22 100 nF, fed by R17 from 3V3A, §8), VSS 43/56, and VDD_SOC 44/57 (1V2, 100 nF each, §8).
  - Place these four 100 nF first, each at its pin with its own GND via beside pad 43 or 56. Then fit the 16 filters within their 3 mm.
  - Bring 1V2 to pins 44/57 by via from its L2 island. Run VIO_ADC from R17 to pins 42 and 55 under the package body, inside the pad ring, not through the filter fan-out (est.).
  - A 1V2 or VIO_ADC trace may cross an ADC_IN or Z trace only at 90°. Never run one parallel to them.
- ADC ground: one GND net (§3), but one ADC ground point, at VREFL (pin 64) and VSS (pin 66) (HPMicro ADC hardware design guide §2.7, p.10–11).
  - Return the VANA decouplers (C31 4.7 µF, C34 100 nF) and the VREFH decouplers (C40 10 µF, C43 100 nF) through their own GND vias beside that point.
  - Keep high-frequency digital return currents out of the ADC corner (pins 42–67, the 16 filters and the Z entry). Route the USB, crystal, JTAG, UART and LED tracks, and the 3V3D (≤215 mA) and 1V2 (≤160 mA) supply loops, so that their L3 return paths never pass through the corner or between the ADC ground point and the array's GND entry. Keep the array → LDO-A return out of the corner too.
- MCU pins beside the ADC pins carry only static or scan-synchronous signals. The nearest asynchronous pin is 40 (PY01, 1-WIRE9 through R321): route its trace away from pin 45.
- ≤5 fF coupling to any asynchronous net (§4): 5 fF × 3.3 V into the ≈120 pF node is ≈0.14 mV, ≈0.17 LSB (est.).
  - Geometry (est.; Z and ADC_IN on L4, 0.10 mm over L3, ≈0.2 fF/mm at a 2 mm gap): an asynchronous L4 trace may run parallel to a Z or ADC_IN net only at ≥2 mm edge to edge, for ≤20 mm per Z net, summed over all asynchronous nets. Otherwise it crosses at 90° on another layer, with L3 between. Traces on L1/L2 are shielded by the unbroken L3.
  - Asynchronous nets: TIMING, SYNC and SOLVER_BUSY (PA16/PA17/PA30; TIMING runs from GPTMR3, not from the scan timer GPTMR0, E§7); /Processor/1-WIRE0–9 and their MCU stubs; UART0 (PA00/PA01), JTAG (PA04–PA08) and the spare PA09; the LEDs (PA25/PA27, Net-(D5-A)/Net-(D6-A)); /Processor/BUTTON, BOOT0 and BOOT1; FAULT (~{FAULT}); USBVBUS; the INJ PWM segment Net-(U1-PA21); USBC_D±, USB_D± and the crystal nets Net-(U1-XTALI), Net-(U1-XTALO) and Net-(C24-Pad2) (the Y1.3 / C24 / R341 node).
  - Static or scan-synchronous (class rules only): 3V3A_EN, the VHALF and BOARD_ID dividers, the filtered /Multiplexers/INJ (DC); S0–S3 and ~{E} with their MCU-side segments Net-(U1-PA11…PA15) (≥2 mm from parallel Z, §4); the other Z nets.
- INJ (U17 s8 calibration level, E§6): PA21 (U1 pin 90) drives a 0/3.3 V 200 kHz PWM through R310 (1.00 kΩ 0201) into C598 (1 µF X5R 0402). The result is a DC level with ≈4.5 mV p-p ripple at D = 0.5 (≈6.5 mV with the worst-case 0.63 µF, est., E Part B F2-13).
  - Put R310 at pin 90, so that the PWM net Net-(U1-PA21) is ≤3 mm long (est.). Put C598 at R310's INJ pad, with its own GND via. Both go in the strip on L4, ≥5 mm from the Z nets, the ADC filters and the crystal, and off the regulator pours (X5R is rated only to 85 °C).
  - Only the filtered /Multiplexers/INJ leaves the strip. Route it to U17 in the Default class, on L1 across the Z fan-in and into the array (§7), and ≥2 mm from parallel Z runs wherever it is on L4 (est.). It ends at R287 (1.00 kΩ) + C331 (22 nF) beside U17 pin 19 (§5). C331 stays ≥4 mm from every die.
- Z has priority on L4 inside the array, where it takes no vias (§4). Plan the Z corridors before routing any Y*_RAW. Run them along block boundaries where possible, so that they pass beside the Y*_RAW runs of the blocks they cross rather than through them.
  - The other L4 nets give way. Sensor OUT runs on L1 to a via beside its 1.00 kΩ (§4). A Y*_RAW run that must cross a Z hops to L1 with two vias. The Z never moves.
  - Settle the corridors on the §14 trial route of the bottom row, the right-hand groups and the sixteenth Z.
- Z length: no hard limit and no length matching. Route each Z as short as its path allows, and never meander to equalise lengths: a meander adds node capacitance and parallel length against the ≤5 fF budget.
  - The node capacitance is ≈50 pF + 0.098 pF/mm of Z (54–68 pF for Z up to 185 mm; ≈70 pF expected for this lattice, to be re-extracted), plus the 47 pF and the ≈4 pF sample capacitor (E§6). It sets the charge-sharing k, which firmware calibrates online on Z_P from the GND and INJ channels. A 50 mm length difference is ≈4.9 pF, ≈4 % of k (est.).
  - After routing, extract and report every Z length, because firmware needs each channel's node C. Also report every ADC_IN length, to show that the 16 filters are identical (at ≤3 mm they add ≤0.3 pF, est.).

## 7. S-bus
- PA12–PA15 = S0–S3 (U1 pins 11–14) and PA11 = E̅ (pin 6). Each goes through its own 100 Ω 0201 on L4 (R24–R27 for S0–S3, R28 for E̅), ≤5 mm from its MCU pin (E Part B F2-03), so the MCU-side stubs Net-(U1-PA11…PA15) stay ≤5 mm. The resistor damps the edge into ≈90–135 pF per line (16 mux inputs × 3.5 pF + copper, est.).
- The 10 kΩ E̅ pull-up R30 to 3V3A sits on the mux side of R28 (net ~{E}), near the MCU.
- EMC (E§10.F): the S-bus margin (+27…+44 dB to Class B) assumes both the 100 Ω and slow pads on PA11–PA15. The pads reset fast (PAD_CTL 0x01010056: SR 1, SPD 01, DS 110 = 26 Ω), so firmware sets SR 0, SPD 00 and a moderate drive, e.g. DS 010 = 78 Ω (firmware rule, E§7). Edge τ ≈(78 + 100 Ω) × 90–135 pF ≈16–24 ns (est.; 11–17 ns at the reset drive), far inside the 300 ns settle.
- One S-bus tree on L1: a trunk in the strip plus branches, no loops. Keep the order S0, S1, S3, S2, E̅ everywhere: it is mux pins 10, 11, 13, 14, 15 in order around the package end (GND pin 12 sits between S1 and S3), so each drop lands without crossings (74HC4067 DS Table 2).
- L2 under the array is 3V3A tines and GND strips, both along y, and the tines join the 3V3A spine, which runs along x in the strip (§3). GND under an L1 run is therefore continuous only along y, over a GND strip:
  - Run the x-direction trunk in the strip, on the far side of the 3V3A spine from the array, over L2 GND. Keep it off the 3V3D and 1V2 islands and their edges.
  - Each branch crosses the spine once, at 90°, then runs along y on a cell-centre line (x + 4.25, the middle of a GND strip) to its muxes. Jog around the cell-centre vias.
  - Use one branch per block column, shared by its three stacked muxes, plus the branches for the PB12–PB15 muxes (bottom row, right-hand groups, sixteenth mux). Never run a separate branch per mux from the strip.
  - Keep the branches off the temperature-sensor lines x = −55.25 / +4.25 / +55.25 (§5: the M601Z, their DQ lines and 3V3D). Block column B2x (i 8–11) is centred on x = +4.25, so give its branch x = −4.25 or +12.75: the +4.25 line also carries H9's Ø5 keep-out at (4.25, −8.5) and the M601Z at (4.25, −42.5 / 0 / +34.0).
  - Inside the array no two L1 nets cross: each cell-centre line carries one net group. No x-direction S-bus run in the array; if one is unavoidable, cross each tine at 90° on L1, beside a sensor's 100 nF via. Never run an S line along a tine.
  - Drop to L4 at each mux with one via per line.
- GND stitching: put a GND via (L2 GND ↔ L3) ≤1 mm (est.) from every S-bus via that changes layer: at R24–R28, at each mux drop and at any strip jumper.
- Crossings in the strip: plan the L1 nets (S-bus trunk, 1-Wire fan-out, INJ) so they do not cross. Where two must, take one through a short L4 jumper outside the Z fan-in, ≥2 mm from every Z net. Never use an L4 jumper inside the array: L4 there carries the cell RC stacks, the mux wiring and Z.
- Hardware-timed scan signals: keep them ≥2 mm from parallel Z runs where both are on L4 (the drops at the muxes, any strip jumper). On L1, L2 GND and solid L3 screen the S-bus from the L4 Z nets (est.).
- Crossing the Z fan-in (est. geometry). The 16 Z nets run on L4 from the array's top edge to U1's ADC pins 45–54 and 58–63 (PB15…PB00, both sides of the pin 50/51 corner), and never change layer (§4). Any net from U1 toward the array that crosses the fan-in does so on L1: it changes to L1 on the MCU side of the fan-in and crosses at ≈90° where it can. In the strip, L2 GND and solid L3 lie between the two layers.
  - S-bus: one via per net at R24–R28's far pad (after R30 on ~{E}), up to the L1 trunk.
  - 1-WIRE0–8 and the 3V3D feed for U270–U278: via up to L1 just past the 100 Ω / 10 kΩ junction near U1 (§5: 1-Wire on L1). Never run them on L4 across the Z fan-in.
  - INJ: from C598, by via to L1. Run it into the array like an S-bus branch (it may share the line of the PB15 branch) and via down to L4 at R287/U17.
  - 1-WIRE9 (PY01 pin 40 → R321 → U279 beside LDO-A) stays on L4 when U279 is on pin 40's side of the fan-in: it leaves pin 40 away from the Z_K…Z_P fan-in at pins 45–50. Otherwise it crosses on L1 like the others.
  - Never add a Z via, in the strip or the array, to make room. Move the crossing net to L1 instead.
- Load budget (soft, est.): the verified figures (τ, the m32 E̅ release ≈470–1100 ns/V, the EMC margin) assume ≈90–135 pF per line: 16 × 3.5 pF = 56 pF, plus the MCU pin, R24–R28 and ≈17 vias ≈10 pF, plus copper at ≈0.11 pF/mm (0.127 mm on L1 over 0.10 mm). That leaves ≈600–650 mm of copper per line, trunk plus all branches and drops.
  - A shared-branch tree comes to ≈600–750 mm (est.), so keep the trunk and branches direct.
  - After routing, extract each of S0–S3 and ~{E} as length and capacitance, and report them with the Z lengths (§13). Above ≈650 mm re-check τ (still far inside the 300 ns settle) and m32. This is not a hard stop.

## 8. Electronics strip
- Distances from the nearest die (magnetic, decided; reasons in E§3/E§4). Measure from the nearest die to the nearest point of the part's body or metal, never to its centre or its pads:
  - regulators, crystal and eFuse ≥15 mm;
  - LDO-A ≥30 mm;
  - USB-C connector J1, the whole connector, ≥25 mm: shell, contacts and the stainless-steel mid plate (HRO drawing C165948 note 1-3; Ni under-plating, notes 2-1/2-2);
  - no steel, magnets or aluminium plate within 25 mm. That includes the pogo probe block (§10) and SW1/SW2, whose domes and cover plate are stainless steel (XunPu drawing, ordering code "A"). Keep both preferably ≥30 mm, and check a probe and a switch with a magnet;
  - large MLCCs hold more nickel than the 4 mm rule (§5) assumes: every 10 µF 0805 (C380347: C26, C27, C40, C48, C347, C349 and the star point C350) ≥12 mm (E Part B F5-19, est.); the 4.7 µF 1206 parts C31 (VANA) and C333 (damper) ≥16 mm (F3-13, est.).
  - ferrite parts are soft-magnetic too: FB1 (GZ1608D601TF 0603, VANA), FB2 (BLM18PG121SN1D 0603, input) and FL1 (WCM2012F2SF, "Ferrite Core" in its part code). Each holds ≈1–2.4 mm³ of ferrite (est., body volume), more than the ≈0.3 mm³ of Ni that puts a 10 µF 0805 at ≥12 mm. E Part B F3-14 rates strip ferrite negligible, so keep all three in the strip, ≥15 mm from the nearest die (est.):
    - FB1 on the strip side of C31 (≥16 mm);
    - FB2 at J1 (≥25 mm, E Part B F5-08);
    - FL1 in the USB chain.
  - In y (top die row j = 12 at y +46.75, §5; top edge +86.75): 12 mm → y ≥ +58.75; 15 mm → y ≥ +61.75; 16 mm → y ≥ +62.75; 25 mm → y ≥ +71.75; 30 mm → y ≥ +76.75. These hold at any x. Beyond the array's ends (|x| > 76.5) a part may sit lower: y ≥ 46.75 + √(D² − dx²), dx = |x| − 76.5 (LDO-A: ≈+73.5 at x −90, ≈+71 at x +94).
  - LDO-A's band (y +76.75 to the edge) is only 10 mm deep, and the M3 keep-outs at y +81.75 (Ø7, down to y +78.25) shrink it near H3/H4/H6. Only the LDO body must meet the 30 mm; its pour may reach lower.
- Placement order in the strip (derived from §2, §5 and the limits above, est.). Check every distance with the §13 script before routing.
  1. J1 at y ≥ +71.75: its y is set by the edge line, its x is chosen with the enclosure. Then H6 and its partner hole, within ≈15 mm on each side (§2, §14). H4 does not move.
  2. LDO-A (U22) and the probe-block area together (§10, §14). LDO-A goes in the y ≥ +76.75 band with its ≥10 × 10 mm pour, U279 (≤2 mm from its pad, §5) and the R298–R300 bank, kept apart from J1 along x. SW1/SW2 (≥25 mm, §11) go in the same top band. Then U19 ≤5 mm from J1, and FL1 (§9).
  3. U1 within the ≤30 mm USB pair length of J1 (§9), with U21 beside it (short 1V2 run, below). Then LDO-D (U20), the eFuse (U18) and the crystal, all at y ≥ +61.75, with the three regulators ≥8 mm apart.
- Regulators (three TLV75901, WSON-6): ≥8 mm apart, each on its own ≥10 × 10 mm pour with vias around the pad, not in it. Junction ≤112 °C worst at 137 K/W (E§4).
  - The pour is GND copper on L4 joined to the exposed pad (pin 7, GND) and pin 3. Stitch it to L3 with ≈6 vias around the pad, never under it (est.; TLV759P SBVS352A §10.1 p.22).
  - Capacitors at their own pins, smallest value nearest the pin, with the GND end returned straight to pin 3 / the pad copper (TLV759P §10.1: "as close to the device as possible"). Put the 22 nF / 100 nF 1.0–1.5 mm and the 4.7 µF / 10 µF ≤3 mm from the pin, pad edge to pad edge (est.). The 1.0 mm floor is JLC's chip-to-QFN spacing for the WSON (§15):
    - U20 (LDO-D): C338 22 nF + C335 4.7 µF at IN pin 6; C344 100 nF + C347 10 µF at OUT pin 1.
    - U21 (core): C339 22 nF + C336 4.7 µF at IN pin 6; C345 100 nF + C348 4.7 µF at OUT pin 1 (C348 is the "4.7 µF at the core LDO" of the 1V2 split).
    - U22 (LDO-A): C340 22 nF + C337 4.7 µF at IN pin 6, after R298–R300 (with the 4.7 µF they form the ≈100 kHz RC, E§4); C346 100 nF + C349 10 µF at OUT pin 1. C350 goes at the star point, not here.
    - Output capacitance must stay ≥0.47 µF after derating (TLV759P p.4 note 1); every fitted part meets it.
  - Feedback, as in TI Fig. 46 (p.22): R_top and the 22 nF C_FF side by side from the OUT copper at the output-capacitor pad to FB pin 2; R_bottom from FB to the pin-3 GND copper. U20: R304 100k / R305 20k / C341. U21: R306 12.0k / R307 10.0k / C342. U22: R308 100k / R309 20k / C343.
    - All three within ≈3 mm of pin 2, with the FB trace ≤3 mm on the regulator's own layer and no via (est.; TI gives no figures). FB is high-impedance (≈16.7 kΩ Thevenin on U20/U22, ≈5.5 kΩ on U21): keep it away from 5V, VBUS_IN, the eFuse and the 1-Wire / S-bus edges.
    - Each resistor pair side by side, away from the hottest copper, so both parts see the same temperature. This removes only the gradient term: the pair's TCR mismatch (≤50 ppm/K, up to ≈0.32 % / ≈8.8 mV per 3.3 V rail when hot, E Part B F5-22) remains. Regulation is at the FB tap on OUT (no remote sense).
  - Pin 5 is DNC ("Do not connect", TLV759P p.3) on U20, U21 and U22. Leave pad 5 open: no track, via or pour, and never reassign its net (unconnected-(U2x-DNC-Pad5)) to GND to merge it into the pour. TI Fig. 46 leaves it in a copper-free gap between the IN and EN copper.
  - Enables (E§4): U20 and U21 EN (pin 4) tie to their own IN (pin 6) at the package. U22: R303 10 kΩ from EN (pin 4) to GND, at the pin, so the EN stub stays short; it is the pull-down that must beat PA20's reset keeper (E§15 A20) and also the fallback lever. R302 1 kΩ in series from 3V3A_EN (PA20, U1 pin 91), at the U22 end. Leave room beside EN for the DNP R301 (1 kΩ 0402, 3V3D → EN) with a short 3V3D spur, so it can be hand-fitted for bring-up without firmware. TP18 sits on the EN side of R302, connected by a short trace (§10).
  - LDO-A input (the sensor-branch shunt): R298–R300, three 1 Ω 1 % 0603 (C22936) in parallel = 0.333 Ω, from 5V. Place them side by side and symmetric between two short copper bars (5V side, U22-IN side) so they share current. C337/C340 follow the bank at U22 pin 6 (E§4).
    - Kelvin taps: TP17 (5V) on its own trace from the 5V-side resistor pads, TP19 (LDOA_IN) on its own trace from the U22-side pads. No load current, including U20's share of 5V, may flow in a tap trace. A tap may be default width, so its pad can sit anywhere in the §10 probe block. ΔV/0.333 Ω gives the sensor current (59 mV typ, ≤85 mV; with the 2.2–4.7 Ω lever fitted, divide by R/3).
    - Any current-carrying copper left between a tap and the resistor pads adds to the reading (est., E Part C R298–R300): ≈3 % per 10 mm of 0.5 mm, 35 µm trace (9.8 mΩ), ≈1.8 % at the 0.8 mm POWER_IN width (6.1 mΩ). Keep the bank compact, ≤5 mm between the taps (est.).
    - The parts' ±400 ppm/K adds up to ≈2.6 % between 25 and 89 °C (E Part B).
    - Keep the bank off LDO-A's hottest copper, at or below ≈100 °C: at the 4.7 Ω lever each part dissipates 34 mW, 53 % of the 0603's 0.1 W derated to 100 °C (C22936 p.5: full rating to 70 °C, zero at 155 °C; derived).
- D3 (B5819W SOD-123, C8598; K on 3V3D, A on 3V3A): never on or beside LDO-A's pour. At the ≤≈130 mV rail gap (0.1 % dividers, m11) its leakage rises steeply with temperature: ≈0.3 mA at 25 °C, ≈1 mA at 60 °C, ≈1.7–3 mA at 75 °C, ≈7–19 mA at 100 °C (est., CJ curves). On LDO-A's pour that is positive feedback, because the leakage moves 3V3D load onto LDO-A (E§4, m11).
  - Preferred spot: off all regulator pours, for example near the MCU, where it stays ≤≈60 °C, the condition for E§4's 0.3–1 mA.
  - Beside LDO-D is acceptable, with no feedback, but that pour runs at ≈82 °C worst case (§12), so expect a few mA (est.), above E§4's bound.
  - Keep the 3V3D and 3V3A connections short and at least the POWER single-part-branch width of 0.25 mm: D3 carries 3V3A's discharge into 3V3D at unplug.
- 3V3A star point: C350 (the second 10 µF, 0805), near the MCU (sheet note "Last 10uF at star point near MCU"), where the rail fans out to the comb spine, VANA and VREFH. C349 (10 µF) + C346 (100 nF) stay at U22 OUT. One trunk runs from U22 to C350's pad. Every 3V3A load leaves that pad by its own trace, never chained off another branch:
  - the L2 comb spine (sensors and muxes, ≈177–256 mA);
  - R20 → FB1 (VANA), R22 (VREFH) and R17 (VIO_B01 = VIO_ADC, pins 42/55), each with its DNP 3V3D twin beside it (selector pairs, below);
  - the small loads: R30 (E̅ pull-up), R226 (BOARD_ID top) and R228 (VHALF top: the 3V3A/2 trim channel, E§7, so it must not see spine IR drop).
  - Sensor and mux current never flows in copper that also feeds R20, R22 or R17 (HPM ADC hardware design guide §2.1 p.6, Fig. 2: VANA through its bead from a single point). Never take VANA, VREFH, VIO_B01 or the VHALF divider from the comb spine.
- 1V2: C348 4.7 µF + C345 100 nF at U21 OUT, C47 4.7 µF where 1V2 reaches the MCU, and 8 × 100 nF (C32, C35, C36, C37, C39, C41, C45, C46), one at each VDD_SOC pin (7, 17, 20, 44, 57, 69, 83, 94). Do not lump the two 4.7 µF together at the LDO (≈1.5 MHz anti-resonance, E§4).
  - U21 regulates at its own OUT pin, so all copper drop to the MCU comes out of the 1V2 margin. The worst-case LDO output is ≈1.177 V (E§4, VFB ±1.5 % and the 0.1 %/0.1 % divider included) against the VDD_SOC minimum of 1.15 V (DS Table 9): ≈25–27 mV.
  - Keep the resistance from U21 pin 1 to the farthest VDD_SOC pin ≤30 mΩ (≤5 mV at 160 mA, est.). Put U21 close to U1 and run a short, wide trunk into a 1V2 ring or L2 island under U1. For example, ≤30 mm of ≥1.0 mm on L1/L4 ≈15 mΩ (35 µm ≈0.49 mΩ/sq; 15 µm inner ≈1.15 mΩ/sq; one 0.20 mm via ≈2.4 mΩ (§4); use ≥2 vias per layer change, est.).
  - No bead, 0 Ω, narrow neck or series test pad anywhere in 1V2 (E§4). Put TP21 on a short spur off the trunk.
- U1 (LQFP-100, on L4) orientation (recommendation, est.): the pin 26–50 side faces the array (−y), so the pin 51–75 side runs along y with pin 51 at its −y end.
  - The ADC pins PB15…PB06 (45–54) and PB05…PB00 (58–63) then wrap the corner nearest the array, and the 16 filters (§6) fan out from there toward −y. USB (72/73) and the crystal (74/75) sit at the +y end of the same side, toward J1. Pin 63 is only ≈5.5 mm from pin 74, so route the Z nets away toward −y and put the crystal toward +y to keep the Z nets ≥5 mm from it. The S-bus pins PA11 (6) and PA12–PA15 (11–14) are on the opposite side (pins 1–25), away from the Z nets.
  - U1 is on L4, so in the top view its pin numbers run clockwise. Give directions by pin number, not by the footprint's ±x/±y.
    - In board coordinates (top view, §2) this puts the 51–75 side on U1's −x side, with pin 51 at its −y end, and the 1–25 side on +x. The ADC corner (pins 50/51) is then U1's −x/−y corner and USB/crystal (72–75) its −x/+y corner. So J1 lies above U1 and to its −x side, and the S-bus (pins 6, 11–14) leaves the +x side (derived from the stock LQFP-100 pad map, est.).
  - Lay out two areas on the one GND net and the unbroken L3 (§3; HPM ADC hardware design guide §2.7 item 3: with a single plane, fast digital return currents must not pass through the analog area):
    - Analog: the ADC corner (pins 42–67: PB15…PB00, VIO_B01 42/55, VREFL/VREFH/VANA 64–67) with the 16 filters, C20/C22, C31/C34/C40/C43, FB1, R17/R20/R22 and their twins, the Z entry and the 3V3A feed from the star point.
    - Digital: USB (72/73, FL1, U19, J1), the crystal (74/75), JTAG (1–3, 99/100), UART (24/25), BOOT (18/19), 1-Wire, the LEDs, TIMING/SYNC (97/98) and the test-pad field.
    - No digital track runs through the analog area, between the ADC filters and the array, or along the VANA/VREFH feeds (guide §2.5: no digital line parallel to an analog one). Only static or scan-synchronous lines may cross it (guide §2.7 item 1), such as the S-bus (§7).
- Placement order around U1 (all on L4; practice, est.):
  1. Y1 with C23/C24 and R341, ≤5 mm from pins 74/75, past the pin-75 corner: pad 63 (PB00, Z_A) is only 5.5 mm from pad 74, and Z_A must stay ≥5 mm from the crystal.
  2. C34 (VANA, pin 67), C43 (VREFH, pin 65) and C49 (VPLL, pin 71): 100 nF 0402, each ≤1 mm from its pin (E Part B F3-04).
  3. The 16 ADC filters (100 Ω + 47 pF, ≤3 mm, identical on all 16, §6) on pins 45–63, around the corner.
  4. The other 100 nF, one per pin (VDD_SOC, I/O banks, PMCCAP, OTPCAP).
  5. The bulk capacitors (C26, C27, C29, C31, C33, C40, C47, C48), FB1, and R17/R20/R22/R33 with the DNP twins R18/R21/R23. Put the bulk parts on the strip side of their pins, never toward the array (the 12 / 16 mm rules above).
  6. The strap, button, RESETN, WAKEUP and DC-DC parts.
  - At pins 63–67 (0.5 mm pitch) C43 and C34 take the pin side; PB00's filter still meets ≤3 mm in the same layout as the other 15.
- MCU decoupling (U1), every 100 nF at its own pin:
  - VPMC 31 and VIO_B00 9/15/85/96 (3V3D): one 100 nF at each of the five pins (C17, C18, C19, C21, C25). C26 10 µF at VPMC 31. C27 10 µF for the whole VIO_B00 bank (one per bank, not one per pin), at pin 85, the bank pin nearest USB 72/73: the USB PHY's analog supply VUSB is shorted to VIO_B00 inside this package (UM Rev1.1 §8.4 Table 14). Keep the pin-85 100 nF as tight as C49 at pin 71 (est.).
  - VIO_B01 42/55 (net VIO_ADC, the PB00–PB15 bank): C20 at pin 42 and C22 at pin 55, 100 nF each, no bulk capacitor (E§4). Fed by R17 0 Ω 0603 from 3V3A; the DNP 3V3D twin R18 sits beside R17 (selector pairs, below).
  - VDD_PMCCAP 33 (internal LDO output, 1.1 V): C33 4.7 µF 0603 + C30 100 nF. VDD_OTPCAP 23: C29 4.7 µF 0603 + C28 100 nF (DS Table 7). Nothing else connects to either net.
  - VPLL 71: 3V3D → R33 0 Ω 0603 → C48 10 µF → C49 100 nF at the pin.
  - VDD_SOC: see the 1V2 bullet above.
- Decoupling connection (all U1 capacitors): each 100 nF sits on L4 beside its pin, C34, C43 and C49 ≤1 mm (E Part B F3-04), the rest ≤2 mm (practice, est.). Route pin → capacitor pad → via to the supply, never pin → via → capacitor. Each capacitor has its own GND via at its GND pad, to L2/L3 GND; no GND via is shared between capacitors of different pins. The bulk capacitor (4.7 / 10 µF) sits next, outboard of the 100 nF. 1V2 and 3V3D come from their L2 islands into the capacitor, not straight into the pin; VPLL, VANA, VREFH and VIO_ADC enter through their own 0 Ω, bead or resistor at the capacitor end. Loop inductance, not the capacitor's ESL (≈0.24 nH), sets the result (E Part B F3-01).
  - How "≤N mm from its pin" is measured here, in §6 and in §13 (convention, est.): the routed copper length on the same layer from the outer end (toe) of the U1 pad to the nearest pad of the part, not centre to centre. For Y1 it is pad 74 → Y1 pad 1, and pad 75 → R341 → Y1 pad 3. The capacitor's own GND via is not included.
- U1 grounds (no exposed pad): VSS 8, 10, 16, 22, 32, 43, 56, 66, 70, 76, 84, 95, DCDC_GND 28 and VREFL 64 (must be grounded, UM §8.4 Table 14) each get a short trace (≤1 mm, est.) to their own via into L3, never a shared one.
- Fan-out at pins 63–71 (0.5 mm pitch): two 0402s placed radially on pins 1 mm apart leave 0.38 mm between their pads (stock pads 0.56 × 0.62 mm). A 0.15 mm track with 0.15 mm gaps needs 0.45 mm, so nothing passes between neighbouring capacitors in the ≤1 mm row (C43 pin 65, C34 pin 67, C49 pin 71).
  - VREFL 64, VSS 66 and VSS 70 each take their via right at the pad toe, between the neighbouring pin tracks and before the capacitor row (a 0.45 mm via pad leaves ≈0.2 mm on each side, est.).
  - USBVBUS 68 and VDD_SOC 69 escape through the gap between C34 and C49. C38 (USBVBUS 100 nF) and the pin-69 VDD_SOC 100 nF go in the second row, ≤3 mm from their pins (est.).
  - Pins 21–33: the capacitors of OTPCAP 23, VPMC 31 and PMCCAP 33, and C600 at RESETN 26, take the pin side. R332–R334 (10 kΩ 0201, DC only) and R311/C599 (WAKEUP 27) may sit one row behind, ≤3 mm (est.): 0201s on adjacent 0.5 mm-pitch pins do not fit side by side.
- VANA (pin 67): 3V3A star point → R20 1 Ω → FB1 GZ1608D601TF → C31 4.7 µF 1206 → C34 100 nF 0402 nearest the pin, its GND end returned by its own GND via next to the adjacent VSS 66 (§6). The bead is never between C34/C31 and the pin (HPM ADC hardware design guide §2.1: a small low-ESR and a large capacitor as close to VANA as possible). R21 (DNP twin, from 3V3D) sits beside R20 on the FB1 pad-1 node.
- VREFH (pin 65): 3V3A star point → R22 3.3 Ω → C40 10 µF 0805 → C43 100 nF 0402 nearest the pin, its GND end returned by its own GND via next to VREFL 64 (§6). R23 (DNP twin, from 3V3D) sits beside R22 on the VREFH node. VREFL (pin 64) goes straight to GND by its own via (U1 grounds, above; guide §2.3).
  - C34, C43 and C49 sit ≤1 mm from their pins, nearer the pin than the bulk capacitor (E Part B F3-04). Return the grounds of C31/C34 and C40/C43 by vias next to VSS 66 / VREFL 64, the ADC ground reference (guide §2.7).
  - VREFH must never exceed VANA: feed R20 and R22 from the same star point, which they share as long as R21 and R23 stay unfitted.
- Selector pairs (E§4; the copper-only fallback for E§15 Q1): R17 (0 Ω, fitted, from 3V3A) / R18 (DNP, from 3V3D) feed VIO_B01 (VIO_ADC, pins 42/55); R20 (1 Ω) / R21 (DNP) feed VANA ahead of FB1; R22 (3.3 Ω) / R23 (DNP) feed VREFH.
  - Place each twin beside its partner, with its MCU-side pad on the same node and no extra stub. Route both parts fully: 3V3A from the star to the fitted part, and a short 3V3D spur to the DNP part's free pad, so either can be fitted later by rework on the existing pads.
  - Never fit both parts of a pair: that bridges 3V3A to 3V3D. VANA and VREFH move together (VREFH ≤ VANA); VIO_B01 may move alone.
- On-chip DC-DC unused (decided, E§3; UM §8.2.1): no inductor or capacitor footprints on DCDC_LP or DCDC_IN, and no copper from DCDC_SNS to 1V2/VDD_SOC (do not copy the DC-DC-on reference layout). DCDC_SNS 21, DCDC_LP 29 and DCDC_IN 30 each go to GND through their own 10 kΩ 0201 (R332, R333, R334) on short traces near the pin (≤3 mm, est.), with a GND via at the resistor. These nets are static at ≈0 V, so orientation is free. DCDC_GND 28 is a ground pin (U1 grounds, above).
- U1 pads PY07…PY02 (34–39) and PY00 (41) stay free: no track, via or pour connection. PY00, PY02 and PY05 drive high out of reset (E§7), so a GND tie would fight an output. PY01 (40) is 1-WIRE9 (R321).
- RESETN (pin 26) is tied straight to 3V3D (Developer 2026-11-18, E§4: no supervisor, RC, button or pad). C600 100 nF goes right at pin 26 (≤2 mm, est.) on its own GND via, so a glitch picked up on that trace cannot pull the pin low (a reset needs ≥300 µs low, DS Table 13). WAKEUP (pin 27; active high, internal pull-down, UM §11.4.2): R311 10 kΩ to GND and C599 100 nF at the pin (τ 1 ms), so it never sees a high level.
- Strap and button filters (E§7; E Part B F4-02/F4-03), at the MCU pins:
  - BOOT1 PA03 (pin 18): R29 10 kΩ + C42 22 nF at the pin. R32 1 kΩ also sits at the pin end; the long run to SW1 and TP9 (rig cluster, §10) starts after R32.
  - BOOT0 PA02 (pin 19): R31 10 kΩ + C44 22 nF at the pin; the TP8 trace leaves from behind them.
  - BUTTON PA26 (pin 82): R337 10 kΩ (from 3V3D) + C601 22 nF at the pin. R338 1 kΩ sits at the pin end; the run to SW2 starts after R338.
- Crystal Y1 (24 MHz, 2016, CL 8 pF), ≤5 mm from U1 pins 74/75, toward the 75/76 corner (placement order above). Keep Z nets ≥5 mm away.
  - C23 10 pF C0G sits on XTALI (pin 74 / Y1.1). R341 0 Ω 0402 sits at XTALO (pin 75), in series between the pin and the Y1.3 / C24 node, and C24 10 pF sits at Y1.3. R341 is the future drive-level resistor (E m7), so it stays inside the 5 mm zone.
  - Y1 pads 2 and 4 are GND; the crystal pins 1/3 lie on the diagonal. Use the stock Crystal_SMD_2016-4Pin footprint: rotating it or flipping it to B.Cu is fine, but a mirrored custom land pattern would put GND pins on XTALI/XTALO.
  - XTALI (U1.74 → Y1.1, C23) and XTALO (U1.75 → R341 → Y1.3, C24): each path ≤5 mm, similar in length, on L4 only with no vias, over unbroken L3. The 2 × 10 pF C0G load assumes ≈3–5 pF of pin + trace per side, giving CL_eff ≈7.5–9 pF (E Part B F3-22, est.) against the crystal's 8 pF. A 0.15 mm trace over L3 adds ≈0.12 pF/mm, and pulling is ≈17 ppm/pF (est.). C23/C24 stay 0402 so the load can be retuned by rework after the bring-up frequency measurement.
  - Grounding (general practice, est.; neither the HPM5361 datasheet nor the Y1 datasheet gives a layout guide): Y1 pads 2/4 and the C23/C24 GND pads each get their own via to L3, next to the pad, never in it (§4). Surround Y1, C23, C24 and R341 with an L4 GND guard stitched to L3, open only where the XTALI and XTALO traces run to pins 74/75. Keep the XTALI–C23–GND–C24–Y1.3 loop as small as possible and close it through VSS 76, next to XTALO 75. The pad-to-L3 capacitance (≈0.26 pF per pad, est.) is already inside the stray budget.
  - Keep-out: no other net on L1 or L4 under or between Y1, C23, C24, R341 and pins 74/75, or inside the guard. L2 under the group is plain GND, with no 3V3D or 1V2 island, and L3 has no cut-out there (§3).
  - Pins 77–81 sit right next to the XTALO 75 / VSS 76 corner: PA31 1-WIRE8 (R320), PA30 SOLVER_BUSY (TP26), PA29 1-WIRE3 (R316), PA28 1-WIRE2 (R315), PA27 white-LED drive (R336). PA27/PA31 are also XPI0 SCLK/CS0 and can toggle during boot (E§7). Fan them out away from Y1: never between Y1 and pins 74/75 or under Y1, C23 or C24, and ≥1 mm (est.) from XTALI/XTALO once past the pads.
  - USB beside the crystal: U1 pin 73 (USB_D−) is next to XTALI 74. The pair leaves 72/73 straight out toward J1, on the side away from 74/75, and the crystal parts sit on the far side of the 74/75 escape, so the guard separates the pair from XTALI. Past the fan-out, keep ≥2 mm (est.) between crystal copper and USB copper, and ≥0.45 mm between the pair and the guard (§9). C49, C48 and the R33 feed (VPLL) stay tight on the pin-70 side, so neither network lies across the pair's path.
  - Pad entry: the §9 ≥0.45 mm pair clearance cannot hold at the 0.5 mm-pitch pads, where the pad gap is 0.2 mm: U1 pins 71–74, U19 pad 2 next to GND pad 3, and J1 B7/B6 next to A5 CC1 / A8 SBU1. Keep it everywhere except within ≈1 mm of those pad ends (est.), and inside that zone run no other net in parallel with the pair.
  - Emissions (FCC 15B Class B, E§1; the E§10.F margins assume slow pads and series resistors): put Y1 ≥10 mm (est.) from J1 and from the board edge. With the ≥15 mm die rule that leaves y ≈ +61.75…+76.75 at the present outline. In the strip, run the JTAG TCK, TIMING (PA16), SOLVER_BUSY (PA30), INJ PWM (PA21) and LED drive (R336/D5, R339/D6) tracks short, on L4 over unbroken L3, and never along the board edge or past J1. The S-bus is on L4 only from U1 to R24–R28 (≤5 mm). From their far pads it runs on L1, over L2 GND in the strip and over the L2 GND strips in the array, because it must cross the L4 Z fan-in (§3, §7). Keep it off the board edge and away from J1 as well.
- eFuse (TPS2553, U18):
  - C332 100 nF right beside pins 6 (IN) and 5 (GND), which sit side by side on one edge of the WSON (0.65 mm pitch). Use short, wide traces to both pins, and take its GND end straight to pin 5 / the exposed pad, not through a distant via (SLVS841G Table 5-1, §9.4.1).
  - TVS D1 ≤3 mm from the IN pin, in line on the VBUS_IN feed from FB2 to pin 6: the feed copper passes over D1's cathode pad (pad 1) with no stub, so the bead and cable current from a hard 5V short reaches D1 before IN. Its anode (pad 2) goes to L3 GND through ≥2 vias at the pad (est.). E§4's accepted ≈8.3 V for 2–3 µs is already above U18's 7 V abs max (SLVS841G §6.1); any stub or long anode path adds L·di/dt on top of it (est.).
  - Damper on VBUS_IN: R288 1 Ω 1206 in series with C333 4.7 µF 1206, close to U18's IN pin (the hot-plug model lumps it at VBUS_IN). The 1206 rules below apply.
  - 1 µF at OUT.
  - ILIM: R293 (22.0 kΩ 1 %, 0402) right beside U18 pin 2, on the same layer, with the shortest possible trace (≤2 mm, est.) and no via (TPS2553 §9.4.1: "as short as possible"). Pin 2 is on the opposite side of the package from GND pin 5: return R293's GND end by its own short trace to pin 5 / the exposed pad (Kelvin, E§4), never to a via shared with load-return current. No test pad on ILIM (§10).
  - Exposed pad (pad 7, GND): bridge it to pin 5 (0.2 mm away) on L4 and take it straight to L3 with short, wide copper and ≈4 vias around the pad, not in it (est.; TPS2553 §9.4.1: "PowerPAD must be directly connected to PCB ground plane using wide and short copper trace"). Keep the ILIM Kelvin trace separate from this path. Dissipation is small (≈0.16–0.24 W at the 1.27 A limit, ≈12–17 K at 72 °C/W, est., §12).
  - FAULT goes to TP11 only.
- 1206 parts and flex cracking (E Part B F3-13, F5-03): C333 (damper 4.7 µF), C31 (VANA 4.7 µF) and R288 (damper 1 Ω, beside C333):
  - Centre ≥5 mm from J1 and from every board edge, and ≥5 mm from the mounting holes and bosses (by analogy).
  - Long axis parallel to the nearest edge.
  - Not between the pogo block and its clamp boss (§10 probe force), and not across a likely bend line.
  - L4 only: 1.6 mm tall, over the 1.0 mm L1 limit (§2).
  - Why: a cracked C333 shorts VBUS_IN to GND through R288 (1 Ω), upstream of the eFuse, so the current limit does not protect against it; a cracked C31 shorts VANA. R288 is advisory (a cracked resistor fails open).
- Input order: connector → TVS D2 → 120 Ω bead FB2 → VBUS_IN. No capacitor on the connector side of the bead (E§4).
  - Join J1's two VBUS pad sites (A4/B9 at footprint x −2.4 and A9/B4 at x +2.4, y −3.67) on L1 with POWER_IN copper, as set under J1 copper (§9), never across the USB pair or the CC lines on L4.
  - D2 sits at the connector (E§4 "TVS at the connector"): its cathode (pad 1) ≤3 mm (est.) from that VBUS join, its anode (pad 2) to L3 GND through ≥2 vias at the pad, next to J1's GND pads and shell.
  - FB2 follows D2 directly (E Part B F5-08 "sits at the connector"), so the unfiltered connector-side net Net-(D2-K) stays ≤≈6 mm long (est.). That net never runs beside VBUS_IN, 5V, the USB pair or the CC lines.
  - From FB2 pin 2, run VBUS_IN (POWER_IN class) through D1 to U18 (eFuse, above).
- USBVBUS divider: R294 2.2 kΩ (from 5V) and R297 22 kΩ beside C38 (100 nF), ≤3 mm from pin 68 (est.). Bring the 5V track to R294 from outside the analog corner: it never crosses the USB pair, the crystal guard or the VANA/VREFH feeds.
- User interface (E§7): SW1 (BOOT1: held while the USB-C is plugged in, it starts the ROM USB bootloader, the unbrickable path; gantry.md §1), SW2 (BUTTON, PA26; different uses on test and sale builds), D5 white (PA27) and D6 red (PA25).
  - All four go on L4 with the strip: the TS-1088 is 2.0 mm tall, too tall for L1 (≤1.0 mm, §2). The switches actuate and the LEDs emit downward, so their plungers, windows or light pipes come through the bottom shell or are led out to the side. Put each part directly over its actuator or light pipe, and agree the positions with the enclosure before placement.
  - SW1/SW2: XunPu TS-1088-AR02016 (C720477, p.1): Ø1.8 mm actuator, 0.2 ± 0.1 mm travel, 160 gf, no locating post. SW1 must work with the case closed, through a plastic plunger with ≥0.3 mm travel (est., covers the maximum travel) and no preload on the dome. Place SW1 where it can be held while the plug goes in.
  - No bare metal path from outside to either switch (E Part B F4-09: SW1 behind a plastic actuator). A touchable metal button would need an ESD diode (F4-10).
  - Magnetic: the switch domes and cover plates are stainless steel; see the distances above.
  - D5/D6: KiCad pad 1 = cathode (GND), but KENTO numbers terminal 1 as the anode. Add a "K" silk mark at pad 1 and check the orientation in the JLC placement preview (E m26). No adhesive that gives off organic vapour (VOC) near the LEDs, including glued light pipes or windows (KENTO C2290 §11.3.1).

## 9. USB
- Connector → ESD array U19 (≤5 mm away) → common-mode choke FL1 → MCU pins 72/73. All four sit on L4 with the strip (§3): flip J1 to B.Cu as well.
- Placement order for the USB chain (place in this order, then route):
  1. J1. Its y is fixed by the edge line (§2). Choose its x, then place H6 on one side of it and the partner hole on the other (§2, §14). H4 does not move.
  2. U19 ≤5 mm behind J1, pads 1–5 toward J1 and 6–10 toward FL1. The pair crosses the package's 1.0 mm width (pad 2 → 9, 1 → 10, 0.835 mm), not its 2.5 mm length.
  3. FL1 after U19, with room between them for the D± swap via pair if it goes there (below). The pair runs straight through FL1 (pads 1/4 → 2/3, ≈1.9 mm). R295/R296 tight beside it.
  4. U1, oriented by its pins. The 51–75 side runs along y with pin 75 toward J1 (+y), so 72/73 (USB) and 74/75 (crystal) face J1. The 26–50 side faces the array, and the Z nets arrive at the pin-50/51 corner (ADC pins 45–63).
  - The 30 mm length budget leaves ≈17 mm (est.) for the FL1 → U1 route, after ≤5 mm J1 → U19, ≈1 mm across U19, ≈2 mm U19 → FL1, ≈2 mm across FL1 and ≈3.2 mm per line of swap-via barrels.
  - Check the Z rule (≥5 mm from the USB pair and the crystal, §4) at this step. Pin 63 (PB00, Z_A via R1) is only 4.5 mm from pin 72 on the same side: bring Z_A…Z_D in from −y and take the pair and the crystal out toward +y. A U1 turned so that the pair passes the ADC pins, or so that the Z nets pass the J1 side, cannot meet the rule after routing.
- Pair: 0.15 mm track / 0.15 mm gap on L4 over unbroken L3 = 89.8 Ω. Length ≤30 mm, skew ≤0.15 mm, ≥0.45 mm to other copper. No series resistors, test pads, stubs or vias, except the two J1 joins, the R295/R296 bypass pads and the one D± swap via pair (all below).
  - Length is per line, from the J1 pad to the U1 pad, with USBC_D± and USB_D± added (KiCad reports each net separately). U19's and R295/R296's pads are on the line, not branches. Count each via barrel (≈1.6 mm, est.).
  - Skew ≤0.15 mm on each KiCad pair (USBC_D±, USB_D±; the choke splits the nets) and in total from J1 to U1. Correct it next to where it arises (pad fans, bends, the J1 joins), not at the far end.
  - The 0.45 mm applies outside the 0.5 mm-pitch pad fields of J1, U19 and U1, whose pad gaps are 0.2 mm (J1 B7–A5 CC1 and B6–A8 SBU1; U19 pads 2/9 to GND 3/8; U1 pins 72–71 VPLL and 73–74 XTALI). FL1 meets it (its only near pad is the partner, 0.45 mm). Leave each pad field within ≈1 mm, with ≤1 mm uncoupled length per line (est.). Write the KiCad clearance rule for tracks only, so that it exempts these pads.
  - Keep each track ≥1 mm (est., ≈10× the 0.10 mm L4–L3 prepreg) from any edge of the L3 plane under it. The likely edges are the Ø7 keep-outs of the holes beside J1, which void L3 too; DRC only stops a track inside a keep-out, not along its rim. The board edge is no concern: the D± pads sit ≈6.9 mm inside it.
- D+ = A6/B6 and D− = A7/B7. Make both duplicated-contact joins on L4 at J1, without vias. Pad order (footprint x, all at footprint y −3.67, 1.14 mm long): B7 D− −0.75, A6 D+ −0.25, A7 D− +0.25, B6 D+ +0.75. The pads alternate, so the two joins cannot both run behind the row.
  - Join D+ A6–B6 behind the row (footprint −y, the side the pair leaves from).
  - Join D− B7–A7 directly in front of the pad tips (they end at footprint y −3.10) with a tented 0.15 mm track. It lies inside the connector body (F.Fab y −3.65…+3.65), under the metal shell: keep its mask intact, with no via or exposed copper there.
  - The pair then leaves side by side: D− from B7, D+ from the A6–B6 join. Each join is 1.0 mm long and leaves one contact as a stub: keep each stub ≤1.5 mm (est.) beyond the junction and make the two equal.
  - Fallback only if the in-front join cannot be made: one via pair on D− (stub ≤1 mm, est.), recorded here.
- Nets are USBC_D± from the connector to the choke and USB_D± from the choke to the MCU.
- ESD array (DQA0010A project land pattern): flow-through, D+ on pads 2/9, D− on 1/10, CC1 on 4/7, CC2 on 5/6, GND on 3/8.
  - ESD return (TI SLVSBO7O Fig. 7-11 p.17; E Part C m4): join GND pads 3 and 8 with copper through the package centre and run that strip out at both ends, between the D+ and CC1 lanes, short and wide. Put one GND via to L3 at each end, beside the pad and never in it, within ≈1 mm of the pad end (est.). Spread the lanes there so the via keeps ≥0.45 mm from the pair. Where that does not fit within ≈1 mm, ≈0.2 mm (the pads' own gap) is the one accepted exception to the pair's clearance.
- J1 → U19 is the protected segment, before the clamp: USBC_D±, CC1, CC2 (TI SLVSBO7O §7.4.1 p.16).
  - Route it as short and straight as possible, with rounded corners (arcs, the largest radius that fits; no 90° corners).
  - Branch these nets only beyond U19: R289/TP15 off pad 7, R290/TP16 off pad 6, FL1 and R295/R296 off pads 9/10. Never branch between J1 and U19.
  - Keep every unprotected trace away from it on L1 and L4, never parallel: ≥0.45 mm, ≥1 mm where possible (est.; TI gives no figure). GND, the shell and the connector VBUS net (Net-(D2-K)) are exempt.
- CC1 crossing: at J1, CC1 (A5, footprint x −1.25) is on the D− side of the pair and CC2 (B5, +1.75) on the D+ side, but U19's lanes run D− (1/10), D+ (2/9), GND (3/8), CC1 (4/7), CC2 (5/6). So turn U19's CC lanes toward CC2 and let CC1 cross the pair on L1: two vias, crossing at 90°, vias ≥0.45 mm from the pair. CC carries only DC (5.1 kΩ Rd), so these vias need no return via of their own; add one only where it fits ≥0.45 mm from the pair. Never swap the pair between J1 and U19, or CC2 would have to cross both the pair and CC1.
- Pair order: with J1, U19, FL1 and U1 all on L4, the pair leaves J1 and enters U19 with D− on the left (heading into the board), but FL1 (pads 1 D− / 4 D+, same end) and U1 (72 D+ / 73 D−) both need D+ on the left. No rotation changes this, so one D± swap through a via pair is unavoidable. With the present FL1 pinning it falls between U19 and FL1, on USBC_D±. Developer to decide before routing:
  - (a) keep the schematic and put the swap between U19 and FL1; or
  - (b) swap FL1's windings on the schematic (USBC_D+ on pad 1 → USB_D+ on 2, USBC_D− on 4 → USB_D− on 3; R295/R296 follow their windings; the choke is symmetric, dots on ① and ④, E§3) and put the swap between FL1 and U1, on USB_D±.
- Layer changes (the D± swap and the CC1 crossing):
  - An L1 segment is referenced to L2, not L3. In the strip L2 is GND with 3V3D and 1V2 islands (§3), so the L2 copper under every L1 USB or CC segment, and ≥1 mm (est.) either side of it, must be solid GND, with no island and no island edge.
  - Take D+ and D− through identical via pairs (L4 → L1 → L4). Give each signal via its own GND stitching via (joining the L2 and L3 GND), centre ≤1 mm (est.) from it, placed the same way on both lines and ≥0.45 mm edge to edge from the pair's tracks and vias. The 0.45 mm via pads do not fit at the 0.3 mm pair pitch, so the pair spreads at each via pair: keep the spread short and identical on both lines.
  - Matched via pairs add no skew, but count their barrels in the length (two per line, ≈3.2 mm, est.).
  - The stack is symmetric (35 µm over 0.10 mm prepreg on L1 and on L4), so 0.15/0.15 on L1 over L2 is the same ≈89.8 Ω.
- Choke: connector-side pads 1 (D−) and 4 (D+) share one end, so the pair runs straight through. The unfitted 0 Ω 0402 bypasses R295 (FL1.1–2, D−) and R296 (FL1.4–3, D+), a hand-fit fallback, sit right beside FL1 as mirror images. Each line runs through its bypass pad and on into the choke pad: the pad is in the path, with no branch stub (≈0.1 pF per pad, est., E Part B F5-10). Make the D+ and D− detours identical, so the skew stays ≤0.15 mm.
- At U1 (LQFP-100, 0.5 mm pitch): 71 VPLL (R33, C48, C49), 72 D+, 73 D−, 74 XTALI (Y1.1, C23), 75 XTALO (R341 → Y1.3/C24; corner pin).
  - Take the pair straight out from 72/73, at right angles to the package edge.
  - Put Y1, C23, C24 and R341 on the pin-75 (corner) side and the VPLL parts on the pin-70 side (§8).
  - Once clear of the pads, keep the pair ≥2 mm (est., as §8; 2.54 mm where there is room, and never under 1.27 mm / 50 mil; practice, not an HPMicro figure) from Y1, C23, C24, R341 and the XTALI/XTALO traces. Never route it between or under the crystal parts or the VPLL parts.
  - PB00–PB02 (pins 63/62/61) are only 4.5–5.5 mm from pin 72. Fan R1–R3/C1–C3 away from the pair, toward pin 60, so Z_A–Z_C keep their ≥5 mm (§4).
- One 5.1 kΩ per CC pin, never shared. SBU open. Shell to GND.
- J1 copper (J1 is on L4, so its pads and fan-out are on L4):
  - VBUS sites A4/B9 and A9/B4 (footprint x ±2.40) lie either side of the CC/D/SBU pads. Give each ≥2 vias of 0.3/0.6 mm just behind its pad, never in it, and join the two sites on L1 (POWER_IN, ≥0.8 mm), enough for the 1.27 A limit (est.). Never join them behind the pad row on L4, across the signal fan-out, or on L3.
  - GND sites A1/B12 and A12/B1 (footprint x ±3.20): ≥2 GND vias to L3 each, within ≈1 mm of the pad (est.).
  - Lead every pad out to the rear (footprint −y). Apart from the tented D− join, put no vias, no exposed copper and no copper other than GND on L4 under J1's body: the shell is metal (HRO: Ni-plated, 0.10 mm coplanarity) and mask alone is not insulation.
  - Shell slots (SH, GND): 4-spoke thermal reliefs (spokes ≥0.4 mm) to the GND copper on every layer, not solid, so the legs take solder and can be reworked; one GND via beside each slot.
    - Their annular ring is 0.15 mm (pads 0.9 × 2.0 / 0.9 × 1.7 mm over 0.6 × 1.7 / 0.6 × 1.4 mm slots). That is exactly JLC's absolute minimum for 1 oz multilayer (0.20 mm recommended; JLC PCB capabilities, PTH annular ring), so JLC's DFM will flag it (§13). Developer to decide: accept it, or widen the four SH pads in the project footprint to 1.0 mm (1.0 × 2.1 and 1.0 × 1.8 mm, ring 0.20; KiCad's stock HRO footprint also uses 1.0 mm-wide SH pads), keeping HRO's slot sizes and positions.
  - The shell legs carry the plug forces (insertion 0.5–2.0 kgf, removal 0.8–2.0 kgf, HRO note 3), so they must be soldered. They are 1.01 mm long (HRO "4-1.01"), so they stop inside the 1.6 mm board and no wave or selective solder reaches them, and the footprint is `attr smd` with no paste on the slots. How they get solder (paste on the four SH pads in the project footprint, F.Paste becoming B.Paste once flipped: pin-in-paste; or a PCBA remark) is the Developer decision under Order settings (§13). Reflow limit 260 °C peak for ≤10 s (HRO note 6). The slots meet JLC's plated-slot limits (≥0.5 mm wide, length ≥2 × width).
- Return cluster at J1: J1's GND and shell vias, D2's anode via (§8) and U19's GND vias together take ESD current into the planes at J1, so it never flows past the MCU, the crystal or the ADC corner. Keep L2 under J1, D2, U19 and FL1 solid GND, with no 3V3D/1V2 island.

## 10. Test pads and the pogo fixture
- Probes: P100-E2 (100 owned, Developer 2026-11-25). Reseller data, unverified:
  - head Ø1.5 mm, 90° cone;
  - length 33.3 mm, stroke 6.5 mm, 3 A;
  - receptacle / mounting hole Ø1.7 mm;
  - minimum pitch 2.54 mm.
  - Spring force is not stated: typically ≈1–2 N for this size (est.). Measure one.
- Footprint: `tiramisu-footprints:TestPoint_Pad_D2.5mm_Pogo_P100` on all 26 test points (TP1–TP26, 2026-11-25).
  - A Ø2.5 mm pad (Developer's size, 2026-11-18) on copper and mask only, no paste, so the gold stays flat for the cone point.
  - A Ø4.0 mm courtyard: probes ≥4.0 mm apart, other parts ≥0.75 mm from the pad.
  - Silk ring Ø3.2 mm; the fab layer marks the Ø1.5 mm head.
  - Excluded from the BOM and the placement file.
  - Silk: flipped to B.Cu, the Reference (1 mm text, 0.15 mm stroke, at y −2.6 on F.SilkS) moves to B.SilkS, mirrored so it reads from the bottom. Keep it at the default position and place every pad in the same orientation: at 5.08 mm pitch it then clears the neighbour's Ø3.2 ring (outer edge r 1.66) by ≈0.25 mm (est.). Two pads facing opposite ways can put both labels in one gap, and a tighter pitch collides. Run the DRC silk-overlap check, and check the bottom silk in JLC's Gerber viewer.
  - The signal name is the TP's Value field (e.g. TP24 "TIMING"). It already lands on B.Fab at y +2.6 for the fixture drawing and hand bring-up: keep it visible there. Copy it to B.SilkS only where it fits (SOLVER_BUSY does not fit at 5.08 mm).
- Placement:
  - All probed pads on one side, the bottom (flip the footprint to B.Cu), in the strip, so one fixture reaches them all.
  - Grid: centres on a 2.54 mm grid whose origin is H1's centre, with the axes parallel to the board edges. H4 only checks rotation: H1→H4 is 179.0 × 148.0 mm, not a multiple of 2.54 mm (H4 stays at its corner when J1's holes are placed, §14; only if the final outline moves it, §2, can it go onto the H1 grid).
  - Spacing ≥4.0 mm (courtyard), ≥5.08 mm for a hand-drilled block. On the grid both mean ≥5.08 mm orthogonal (5.68 mm at a 5.08/2.54 offset): the 2.54/2.54 diagonal (3.59 mm) overlaps the Ø4.0 courtyards. ≥4.0 mm matters only for an off-grid pad.
  - Band (from today's lattice and outline; recheck when the strip, outline and top holes are final): the top sensor row is at y +46.75, so over the array (|x| ≤ 76.5) probe centres go at y ≥ +71.75 (25 mm), preferably ≥ +76.75 (30 mm). On the H1 grid (y = −66.25 + 2.54·n) the 5.08 mm rows are +73.45, +78.53 and +83.61. At +83.61 the pad edge is 1.9 mm inside the +86.75 edge.
  - Probe-block area (est., provisional until the outline, strip and top holes are final). The 26 pads at 5.08 mm pitch fit as either:
    - 3 rows × 9 at y +73.45 / +78.53 / +83.61: ≈40.6 × 10.2 mm between centres, ≈44.6 × 14.2 mm of courtyard. The +73.45 row is 26.7 mm from the top sensor row, under the preferred 30 mm.
    - 2 rows × 13 at +78.53 / +83.61, every pad ≥30 mm from the dies: ≈61.0 × 5.1 mm between centres, ≈65.0 × 9.1 mm of courtyard.
    - The block may be split into its three groups (rig cluster, programming / debug, power and bring-up), but each group stays in the band. Put the rig cluster at the end nearest a top-edge hole (Force, below).
    - No other B.Cu part inside the block area. Keep tall B-side parts (J1, SW1) outside it (Probe-plate clearance, below).
    - Every pad centre ≥5.75 mm from each M3 hole centre: hole courtyard r 3.75 + pad courtyard r 2.0 (the copper keep-out itself is r 3.5). Use ≥6.0 mm if the keep-out is widened to Ø8 for a washer.
    - The block needs the same top ≈15 mm of the strip (y +71.75…+86.75) as J1, the top-edge holes and LDO-A (y ≥ +76.75 over the array). Reserve them together before placing the rest of the strip: first J1, then the holes that flank it, then LDO-A and the block.
  - No via in a pad: connect with a short trace. No part inside a courtyard.
  - Pad order. A probe, clip or scope spring that slips can bridge two neighbouring pads. A neighbour is any pad whose centre is <7.5 mm away, diagonals included (est., about two probe pitches): on the 2.54 mm grid the 5.08, 5.68 and 7.18 mm positions. A pair that must not be neighbours is therefore ≥7.62 mm (three grid steps) apart.
    - TP10 (VBUS_IN), TP17 (5V) and TP19 (LDO-A input) are never neighbours of TP20 (3V3D), TP21 (1V2), TP22 (3V3A) or any pad that goes straight to an MCU pin (TP1–TP8, TP23–TP26). Preferably they are not neighbours of TP9 or TP18 either (each reaches the MCU through 1 kΩ: R32 to BOOT1, R302 to PA20). HPM5300 DS Table 8 gives VIO_Bxx, VPMC, VANA and VREFH 3.6 V abs. max, and VIH max = VDDIO (Table 24).
    - TP20 (3V3D) and TP22 (3V3A) are never neighbours of TP21 (1V2): VDD_SOC is 1.3 V abs. max.
    - GND pads (TP12–TP14) are never neighbours of TP10, TP17, TP19, TP20 or TP21. The one exception is the VBUS_IN probe-and-ground pair: TP14 beside TP10. TP14 is then never a neighbour of TP17, TP19 or TP20 (for TP21 see 1V2 scope access).
      - Reason (E§15 m29, E Part C m29): a hard short of 5V on a running board (at TP17 or TP19, or at TP10 through the eFuse) collapses 5V while 3V3D and 3V3A stay charged. U20 and U22 then see VOUT > VIN + 0.3 V, beyond the TLV75901 abs. max (SBVS352A §6.1), with a reverse peak of ≈4–20 A (est.).
      - TP20 is included as ordinary practice: a slip there reverse-biases only U21, bounded at ≤7.5 µJ (est., E Part C R5).
    - Buffer pads that may sit beside the 5 V pads, between them and the rest: TP11 (FAULT, 100 kΩ to VBUS_IN; it sits at VBUS_IN unless the eFuse is in fault) and TP15/TP16 (CC1/CC2, 5.1 kΩ to GND).
    - TP18 (LDO-A EN) may be a neighbour of TP20 (3V3D), so the bench clip that forces LDO-A on (E Part C R7, Q1) is short and easy to fit. Bridging them equals fitting R301 at 0 Ω: EN is held high whenever 3V3D is up, overriding every firmware shut-off of 3V3A (pre-configuration, suspend, a failed self-check). Bench use only: it breaks the 100 mA / 50 µC rules. An accidental slip TP18↔TP20, or TP18 to GND, costs at most 3.3 mA / 10.9 mW in R302 (PA20 driven low or high respectively), within its 38.8 mW derated rating (E Part B F5-25).
  - 1V2 scope access (E§13: 1V2 ≥1.150 V through the clock steps, power-up peak ≤1.280 V, only 20 mV under the VDD_SOC 1.3 V abs. max in HPM5300 DS Table 8 p.48). A long ground lead adds ringing and pickup larger than this margin (est.), so the capture needs a short ground return. Developer to decide:
    - Option A: TP14 (GND) between TP10 and TP21, in line on 5.08 mm steps (TP10 – TP14 – TP21). TP21 is then 10.16 mm from TP10, so not its neighbour; this is the second exception to the no-GND rule. It is safe: a slip TP21→TP14 only shorts U21's output, which folds back to ISC ≈770 mA typ (TLV759P SBVS352A p.5, §8.3) with VOUT < VIN, so there is no reverse bias (unlike m29). U20 (ICL ≥1.22 A) still carries 3V3D (est.). TP21 stays ≥7.5 mm from TP10, TP17, TP19, TP20 and TP22.
    - Option B: no GND beside TP21. Take the E§13 1V2 captures at C47 instead (the /Processor/ 4.7 µF 0603 where 1V2 reaches the MCU, not C348 at U21): probe C47 pad 1 with a ≈5 mm ground spring on pad 2 (GND), on L4. Keep both C47 pads reachable from the bottom, with no part closer than ≈2 mm on the probe side.
    - Either way: 20 MHz bandwidth limit and the ground spring, never the long ground lead.
  - Magnetic: P100 springs are probably steel; check one with a magnet. For programming and bring-up keep the probe block in the strip, ≥25 mm from the nearest die (the steel rule), preferably ≥30 mm. During gantry runs E§12 is stricter: no steel within 500 mm below the dies, and only brass, nylon, titanium or aluminium within 100 mm of the magnet path. Every pad on this board is within ≈55 mm (est.) of the pen area (≤47.5 mm in y, ≈55 mm at the strip corners), so steel P100s must not touch the rig cluster during a run.
    - Developer to decide the rig-cluster contact during runs, because the calibration plan (Force, below, and gantry.md: "probe only the rig cluster during calibration") assumes P100s. Options: non-magnetic spring contacts (BeCu springs, magnet-checked), or soldered fine wires.
  - Force: 26 probes at ≈1–2 N is ≈26–50 N (est.), so clamp the board on its bosses. During gantry calibration contact only the rig cluster below (non-magnetic contacts, see Magnetic), so the force goes into a boss and never bends the array. A force present during calibration but not in use turns into position bias.
    - Rig-cluster pad centres go 5.75–10 mm from the centre of a top-edge hole (H3, H4, H6, or the moved top holes; ≈35–38 mm from the dies). 5.75 mm = hole courtyard r 3.75 + pad courtyard r 2.0; it also clears the Ø6 case boss drawn on B.Fab. The other holes are too close to the dies for the band: H5 and H7 ≈11.8 mm, H1 and H8 ≈15.6 mm, H2 ≈18.6 mm.
  - Full-block fixture (programming / bring-up): back the board from the top over the strip with a flat plate, hold-down fingers within ≈10 mm of the probe block, or pressure on the H3/H4/H6 keep-outs. Never press on the array. L1 in the strip carries no parts (§15) except the L1 pads of J1's four plated shell slots and any solder that wicks through them (the 1.01 mm legs stop inside the board, §9): relieve the plate there. Any backing within 25 mm of the dies (top row y +46.75) is nylon or brass.
  - Probe-plate clearance: the P100 stroke is 6.5 mm (working ≈4.3 mm, est.). The plate clears the tallest B-side part under it by ≥1 mm, or is pocketed: J1 (3.26 mm, HRO drawing), SW1 (2.0 mm), the MCU (LQFP-100, ≈1.6 mm, est.). Keep tall B-side parts out of the probe-block area where possible. A plate fitted during a gantry run (rig cluster only) must also clear the USB-C plug overmould.
  - Fixture build: the CPL leaves the test pads out (footprint attribute exclude_from_pos_files), so take the TP1–TP26 centres from the IPC-D-356 export or a short pcbnew script, relative to H1 (origin) with the axis direction set by H4. KiCad gives top-view coordinates and the plate seen from below is mirrored in x: check the drilling coordinates against a 1:1 print of B.Cu (bottom view) before drilling.
- Pads, by use:

| Group | Pads |
|---|---|
| Rig cluster (gantry runs) | TP24 TIMING (PA16), TP25 SYNC (PA17), TP26 SOLVER_BUSY (PA30), TP9 BOOT1 (ISP strap the rig drives), TP12 GND. No 3V3D pad: the rig powers its isolator's tablet side (E§12, Developer 2026-11-25) |
| Programming / debug | TP1 UART0_TX, TP2 UART0_RX, TP3–TP7 JTAG TDO/TDI/TCK/TMS/TRST, TP8 BOOT0 (never driven high: leave it unconnected in the fixture), TP23 PA09 (spare), TP13 GND |
| Power and bring-up | TP10 VBUS_IN (with GND TP14 beside it: the probe-and-ground pair), TP11 FAULT, TP15/TP16 CC1/CC2, TP17 5V, TP19 LDO-A input, TP18 LDO-A EN, TP20 3V3D, TP21 1V2, TP22 3V3A |

  - None on D+/D−, regulator FB nodes, the current-limit pin, the crystal nets, RESETN or WAKEUP.
    - Crystal nets: XTALI (U1.74, Y1.1, C23.2), the Y1.3 / C24.2 / R341 node, and XTALO (R341 to U1.75). A Ø2.5 mm pad over L3 adds ≈1.9 pF (est.) plus its stub and would pull the 8 pF load (E Part B C23–C24). At bring-up XTALI is measured with a ≤1 pF probe at C23 pad 2 (E Part C m7): keep that pad clear of neighbouring parts and reachable by a probe tip on L4.
    - RESETN / WAKEUP (Developer 2026-11-18, E§4: no supervisor, RC, button or pad): RESETN (U1.26) is tied to 3V3D with only its C600 bypass; WAKEUP (U1.27) has only R311 10 kΩ to GND + C599 100 nF. Reset = a USB power cycle, the debug module's reset, or a firmware (software / watchdog) reset (E§12, E Part C R3).
- Pad traces:
  - Signal pads (TP1–TP9, TP11, TP15/TP16, TP18, TP23–TP26) use the Default class (0.15 / 0.15). Power pads keep their net's class, which KiCad applies anyway: TP10, TP17 and TP19 POWER_IN (≥0.8 mm); TP20, TP21 and TP22 POWER. Never narrow a power-pad tap to 0.15 mm.
  - U1's test-pad pins: 1–4 TDI, TDO, TRST, PA09; 18 BOOT1 (through R32 to TP9); 19 BOOT0 (TP8); 24/25 UART RX/TX; 78 SOLVER_BUSY; 97–100 SYNC, TIMING, TMS, TCK. The ADC pins are 45–54 and 58–63, round the pin-50/51 corner.
  - Place U1 with its pin 76–100 side toward the top edge (probe block and USB-C) and its pin 26–50 side toward the array. The test-pad lines then leave the 76–100 and 1–25 sides, away from the ADC corner and the Z fan-in. U1 is on L4, so name its sides by pin number, never as left / top.
  - Every U1 test-pad line counts as asynchronous for the Z class's ≤5 fF rule: SYNC (TP25, rig-driven), TIMING (TP24), SOLVER_BUSY (TP26), UART (TP1/TP2), JTAG (TP3–TP7) and PA09 (TP23). Keep them out of the 100 Ω / 47 pF filter area and ≥2 mm from every Z net, and never run one parallel to a Z net. Where one must cross a Z net, cross at 90° on L1 with the L2/L3 GND between. (Est., §4: ≈0.2 fF/mm at 2 mm on L4 over L3, so 20 mm of parallel run at 2 mm already takes ≈4 of the 5 fF.)
  - TP26 (pin 78, three pins from XTALO): route it away from Y1, C23/C24 and R341, never between the crystal and pins 74/75, and ≥0.45 mm from the USB pair (§9).
  - No length limit: 150 mm adds ≈1 ns (est.), small against the rig's 16 ns edge stamps (E§12) and JTAG tCK ≥40 ns (HPM5300 DS Table 26). Keep the traces direct anyway.
- Rig drive (E§12, E Part C R3): the rig drives TP25 SYNC and TP9 BOOT1 only while VBUS is on, releases both before it removes VBUS, and has series resistance in its cable. A line held high into an unpowered tablet back-powers the MCU through its input clamps.
  - TP25 goes straight to U1 pin 97 (PA17), with no on-board resistor.
  - TP9 reaches PA03 (U1 pin 18) through R32 1 kΩ, against R29 10 kΩ to GND. Drive it at 3.3 V (VIH max = VDDIO, never 5 V), high or released only, never low: SW1 ties TP9 straight to 3V3D.
  - BOOT1 must still read ≥2.31 V, so R32 plus the cable must be ≤4.29 kΩ (E Part B R32): use ≤2.2 kΩ in the cable (2.50 V at the pin).
- Fixture and bring-up use (wiring in gantry.md §1):
  - TP20 (3V3D) is only the debug probe's voltage reference. Never connect a probe or adapter VCC output to it: never power the tablet from the probe.
  - TP2 (UART0 RX) and TP4–TP7 (TDI, TCK, TMS, TRST) go straight to MCU pins with no series resistor. Plug USB in before connecting or powering the adapter, and disconnect or power down the adapter before unplugging USB. An adapter output held high into an unpowered tablet back-powers the MCU through its input clamps (E§12; the HPM5361 injection-current limit is not checked).
  - JTAG TCK ≤25 MHz at the pins (HPM5300 DS Table 26: tCK ≥40 ns, tTDO ≤15 ns). Through pogo probes or flying leads, start at ≤5 MHz (est.).

## 11. Magnetic rules (all together)
- Capacitors ≥4 mm in-plane from every die. Bulk MLCCs hold far more nickel, so they need more (E Part B, est.):
  - 4.7 µF 1206 (C29823): C31 (VANA, at U1 pin 67) ≥16 mm (F3-13). C333 (eFuse damper, the same part) ≥16 mm too (derived). C31 sits at pin 67, so this also limits how close U1's ADC corner may come to the array.
  - 10 µF 0805 (C380347, ≈0.3 mm³ Ni): C350 (3V3A star point) ≥12 mm (F5-19). It sits where 3V3A fans out to the comb spine, so it is likely the bulk capacitor nearest the array. The other parts of the same line, C26, C27, C40, C48, C347 and C349, ≥12 mm too (derived).
- Regulators, crystal and eFuse ≥15 mm from the nearest die; LDO-A ≥30 mm; the whole USB-C connector J1 (shell and stainless mid plate, HRO drawing note 1-3) ≥25 mm.
  - Measure from the nearest die to the nearest point of the part's body or metal, never to its centre or its pads.
  - For |x| ≤ 76.5 the top sensor row is at y +46.75, so that point must be at y ≥ +58.75 (12 mm), +61.75 (15 mm), +62.75 (16 mm), +71.75 (25 mm) or +76.75 (30 mm). Beyond |x| = 76.5, measure the radius to the corner die.
- No steel, magnets or aluminium plate within 25 mm of the dies. That includes pogo-probe springs (§10) and any shield cans or standoffs.
  - SW1/SW2 (XUNPU TS-1088-AR02016, C720477) count: their cover plate and both domes are stainless steel (grade not stated, drawing p.1). Keep the switch body ≥25 mm from the nearest die (y ≥ +71.75 for |x| ≤ 76.5), preferably ≥30 mm (y ≥ +76.75) like the probe block. At the present outline that is the top 15 mm of the strip, e.g. beside J1 (§8). Check a loose switch with a magnet.
- Case hardware nylon or bare (unplated) brass only. A steel screw at a cell centre costs 147–182 µm of error (model).
- No closed copper loops under the array: comb tines never joined, and no pours in the array on L1/L4.
- Exposed copper: ENIG puts ≈3–6 µm of nickel on every unmasked copper area (est.), so a Ø1 mm fiducial holds about as much Ni as an 0201 MLCC (≈0.0039 mm³, E Part B F1 model). Within 4 mm of a die, leave only component pads exposed: no fiducials, copper logos or text, or other mask openings. Vias are tented (§4) and test pads sit in the strip (§10). Put fiducials in the strip or the board margin, or leave them to JLC's rails.

## 12. Thermal
- Regulators (U20/U21/U22, TLV75901 WSON-6, on L4): ≥8 mm apart, package body to body. Developer to decide: body to body (as written) or centre to centre (≥10 mm); E§4 gives no reference point.
  - Each sits on its own ≥10 × 10 mm GND pour on L4, joined solidly to the thermal pad (pad 7) and pin 3 (TLV759P p.3: "connect the thermal pad to a large area GND plane").
  - Vias around (not in) the pad down to L3 GND (TLV759P §10.1 p.22: "do not place a thermal via directly beneath the thermal pad"). GND stitching vias on ≈5 mm centres round each pour (est.).
  - Junction worst case (E§4: ≈137 K/W, 40 °C in the case, 5.5 V): LDO-A ≤112 °C, LDO-D ≈103 °C, core LDO ≈85 °C; limit 125 °C. RθJA depends on copper area and planes (TLV759P §8.1.6), so these figures need the strip fill below.
  - LDO-A sits ≥30 mm from the dies (§8).
- No other heat source on a regulator's pour (TLV759P §8.1.6: "few or no other heat-generating devices"): no other LDO, no U18 and no U1. LDO-A's pour keeps only its own input/output capacitors and U279 (≤2 mm from its pad, §5). Put R298–R300 at the pour's edge, not its centre, so the 2.2–4.7 Ω thermal lever (E§4) moves heat away from LDO-A.
- Copper fill in the strip: the thermal model (E§10.G) assumes 70–95 % fill on every layer outside the array. Pour the strip on all four layers as §3 sets (L1/L4 GND, L2 GND with the 3V3D/1V2 islands and the 3V3A spine, L3 solid GND), keeping the USB pair's ≥0.45 mm clearance (§9).
- U18 (TPS2553 DRV, RθJA 72 °C/W): ≈33 mW at the 0.47 A worst budget, ≈0.16–0.24 W at the 1.27 A limit (rDS(on) 100–150 mΩ); it thermal-cycles in a hard short. Give it its own GND copper, its PowerPAD tied to L3 GND by short, wide copper (TPS2553 §9.4.1), with vias around (not in) the pad. Keep it off the regulator pours.
- U1 (LQFP-100, no exposed pad, θJA 50 °C/W ±5 %, ≈+15 K at ≈0.3 W) sheds its heat through its leads. Give each of its 14 GND pins (VSS, DCDC_GND pin 28, VREFL pin 64) its own via to L3 (est., general practice). Keep U1 off the regulator pours.
- Spread the strip's heat sources along x; never stack them in one spot (model G: LDO-A 0.28, LDO-D 0.24, core LDO 0.24, MCU 0.24 W, E§10.G).
- Temperature-limited parts. Worst case, the board at the regulator pins reaches ≈89 °C (LDO-A), ≈82 °C (LDO-D) and ≈70 °C (core LDO) (TJ − ψJB·PD, ψJB 45 °C/W, est., E§15 m19).
  - Capacitors on or beside a regulator pour: ≥X6S, X7R on the LDO-A pour. The fitted strip parts meet this (C332–C350 and C611 are X7R).
  - The only X5R parts (C52923 line, CL05A105KA5NQNC, rated −55…+85 °C) stay off every regulator pour, where they run ≤70–75 °C (est., E Part B F2-13, F5-04): C334 (1 µF at the eFuse OUT, net 5V) and C598 (INJ: at the R310 / strip end, or ≥4 mm from any die if it goes near U17). The 16 mux 1 µF under the array are not affected. If C334 has to sit on a pour, first change it in the schematic to 0603 X7R C29936 (CL10B105KA8NNNC).
  - D3 (B5819W, A on 3V3A, K on 3V3D) never on LDO-A's pour. Hot, its current at a 130 mV rail gap rises from ≈1 mA (60 °C) to ≈7–19 mA (100 °C) (est.); LDO-A then takes part of the 3V3D load and heats its own pour (positive feedback). Near LDO-D it is benign (E Part C m11).
  - J1 (HRO note 5: operating −30…+80 °C), D5/D6 (KT-0603, Topr −40…+85 °C) and FB2 (E Part B F5-08 assumes its location stays ≤55 °C): off the regulator pours and away from LDO-A and LDO-D.
- The array's top row runs ≈11 °C above ambient (bottom row ≈3.6 °C), because ≈1.1 W is dissipated in the strip (E§10.G). Do not crowd the regulators against the array edge.
  - These figures stay (est.) until model G is re-run. It set the array's L2 copper to 40 % along x and 4 % along y: the comb turned 90°. The real tines run along y, one per column, with narrow GND strips only under the L1 S-bus runs and the rest of each gap bare (§3). Real L2 fill is ≈12–24 % along y from the tines, plus the strips, and ≤5 % along x (est.): more copper along y than the model assumed, which probably flattens the gradient.
  - After the trial route (§14), re-run `thermal-2026-11-14/` with the real L1–L4 fill. Then re-check the "do not crowd" margin, the E§10.H bias figures and the nine E§11 heat-map sites against the result. The magnetic distances (§8, §11) are not affected.

## 13. Checks during and after layout
- One-shot board (E§1): no evaluation board, no respin. After layout every fix must be firmware, BOM, rework or mechanical. Place and route every unfitted part and option site like a fitted part, and never delete one to free space:
  - the 3V3D selector twins R18 / R21 / R23 beside the fitted R17 / R20 / R22, each pair on one node (VIO_ADC, the FB1 input, VREFH), so either part can be fitted (never both, E§15 Q1);
  - R301 (1 kΩ, 3V3D to LDO-A EN, bring-up option) at U22 pin 4;
  - the USB bypasses R295 / R296 across FL1 (§9);
  - C612 (22 nF) beside the fitted 0 Ω R342 at U17 pin 5 (Y4P_RAW). It sits under the array, so it keeps ≥4 mm from every die (§5);
  - the fitted 0 Ω R341 in the XTALO path (§8), so a series resistor can replace it.
- After "Update PCB": 1,277 footprints = 1,235 fitted + 7 DNP (R18, R21, R23, R295, R296, R301, C612) + 26 test pads + 9 holes. Run DRC with schematic parity on: 0 parity errors, 0 unconnected items.
- KiCad net classes per §4 before routing. DRC clean, including the hole keep-outs and courtyards.
- Before routing, write the cross-class rules in `tiramisu-prod-pcb.kicad_dru`. Net classes alone cannot set them:
  - Z ↔ USB ≥5 mm; Z ↔ Y1, C23, C24, R341 and the XTAL nets ≥5 mm; Z ↔ SBUS ≥2 mm; USB ↔ all other copper ≥0.45 mm (§4, §8, §9).
  - No Z vias anywhere (§4, §7): a custom rule that disallows vias on the Z class over the whole board.
  - USB_D± and USBC_D± end in +/−, so KiCad treats them as differential pairs: route them with the pair router and check skew with the length tuner.
- Check by eye what DRC cannot:
  - KiCad checks clearance per layer, so check Z (L4) ≥2 mm from parallel S-bus runs on L1.
  - The Z class starts at R1–R16. U1 pins 72 (USB_D+) and 74 (XTALI) are 4.5 / 5.5 mm from pin 63 (PB00) on the same side, so check the ADC_IN fan-out at the MCU.
  - Coupling from any asynchronous net to a Z net ≤5 fF (§4): review every parallel run.
- Distance script, run after placement and again after any move, measuring each part body to the nearest die:
  - every capacitor footprint on the board, fitted or not, ≥4.0 mm: this includes the unfitted C612, the 32 mux capacitors (C50–C57, C122–C129, C194–C201, C266–C273) and C598 if it goes near U17;
  - regulators, crystal and eFuse ≥15 mm; LDO-A ≥30 mm; USB-C shell ≥25 mm beyond the last sensor row; pogo block ≥25 mm, preferably ≥30 (§8, §10, §11);
  - every 10 µF 0805 (C26, C27, C40, C48, C347, C349, C350) ≥12 mm, the 4.7 µF 1206 parts C31 and C333 ≥16 mm, and the ferrite parts FB1, FB2 and FL1 ≥15 mm (E Part B F5-19, F3-13; §8; est.).
- After placement, measure and record the rules DRC cannot check (E Part C §6):
  - USB and input: U19 ≤5 mm from J1 (§9); D1 ≤3 mm from U18 pin 6 (IN); D2 at J1's VBUS pins (A4/A9/B4/B9), as close as placement allows; R293 (ILIM) Kelvin-connected to U18 pin 5 (GND); no capacitor on Net-(D2-K) (§8).
  - ADC: R1–R16 (100 Ω) and C1–C16 (47 pF) ≤3 mm from U1 pins 45–54 and 58–63, each 47 pF on its own GND via, identical on all 16 (§6); R24–R28 ≤5 mm from U1 pins 11–14 and 6 (E Part B F2-03).
  - MCU: C34 / C43 / C49 (100 nF) ≤1 mm from pins 67 / 65 / 71 (E Part B F3-04); Y1, C23/C24 and R341 ≤5 mm from pins 74/75; every other §8 decoupler at its pin.
  - Power and thermal: the three TLV75901 ≥8 mm apart, each on its own ≥10 × 10 mm pour with vias around (not in) the pad, input and output capacitors at the pins (§8, §12); D3 (B5819W) not on LDO-A's pour (E Part C m11); no X5R part (C334, C598) on a regulator pour (E Part B, m19).
  - Array: the cell-centre stacks (§5) and H9's radial parts (§2); the placed sensors, mux groups and Y assignments match `sensor_map.csv`.
- Visual check that no comb tine end is joined, that L3 is unbroken under the USB pair, the Z nets and the S-bus, and that every L1 S-bus run has an L2 GND strip under it (overlay L1 on L2; §3, §7).
- Edge.Cuts at the USB-C line; Z lengths extracted (§6); USB length ≤30 mm and skew ≤0.15 mm (§9).
- 3D view: every L1 part within §2's heights (≤1.0 mm; the SOT-23 sensors ≤1.25 mm). KiCad's SOT-23-3 model has the SOT-23 shape, so the sensor check needs a custom ≤1.25 mm SOT23-3L model (E Part C m1).
- Silkscreen and marking:
  - No reference designators inside the array on either side: there is no room, and JLC clips silk on pads. Keep them on F.Fab/B.Fab for the assembly drawing and show them in the strip where they fit.
  - Text ≥1.0 mm high with a ≥0.15 mm line, ≥0.15 mm from pads (JLC minimums, check at order).
  - Pin-1 marks on U1, U2–U17, U18–U22 and FL1, and a dot at pin 1 of each M601Z (U270–U279). The Hall sensors need none (one orientation).
  - D5/D6: a "K" mark at KiCad pad 1, the GND side. The KT-0603 datasheet numbers terminal 1 as the anode (E Part C m26).
  - A TPn label beside each pogo pad on B.SilkS, outside the Ø3.2 mm ring.
  - Datum marks at H1 and H4 (§2, §10).
  - In the strip, on B.Silkscreen: the name, Rev and date listed in §15 (Silkscreen; the Rev also matches the schematic title blocks), a Test/Sale check box and a serial write-in field.
- Before ordering (E§13):
  - Overlay J1's footprint (`…_HRO2020`) on HRO's 2020-12-08 drawing (±0.05 mm).
  - Ohmmeter on a loose WCM2012F2SF, ideally before routing the USB pair: 1–2 and 4–3 ≈0.3 Ω, 1–4 open. §9's straight-through routing assumes this pairing (E§3). If it differs, the pair crosses: fix the footprint numbering and the route.
  - JLC impedance calculator: JLC04161H-3313, 1.6 mm, edge-coupled coated microstrip on L4 referenced to L3, 0.15 / 0.15 mm. Record the result next to the 89.8 Ω in §4/§9 (a field-solver estimate with mask gives ≈87.5 Ω, est.). USB 2.0 allows 90 Ω ±15 % (76.5–103.5 Ω) and JLC holds ±10 %, so change the USB class (§4) and §9 before routing if the result falls outside 85–94 Ω.
- Order files (E§15 A1–A4, m24):
  - Fabrication Toolkit 5.3.1 (5.2.0 aborts on KiCad 10 at any non-90° rotation), with "Exclude DNP components from BOM" ticked.
  - Base build: CPL 1,235 rows; BOM 42 lines / 1,235 parts. R17, R20, R22, R33 and R298–R300 present; R18, R21, R23, R295, R296, R301 and C612 absent. Test pads and holes stay out through their footprint attributes (exclude from BOM and position files).
  - Sale build: FT ignores KiCad 10 design variants. Either delete the 40 test-only parts (U270–U279, R312–R329, R335, R340, C602–C611) from FT's bom.csv (fixing the quantities) and positions.csv, or use the variant-aware exports: BOM preset "JLC", variant Sale, CSV; `kicad-cli pcb export pos --variant Sale --exclude-dnp --format csv --units mm`, columns renamed Designator / Mid X / Mid Y / Rotation / Layer. Expected: CPL 1,195 rows, BOM 41 lines / 1,195 parts; C18164586 263, C1525 27, C270366 22, C473048 9, no M601Z.
  - Any kicad-cli CPL needs --exclude-dnp: the 7 DNP symbols keep "in position files".
  - A KiCad BOM header must read "Designator": the "JLC" preset writes "Reference", so relabel it in the preset. Never upload a kicad-cli BOM made without `--format-preset CSV`.
  - Four BOM lines exceed JLC's 200 designators per line: 22 nF C1532 (259), 100 nF 0201 C18164586 (272, Sale 263), 1.00 kΩ C270365 (255), SC4702 C52993621 (247). FT splits them at 200; split a KiCad CSV by hand. On JLC's matching page, re-tick both rows of all four and check the totals.
- JLC placement preview, both sides, before confirming the order:
  - Pin 1 or polarity: U1, U2–U17, U18–U22, U270–U279, Y1, FL1, J1, and SC4702 pin 1 on a sample of U23–U269 in every row, all in one rotation (tape quadrant Q3, E Part C m1).
  - D5/D6 cathode mark on KiCad pad 1, the GND side (m26).
  - Diode bands on pad 1 (K): D1 (SMF6.0A) on VBUS_IN, D2 (SMF6.0A) on connector VBUS (Net-(D2-K)), D3 (B5819W) on 3V3D. A reversed SMF6.0A is forward-biased at 5 V: D2 would short the host's VBUS, D1 would short VBUS_IN through FB2. A reversed D3 feeds 3V3D into 3V3A while LDO-A is off.
  - The strip is on L4: check that bottom-side parts are mirrored, not only rotated.
  - Placed: R17, R20, R22, R33, R298–R300. Not placed: the 7 DNP parts.
  - With "Apply automatic translations" ticked, FT adds +270° to footprint names starting LQFP-, TSSOP-, DFN- or USON-10 and +180° to SOT-23. It matches the name without the library, so the project DFN-8 (M601Z) and USON-10 (U19) footprints get the offset too, and their zero orientation may not match JLC's models. FT has no entry for WSON-6, the crystal, USB-C, the choke, SMF/SOD-123, the LEDs or the TS-1088: those go out at the KiCad rotation.
  - Fix a wrong part with an `FT Rotation Offset` field on its footprint, never by rotating it on the board. A kicad-cli CPL carries no offsets, so check every part type.
- Order settings (JLC):
  - JLC04161H-3313 selected explicitly with impedance control on; ENIG; tented vias (§1, §4). Single board, no panel (§2). Ask for the 5 mm rails on the ±x edges only: J1's face overhangs the +y edge by ≈0.46 mm (courtyard ≈0.96 mm), so a rail there would clash.
  - Standard PCBA, both sides (the 0201s force Standard).
  - J1's four shell tabs are plated slots (0.6 × 1.7 mm rear, 0.6 × 1.4 mm front; pads 0.9 × 2.0 / 0.9 × 1.7 mm) with no paste in the footprint (`attr smd`), so reflow leaves them dry. With the top-edge holes (§2) they take the plug forces, and they are the shell's GND contact (§9). Developer to decide: an order remark "J1 TYPE-C-31-M-12: solder the 4 through-hole shell tabs" (confirm that JLC accepts it), or F.Paste on the four SH pads (pin-in-paste) in the project footprint. Check all four fillets on arrival.
  - Remark "Please use a 0.10 mm stencil": TI's DQA0010A example stencil (SLVSBO7O p.30) is based on 0.1 mm. Its 0.565 × 0.2 mm apertures have an area ratio of 0.74 at 0.10 mm but 0.62 at 0.12 mm, below IPC-7525's 0.66 (est.). JLC chooses the PCBA stencil itself, so confirm that it accepts the request.
  - Order number: "specify a location", with "JLCJLCJLCJLC" in silkscreen on L4 in the strip, clear of pads and test-pad courtyards. Never inside the array.
  - Mask colour: the finest pad gaps (≈0.2 mm, est.) clear both JLC bridge minimums, 0.10 mm (green) and 0.13 mm (black, white).
  - JLC DFM on the Gerbers: resolve or accept each mask-bridge, annular-ring and silk warning.
- Update the schematic first if anything has to change, then "Update PCB".
- Project-local only (E§1: teammates share the schematic, nothing may depend on a per-machine library). A footprint created or edited for layout goes in `libraries/footprints/tiramisu-footprints.pretty` and is assigned in the schematic first. That includes a sensor footprint carrying the custom ≤1.25 mm SOT23-3L model. A new 3D model goes in a project folder (for example `libraries/3dmodels/`), referenced as `${KIPRJMOD}/...`, never by an absolute path or a per-user variable. The stock models the project footprints use today (`${KICAD10_3DMODEL_DIR}`) are fine.
- First boards (E§13): run E§13's whole list, and plan the probe access for it with the layout:
  - 3V3D current at 48 MHz with 3V3A off, with and without R18 fitted;
  - 50 hot-plugs with 0.3 m and 2 m cables from a stiff 5.25 V source, VBUS_IN ≤6.5 V;
  - output short 1.08–1.27 A, with FAULT low within 3–11 ms;
  - 1V2 present before reset release, ≥1.150 V while streaming and through the clock steps, power-up peak ≤1.280 V (§10, 1V2 scope access);
  - current at 8 kHz ≤460 mA;
  - a 60 min closed-case soak at 40 °C and 5.5 V with every regulator case ≤100 °C, measuring the LDO-A capacitor temperature during it (E Part C m19);
  - a conducted-emissions pre-scan with ≥6 dB margin;
  - the ESD gun.

## 14. Open before placement
- Generate `sensor_map.csv`, including the PB12–PB14 group assignment.
- Final outline, strip and hole positions.
  - Place H6 on one side of J1 and a partner hole on the other, both ≤15 mm from J1 (est., plug forces, §2). H4 does not move.
  - Developer to decide the partner hole: the nearer corner hole or a tenth M3 hole H10 (options and follow-up in §2, USB-C holes).
  - Fix the glass outline together with the board outline, clear of the M3 pan heads (§2).
- Placement order for the top band and the test pads:
  - First the outline and H1, the origin of the 2.54 mm pad grid, with H4 as the rotation datum (§2, §10). Moving H1 moves every pad off the grid: the smallest outline (§2) moves it 6.0 mm (x −87.5 → −81.5), which is not a multiple of 2.54 mm.
  - Then J1, then the top-edge holes that flank it.
  - Then LDO-A and the probe-block area together (3 × 9 or 2 × 13 pads at 5.08 mm, y ≥ +73.45, rig cluster nearest a top-edge hole, §10).
  - Then the rest of the strip. Place TP17/TP19 with the three 1 Ω LDO-A input resistors (§8) and snap them to the grid once H1 is fixed.
- Case openings for SW1/SW2 and the D5/D6 windows or light pipes (bottom shell or side), set together with the strip placement (§8).
- Nexperia's lead-frame declaration for the muxes (E§15 Q6).
- Magnet test of a loose M601Z before the nine array temperature sensors (U270–U278, test builds) are placed: its lead frame is not stated (E§11). If it is clearly attracted, report it before placement; a weak cling may be only Ni plating.
- Trial route of the bottom sensor row, the right-hand groups and the sixteenth Z, to settle 4 vs 6 layers.
- Trial placement of one mux cell (§5): the courtyard against the four displaced RC stacks, the pin-24 decoupling in the cell-centre keep-in, and the vias of the sensor above it. Run the 4 mm script (§13) on it.
- After the trial route, re-run thermal model G (E§10.G) with the comb's real L2 fill (tines and GND strips along y, not the assumed 40 % along x / 4 % along y), before relying on the ≈11 °C top-row figure or the "do not crowd" margin (§12).
- H9's cell RC parts (§2), including the Developer's choice for its 22 nF, which has no legal position at maximum body size.
- Other open Developer decisions, each settled before the step it gates:
  - mux orientation (a) or (b), after the one-cell trial (§5);
  - margin pours (a) or (b) (§3);
  - the glass reach past the M3 heads, if needed (§2);
  - the D± swap position (§9);
  - J1's shell-tab soldering and SH pad width (§9, §13);
  - 1V2 scope access, option A or B (§10);
  - the rig-cluster contacts for gantry runs (§10);
  - the regulator spacing reference (§12);
  - single- vs double-sided assembly (E§15, §15).
  - These sections still disagree and need one answer each (review 2026-11-26):
    - R32 / R338 (1 kΩ): at the MCU-pin end (§8) or at the switch (§2).
    - The default layer of the ≈6–9 mm sensor OUT run: L1 to a via beside the 1.00 kΩ (§6), or a via at the sensor and L4 (§3, §4).
    - Z (L4) to S-bus (L1) ≥2 mm: in plan view across layers (§4, §13) or only where both are on the same layer (§7).
    - One USB uncoupled-length budget: ≤≈2 mm in total (§4 custom rule) or ≤1 mm per line at each pad field J1 / U19 / U1 (§9).
    - The 100 nF from the 3V3A spine to GND at each L1 S-bus crossing (§3): it would add ≈7–8 capacitors to the schematic.

## 15. Assembly, silkscreen and rework
- **Order:** JLC Standard PCBA, both sides (§3). E§15 still lists single- vs double-sided assembly as the Developer's call. This section follows §3 until he decides.
  - L1: the 247 Hall sensors, the nine array M601Z and their 100 nF. L4: everything else, including the tenth M601Z and every cell RC stack.
  - Two things force Standard: the 0201 parts (Economic's minimum package is 0402) and two-sided placement (Economic is single-sided only). The 0.5 mm-pitch LQFP alone would not force it, because Economic allows 0.4 mm pitch.
  - The Standard reflow peak is 240 ± 5 °C. The TI parts are rated 260 °C (MSL tables).
  - JLC applies X-ray automatically to hidden-joint packages (the WSON, USON and DFN parts), and it adds to the quote.
  - Reflow order (est., ask JLC): L1 first, so its light parts ride inverted through the second pass. L4 (LQFP-100, USB-C, choke) last.
- **CPL:** export both sides with a Layer column: Designator / Mid X / Mid Y / Rotation / Layer (E§15 A1).
  - Leave TP1–TP26 (§10) and the fiducials out of it.
  - For Sale boards, remove the 40 test-only parts (E§15 A1).
- **Stencil:** ask for 0.10 mm on both sides (order remark; check at order what JLC offers).
  - At 0.12 mm, U19's 0.565 × 0.2 mm apertures give an area ratio of ≈0.62, below the IPC-7525 guideline of 0.66. At 0.10 mm it is ≈0.74.
  - TI's DQA0010A example stencil is 0.10 mm. The DRV examples (TLV75901, TPS2553) are 0.125 mm.
  - Keep each footprint's split EP paste windows. Never replace them with one full-pad aperture:
    - WSON-6 (U18, U20–U22): 2 × 0.81 × 0.64 mm;
    - M601 DFN-8: 2 × 0.9 × 0.7 mm;
    - U19 GND pads 3/8: 0.565 × 0.36 mm.
- **Fiducials and rails:** Standard PCBA needs edge rails and fiducials. On a single-board order JLC adds the 5 mm rails (§2), with 1 mm fiducials centred 3.85 mm from the rail edge. Board fiducials are therefore optional. Add them anyway, to help with the 0.5 mm LQFP-100, the USON/DFN parts and the 0201s across a 189 mm board:
  - Put three on each populated side (F.Cu and B.Cu), in an asymmetric L near three board corners, spread as wide as the board allows.
  - Keep them outside the array and outside the Ø7 mm keep-outs of H1–H4, ≥3 mm from the board edge (est.) and ≥1 mm from other copper.
  - ENIG puts nickel on them (≈2.4–4.7e-3 mm³ (est.), about as much as an 0201 MLCC, §11). Keep them ≥4 mm in-plane from every die, as for a capacitor (§11).
  - Footprint: `Fiducial:Fiducial_1mm_Mask2mm` (or `_Mask3mm`), Ø1.0 mm bare copper in a Ø2.0–3.0 mm mask opening, no paste. Flip the bottom set to B.Cu.
  - Add them as schematic symbols (`Mechanical:Fiducial`, FID1–FID6, in_bom no), so that "Update PCB from Schematic" does not delete them.
  - The stock footprint is excluded only from the BOM. Also tick "Exclude from position files", so the fiducials stay out of the CPL and the §13 counts.
  - Add a local pair diagonally across U1 only if JLC's DFM asks for one.
- **SMD spacing (JLC minimums):** from "Minimum Spacing Requirements for SMD Components", updated 2026-09-09. All values are in mm and apply to parts on the same side.
  - How to measure: on a leaded side, from the tip of the outermost pad to the tip of the outermost pad; on a body side, from body edge to body edge.
  - Chip to chip:
    - 0201/0402 with each other: 0.15.
    - Any other pair of 0201/0402/0603/0805: 0.18.
    - Any chip to 1206: 0.25.
    - 1206 to 1206: 0.35.
  - Chip to package: SOT 0.2, SOP/TSSOP 0.4, QFP/LQFP 0.5, QFN 1.0.
  - Package to package:
    - SOT–SOT 0.4, SOP–SOT 0.4, SOP–SOP 0.5.
    - QFN to anything 1.0, QFP–SOT 1.0.
    - QFP–QFP and QFP–SOP 1.25.
  - Packages not in JLC's table (est.):
    - WSON, USON, DFN and the 2016 crystal Y1 count as QFN.
    - TSSOP counts as SOP.
    - SMF (D1/D2), SOD-123 (D3) and the WCM2012 choke FL1 count as a 1206 chip.
    - Keep J1 and SW1/SW2 ≥0.5 from everything.
  - Where it bites:
    - U18 and U20–U22 (WSON): their capacitors, the ILIM resistor and the 1 Ω damper ≥1.0 from the package.
    - U19 (USON): the CC 5.1 kΩ resistors and FL1 ≥1.0 from it.
    - U1 (LQFP): the VDD_SOC, VPLL, I/O, VANA and VREFH capacitors and the Z-filter 100 Ω / 47 pF ≥0.5 from the lead tips.
    - Muxes (TSSOP, L4): the pin-24 1 µF / 100 nF and any neighbouring cell RC parts ≥0.4 from the lead tips.
    - M601Z (DFN, pads reach ±1.2 mm): its 100 nF ≥1.0 from the package. At an array cell it must also meet the 4 mm die rule, so put it radially on a cell axis, centre ≥≈2.8 mm from the cell centre (est.), within the §5 axis limits.
    - The tenth M601Z sits on L4 ≤2 mm from LDO-A's pad (§5). It still needs ≥1.0 from U22's pads.
    - Cell RC stacks: keep the 0201 / 0402 / 0201 ≥0.15 apart.
    - The Hall SOT-23s (L1) and the cell parts (L4) are on opposite sides, so no spacing rule applies between them.
  - Check: draw courtyards or a KiCad custom DRC rule to these gaps. Otherwise measure by hand before the JLC DFM run (§13).
- **Silkscreen:** JLC's legend limits are line ≥0.15 mm, text ≥1.0 mm high (width to height ≈1:6) and pad to silk ≥0.15 mm. The Board Setup changes that enforce them are in §4 (Constraints, Defaults).
  - Stock footprint silk (0.10–0.12 mm) still prints, but it may come out faint. The mask openings clip any silk that lies on pads.
  - B.Silkscreen in the strip (the strip parts are on L4, §3):
    - "TIRAMISU" (E§1), the Rev (the same number as the board-ID code, E§15 A13 and m39) and the date.
    - Reference designators and polarity marks for the strip parts (D5/D6: cathode at pad 1, E§15 m26).
    - "FIT ONE" beside each 3V3A/3V3D selector pair: R17/R18 (VIO_ADC), R20/R21 (VANA, FB1), R22/R23 (VREFH). Fitting both parts of a pair shorts 3V3A to 3V3D (E§15 Q1 fallback).
    - JLC's order number ("JLCJLCJLCJLC" at a specified location, §13 Order settings).
  - Inside the array: hide the sensor and cell RC references, or move them to the Fab layer.
- **Rework and fallback sites:** the board is one-shot (E§1). After layout, every fix must be firmware, BOM, rework or mechanical.
  - Keep the parts below reachable with an iron: no test-pad courtyard, tall part or via field may crowd them. Give each one its silk reference.
  - Q1 selector pairs (0603, E§15 Q1): R17/R18 (VIO_ADC), R20/R21 (VANA), R22/R23 (VREFH).
    - Put each pair side by side. Never fit both parts of a pair.
    - The unfitted R18/R21/R23 have pin 1 on 3V3D. Route that copper fully to their pads, even though they are DNP.
  - R295/R296 (0402 DNP): the FL1 bypasses across each winding (§9).
  - R301 (0402 DNP, 1 kΩ from 3V3D to LDO-A EN): for bring-up only, because forcing LDO-A on breaks the 100 mA limit.
  - R303 (EN pull-down, 10 kΩ 0201): its E§15 A20 fallback is 4.7 kΩ or 2.2 kΩ. Put R301 and R303 both beside TP18. R303 is an 0201, so leave ≥1 mm to its neighbours (est.).
  - C612 (0402 DNP, 22 nF): beside R342 on Y4P_RAW (E§6, Q5).
  - R309 (LDO-A bottom feedback, 0402): 20.5 kΩ power-down fallback (E§4).
  - R294 (USBVBUS top, 0402): 1.00 kΩ fallback (E§4).
  - R293 (eFuse ILIM, 22.0 kΩ 0402): 33 kΩ is the same-pad tightening option (E§4). Keep its Kelvin route to U18 GND (§8) and still leave room for an iron.
  - C341 (LDO-D feed-forward, 22 nF 0402, across R304): 47 nF fallback if a capture shows >40 µC at attach (E§4).
  - R341 (XTALO series 0 Ω, 0402, E m7): may become a series resistor if the crystal drive level proves too high. Keep it reachable inside the ≤5 mm crystal loop (§8).
  - R226/R227: the board-ID divider (0402).
  - R298–R300 (LDO-A input 1 Ω, 0603): current shunt and thermal lever, 2.2–4.7 Ω each (E§4).
- **Reflow and rework limits** (datasheets: KENTO C2286/C2290, YJX C7303340, TAI-TECH WCM2012F2SF §8-2, FH C29823 p.29):
  - LEDs D5/D6 (KT-0603R/W): at most 2 reflows, peak 260 °C for 10 s.
    - If JLC reflows L4 first, or the order is unknown, assembly uses both. In that case: no hot-air or reflow rework on or next to D5/D6. Any hot-air pass near them counts as a reflow.
    - Rework them by iron only, once per LED: ≤300 °C, ≤3 s, iron ≤25 W.
    - Never touch the hot lens or put force on it. Do not bend the board at the LEDs.
    - No ultrasonic cleaning. Clean with an IPA or ethanol wipe, or a soak of ≤1 min.
    - Loose spare LEDs: floor life is 7 days once the bag is opened, at ≤30 °C / 60 %RH. Otherwise bake them: 60 °C for 24 h (reel) or 105 °C for 1 h (bulk).
  - Crystal Y1 and choke FL1: at most 3 reflows each.
  - FL1 hand rework: use hot air (the vendor's preferred method).
    - Use an iron only as a last resort, once: preheat the board to 150 °C, 20 W iron, tip ≤1.0 mm, ≤350 °C, 4–5 s.
    - Never touch the ceramic core.
  - MLCC hand rework (FH datasheet; apply it to all MLCCs):
    - Preheat to within 130 °C of the tip temperature.
    - Iron ≤350 °C and ≤20 W, tip ≈1 mm, ≤3 s per joint.
    - Solder up to ≤½ of the chip thickness.
    - Never touch the ceramic body with the tip.
