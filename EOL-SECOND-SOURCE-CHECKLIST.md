# EOL & Obsolete Component Second-Source 2D Drawing Audit Checklist

> **Engineering Reference Card** · Maintained by **Shenzhen Kangsheng Electronic Technology Co., Ltd.** ([Kangsheng Electronics](https://kangshengelec.com/en))  
> **Scope**: Mandatory mechanical datum, PCB pad/hole coordinate, and internal switch-schematic checks when evaluating second-source candidates for manufacturer-discontinued miniature switches, DC barrel power jacks, 3.5 mm audio jacks, and microSD card sockets.

---

## Why Nominal Dimensions Are Not Enough

When an original component enters **Discontinued**, **Obsolete**, or **End of Life (EOL)** status, matching nominal body length/width or plug diameter on a catalog summary table does **not** guarantee board-level interchangeability. Subtle geometric and circuit differences—such as asymmetric terminal pitches, plastic locating-boss coordinates, barrel centerline height above the PCB, underside copper keep-out zones, or normally-closed vs. normally-open detection switches—cause assembly interference or inverted MCU detection logic if unchecked prior to sample reflow.

Before freezing existing PCB artwork or approving an alternate BOM entry:
1. Confirm the **complete original manufacturer part number and packaging/plating suffix** against the official Product Discontinuance Notice (PDN).
2. Overlay both the **original 2D engineering drawing** and the **candidate A0 / A3 2D mechanical drawing** on a shared coordinate datum (front housing face, PCB top surface, and locating-boss centerline).
3. Qualify physical **free samples** (with shipping paid by the customer; one-reel and split-reel trial orders supported) on actual production PCBs and enclosures.

Full interactive matrix and category comparison directories: **[https://kangshengelec.com/en/cross-reference](https://kangshengelec.com/en/cross-reference)**  
Submit your original part number and 2D drawing for engineering comparison: **[https://kangshengelec.com/en/rfq](https://kangshengelec.com/en/rfq)**

---

## Quick-Audit Matrix: 4 Manufacturer-Confirmed EOL / Obsolete Parts

| Original EOL Part Number | Component Type & Base Spec | Published EOL / Obsolete Status | Critical 2D Drawing & Schematic Audit Points | Kangsheng Catalog & Technical Reference |
|---|---|---|---|---|
| **C&K `PCM12SMTR`** | Subminiature side-actuated SPDT SMT slide switch (`6.7 × 2.6 × 1.4 mm`) | **Littelfuse / C&K `PDN26-5 Rev B`** (`2026-02-16`): discontinued effective `2026-05-08` (last-time ship `2026-08-07`), no factory replacement listed | **1.** Asymmetric signal pad pitch (`3.0 mm` between Pin 1–2 vs. `1.5 mm` between Pin 2–3)<br>**2.** `3.0 mm` PCB locating-boss hole spacing and boss diameter<br>**3.** Side-actuator overhang relative to board edge, `1.4 mm` profile height, and travel<br>**4.** Shell ground solder-tab positions and signal-level rating | • [Slide Switches Catalog](https://kangshengelec.com/en/products/category/slide-switches) (e.g., [`KS-SS-MSK-12C01`](https://kangshengelec.com/en/products/ks-ss-032) PDF + STEP)<br>• [C&K / ALPS Slide Switch Review Guide](https://kangshengelec.com/en/articles/ck-alps-slide-switch-cross-reference-replacement-guide) |
| **Same Sky `PJ-002A-SMT`** *(formerly CUI Devices)* | Horizontal right-angle SMT DC barrel power jack (`14.5 × 9.0 × 11.0 mm`, `Ø2.0 mm` center pin, `16 V DC / 2.5 A`, 3 terminals with shunt switch) | Listed as **Discontinued** on the official Same Sky product page | **1.** `Ø2.0 mm` center pin (mates `5.5 × 2.1 mm` plug; distinct from `Ø2.5 mm` pin for `5.5 × 2.5 mm` plug)<br>**2.** Barrel centerline height above PCB (`6.5 mm` vs. sunk mid-mount cutout)<br>**3.** SMT pad span and asymmetric locating-boss coordinates/diameters<br>**4.** 3-terminal internal shunt-switch break/make polarity and reflow housing polymer | • [DC Power Connectors Catalog](https://kangshengelec.com/en/products/category/dc-power-connectors) (`62` published A0 PDFs)<br>• [`KS-DC-050` Right-Angle 2.0 mm Pin SMT PDF](https://kangshengelec.com/en/products/ks-dc-071) & [`KS-DC-067XM` 8 A LCP PDF](https://kangshengelec.com/en/products/ks-dc-067xm) |
| **Molex `47257-0001`** (`0472570001`) | `3.5 mm` right-angle through-hole stereo switched audio jack (`4 circuits` = TRS + internal switch, for `1.60 mm` PCB thickness) | Listed as **Obsolete** on the official Molex catalog page | **1.** Distinguish `4-circuit` switched stereo TRS (Tip, Ring, Sleeve + switch terminal) from `4-pole` TRRS headset jacks<br>**2.** Pre-insertion vs. post-insertion internal switch continuity schematic<br>**3.** Through-hole pin X/Y spacing from front barrel face, plug centerline height, boss holes, and tail length for `1.60 mm` PCB | • [Audio Jacks Catalog](https://kangshengelec.com/en/products/category/audio-jacks) (`3.5 mm` & `2.5 mm`, `3–11` pins)<br>• [DC & 3.5 mm Audio Jack Switch Oxidation & Durability Guide](https://kangshengelec.com/en/articles/dc-power-jack-audio-jack-switch-oxidation-durability) |
| **Hirose `DM3D-SF(34)`** | Push-Pull microSD card socket (`8` signal contacts + `A/B` card detection switch: open when empty, closed when card inserted) | Specific **`(34)` suffix** marked **End of Life** on `2023-09-30` *(broader `DM3` family is not discontinued across all suffixes—check exact BOM suffix first)* | **1.** `Push-Pull` manual extraction clearance vs. `Push-Push` spring ejection overtravel stroke<br>**2.** Underside PCB copper and exposed-via keep-out zones beneath signal tails and shell<br>**3.** Card-detect (`A/B`) switch state (normally open when empty, closed when card seated) vs. shield-grounded detect designs | • [SD Card Sockets Catalog](https://kangshengelec.com/en/products/category/sd-card-sockets)<br>• [Industrial & IoT microSD / SIM Socket Guide](https://kangshengelec.com/en/articles/industrial-iot-micro-sd-sim-card-socket-selection-guide)<br>• [Submit Suffix & Footprint via RFQ](https://kangshengelec.com/en/rfq) |

---

## Detailed Part-by-Part Engineering Inspection Notes

### 1. `C&K PCM12SMTR` — Subminiature Side-Actuated SPDT SMT Slide Switch

- **Discontinuance Reference**: Littelfuse / C&K Product Discontinuance Notice `PDN26-5 Rev B` (dated February 16, 2026), effective May 8, 2026, last-time ship August 7, 2026, without a factory-designated replacement part.
- **Why Unchecked Replacements Fail on Existing PCBs**:
  - **Asymmetric Terminal Pitch**: On `PCM12SMTR`, the three signal gull-wing leads do **not** sit on a uniform pitch—Pin 1 to Pin 2 measures `3.0 mm`, whereas Pin 2 to Pin 3 measures `1.5 mm` (`4.5 mm` outer span). Selecting a miniature SPDT slide switch with symmetric `1.5 mm / 1.5 mm` or `2.0 mm / 2.0 mm` lead spacing causes Pin 1 to miss its copper pad completely.
  - **Locating-Post Geometry**: Verify whether the PCB includes two `3.0 mm`-spaced non-plated locating holes and confirm post diameter and protrusion depth against board thickness.
  - **Actuator Travel & Enclosure Slot**: Compare actuator knob width, travel (`mm`), protrusion beyond the PCB edge, and `1.4 mm` body height above the board so the housing slider neither binds nor falls short of full contact wipe.
- **Kangsheng Review Entry**: Compare miniature SMD slide switch drawings in [`/en/products/category/slide-switches`](https://kangshengelec.com/en/products/category/slide-switches) (including `KS-SS-MSK` series parts such as [`KS-SS-MSK-12C01`](https://kangshengelec.com/en/products/ks-ss-032) with direct 2D PDF + 3D STEP downloads) or upload your existing PCB footprint via [`/en/rfq`](https://kangshengelec.com/en/rfq).

---

### 2. `Same Sky (formerly CUI Devices) PJ-002A-SMT` — Horizontal SMT DC Barrel Power Jack

- **Discontinuance Reference**: Listed as `Discontinued` on the official Same Sky catalog record (`14.5 × 9.0 × 11.0 mm` housing, `Ø2.0 mm` center pin, rated `16 V DC / 2.5 A`, 3 terminals with internal shunt switch).
- **Why Unchecked Replacements Fail on Existing PCBs**:
  - **Center-Pin Diameter vs. Mating Plug Bore**: A `Ø2.0 mm` center pin mates with a `5.5 × 2.1 mm` barrel plug with controlled spring deflection. Substituting a `Ø2.5 mm` center-pin jack blocks insertion of `5.5 × 2.1 mm` adapters, whereas plugging a `5.5 × 2.5 mm` barrel into a `Ø2.0 mm` pin creates radial play, elevated contact resistance, and localized heating.
  - **Centerline Height & Boss Coordinates**: Confirm the barrel axis height above the PCB (`6.5 mm` on standard surface-mount housings such as [`KS-DC-050`](https://kangshengelec.com/en/products/ks-dc-071) and [`KS-DC-067XM`](https://kangshengelec.com/en/products/ks-dc-067xm), versus recessed mid-mount cutouts) and verify plastic locating-boss diameters—many horizontal SMT DC jacks intentionally use two different boss diameters (e.g., `Ø1.5 mm` front and `Ø1.2 mm` rear) to prevent reverse placement.
  - **Shunt-Switch Schematic & Reflow Polymer**: Trace Terminal 1 (center pin), Terminal 2 (sleeve spring), and Terminal 3 (normally-closed shunt contact that opens when the plug enters) against your battery-disconnect or adapter-detect circuit, and check the housing polymer (`PA9T` / `LCP` vs. `PBT`) against your lead-free reflow profile.
- **Kangsheng Review Entry**: Inspect `62` published A0 2D PDF drawings in [`/en/products/category/dc-power-connectors`](https://kangshengelec.com/en/products/category/dc-power-connectors) or submit your PCB pad coordinates via [`/en/cross-reference`](https://kangshengelec.com/en/cross-reference).

---

### 3. `Molex 47257-0001 (0472570001)` — 3.5 mm Right-Angle Through-Hole Switched Stereo Audio Jack

- **Discontinuance Reference**: Listed as `Obsolete` on the official Molex product page (`3.5 mm` stereo right-angle through-hole phone jack, `4 circuits`, designed for `1.60 mm` PCB thickness).
- **Why Unchecked Replacements Fail on Existing PCBs**:
  - **`4 Circuits` (Switched TRS) vs. `4 Poles` (TRRS)**: In Molex nomenclature, `4 circuits` on `47257-0001` denotes a **3-pole stereo TRS** audio interface (Tip, Ring, Sleeve) plus **1 internal switch terminal**—not a 4-pole TRRS headset/microphone jack. Replacing it with an unswitched 4-pole TRRS jack shorts or misroutes the Ring/Mic and detect nets.
  - **Pre-Insertion vs. Post-Insertion Switch Logic**: Trace on both 2D schematics which audio spring contacts the switch terminal when empty (normally closed) or whether an isolated plastic-actuated detect switch closes upon plug insertion, especially if your MCU firmware polls headphone presence on a pull-up GPIO.
  - **Datum-to-Hole Offsets**: Overlay the front barrel face datum, plug centerline height above the PCB, plastic boss hole diameters, and through-hole solder-tail coordinates on `1.60 mm` board thickness.
- **Kangsheng Review Entry**: Browse `130` `3.5 mm` and `2.5 mm` audio jack models (`3–11` pins, THT & SMT) in [`/en/products/category/audio-jacks`](https://kangshengelec.com/en/products/category/audio-jacks) and review internal switch oxidation considerations in [`/en/articles/dc-power-jack-audio-jack-switch-oxidation-durability`](https://kangshengelec.com/en/articles/dc-power-jack-audio-jack-switch-oxidation-durability).

---

### 4. `Hirose DM3D-SF(34)` — Push-Pull microSD Card Socket with Detection Switch

- **Discontinuance Reference**: Specific `(34)` suffix marked `End of Life` on September 30, 2023. *Note: Other suffixes within the Hirose `DM3` series remain active in distribution; always audit the exact two-digit BOM suffix before initiating a board redesign.*
- **Why Unchecked Replacements Fail on Existing PCBs**:
  - **`Push-Pull` vs. `Push-Push` Ejection Envelope**: `DM3D-SF` uses a manual `Push-Pull` extraction slot. Switching to a hinged or spring `Push-Push` (heart-cam) socket changes both front bezel push-in overtravel (`0.8–1.2 mm` inward stroke required to unlatch) and internal PCB footprint length.
  - **Underside PCB Copper Keep-Out Zones**: MicroSD sockets have low-profile stamped signal beams (`1.10 mm` pitch across Pins 1–8) that deflect downward toward the PCB during card insertion. Verify the candidate 2D drawing's prohibited copper/via region under the socket body to prevent solder-mask abrasion and ground shorts.
  - **Card-Detect (`A/B`) Polarity**: Confirm that the `A` and `B` detection terminals remain **open when empty and closed when the card is seated**, rather than inverted or permanently tied to the metal shield ground.
- **Kangsheng Review Entry**: Review card socket engineering criteria in [`/en/articles/industrial-iot-micro-sd-sim-card-socket-selection-guide`](https://kangshengelec.com/en/articles/industrial-iot-micro-sd-sim-card-socket-selection-guide), check [`/en/products/category/sd-card-sockets`](https://kangshengelec.com/en/products/category/sd-card-sockets), and submit your exact BOM suffix and Gerber footprint layer at [`/en/rfq`](https://kangshengelec.com/en/rfq).

---

## How to Submit a Drawing Audit & Sample Request

To verify a Kangsheng candidate against a discontinued or long-lead part number:
1. Open **[https://kangshengelec.com/en/rfq](https://kangshengelec.com/en/rfq)** (or email `sales@kangshengelec.com`).
2. Attach:
   - Complete original manufacturer part number (including suffix);
   - Original 2D mechanical drawing or existing PCB footprint / enclosure cutout dimensions;
   - Electrical load profile (voltage, continuous/peak current, or logic-level switch wetting current) and reflow/soldering method;
   - Target sample quantity and delivery address (overseas R&D lab or EMS / PCBA plant).
3. **Sample & Trial Terms**: Free samples are provided for engineering qualification, with shipping paid by the customer. Production MOQ is one reel (split-reel trial orders supported), shipped from Dongguan, China (`3–7` days when in stock, within `7` days otherwise).
