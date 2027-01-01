# Hardware Assembly & Maintenance Standard Operating Procedure

## 1. System Hardware Specifications
* **Primary Controller:** MagWLED-2 Board (ESP32-S3 microcontroller running WLED) mounted behind DJ mixer in Unit C.
  * **Output Limits:** Maximum **5A per output channel** (external DC power up to 24V / 10A total; USB-C PD up to 20V / 5A total shared).
  * **Onboard Telemetry:** INA226 voltage/current/wattage monitor visible in WLED **Info** panel and `/json/info`.
  * **Wire Terminals:** Green screw-terminal block accepts **28–16 AWG** wire (select gauge appropriate for current and run length).
* **Power Supply Unit (PSU):** Dedicated 12V DC external power supply sized with headroom above worst-case brightness, with appropriate fusing and shared DC grounds across controller, strips, and any power injection runs.
* **Addressable Lighting:** 12V WS2815 addressable LED strips (black PCB, 60 LEDs/m, IP30) with `+12V`, `DI` (Data In), `BI` (Backup Data In), and `GND`.
* **Mounting Profiles:** Matte black aluminum channels with opal/frosted diffusers.
* **Wiring Harness:** 20 AWG black micro-cables routed along rear interior seams.

---

## 2. Power Channel Routing & Physical Cabling

### Wiring Rules for 12V WS2815 + MagWLED-2
* **Disconnect power before changing wiring or DIP voltage settings.**
* Each MagWLED-2 output exposes 3 terminals (`+`, `D`, `-`). Tie the strip's extra **`BI` (Backup Data In)** pad to **`GND` (`-`)** at the start of each strip run.
* Follow the strip's data-direction arrow when connecting to the input end.
* Keep each output channel safely below **5A** and use WLED's brightness limiter as a software safeguard alongside proper hardware fusing.

### Output Routing
* **Output 1 (Dedicated Unit A):** Runs directly from MagWLED-2 Output 1 screw terminal to **Unit A** (White 4x4 Kallax, 16 Cubes).
* **Output 2 (Units C & B Daisy-Chain):** Runs from MagWLED-2 Output 2 screw terminal to **Unit C** (Horizontal 2x4 DJ Console, 8 Cubes), then bridges across a ~30 cm gap to **Unit B** (Vertical 1x4 Kallax, 4 Cubes).
* **Unit D (Deferred):** 2x4 Kallax (8 Cubes) across the apartment; not wired on the primary controller yet.

```text
[MagWLED-2 Controller — 192.168.86.26]
├── (Output 1, max 5A) ───> [Unit A: 4x4 Kallax (16 Cubes)]
└── (Output 2, max 5A) ───> [Unit C: 2x4 Kallax (8 Cubes)] ───(30 cm Gap Bridge)───> [Unit B: 1x4 Kallax (4 Cubes)]
```
---

## 3. Physical Assembly Guidelines

1. **Profile Installation:** Cut matte black aluminum profiles to exact interior cube widths. Secure profiles under the front top lip of each Kallax cube, pointing LEDs backward at an angle toward the record spines to provide indirect, diffused lighting[cite: 2, 3].
2. **Vinyl Backstops:** Cut high-density EVA foam backstop blocks and insert them at the rear of each cube[cite: 1, 4]. This ensures all record spines sit flush at the front edge of the shelf for uniform illumination[cite: 1, 2].
3. **Wire Concealment:** Route 3-conductor cabling along the rear interior corner joints of each cube frame, secured with micro wire-clips completely hidden behind the record sleeves[cite: 2, 3].

---

## 4. Maintenance & Troubleshooting Procedures

### Procedure A: WLED Controller Disconnection
1. Verify status LED on the MagWLED-2 board[cite: 2, 5].
2. If offline, power cycle the 12V power supply.
3. Confirm the DHCP IP reservation for `192.168.86.26` in Google Home → Devices → Wifi Router → Settings → Advanced networking → DHCP IP reservations.
4. Open `http://192.168.86.26/json/info` to verify WLED responds with `200 OK` and check Wi-Fi RSSI plus INA226 voltage/current readings.

### Procedure B: Individual Cube Segment Failure
1. Inspect the connector and solder pads leading to the non-responsive cube profile.
2. Check WLED Segment Config to verify `start` and `stop` indices match `CUBE_MAP` / Supabase `cubes` in `Architecture.md`.
3. If downstream LEDs stay dark beyond a specific point, replace the first non-responsive section (WS2815 dual-data lines protect downstream LEDs against single-chip failures).

### Procedure C: Configuration Backups & Secret Hygiene
1. Before flashing firmware or modifying segment layouts, export a backup via Config → Security & Updates → Backup configuration.
2. Store raw WLED backup files in Google Drive (not committed to the public GitHub repo) in case they contain Wi-Fi credentials.

## Changelog

### 2027-01-01 — Baseline Backup & LAN Verification Recording
* **WLED Backup Exported:** Exported a WLED configuration/preset backup prior to Kallax cutting and full-grid wiring.
* **DHCP Reservation & API Check:** Reserved `192.168.86.26` for the MagWLED-2 MAC address in Google Wifi / Google Home, then verified `GET /json/info`, `POST /json/state` (conservative bench brightness), state read-back, ambient restore, and `BrightLights` local HTTP trigger flow.
* **Repo Sync:** Committed the `BrightLights` `LIGHTS_CONFIG` update to `index.html` and recorded the bring-up in `Architecture.md`.
* **Next Maintenance Gate:** Re-export the WLED backup and update `CUBE_MAP` / Supabase cubes ranges whenever strip lengths, power injections, or output-channel assignments change.


