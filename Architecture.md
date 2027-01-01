# Vinyl Library Smart System: System Architecture & Data Schema

> **Source of Truth Note:** This file and `SOP_MAINTENANCE.md` live in the `BrightLights` repository as the single source of truth for schema, API contracts, and hardware boundaries. Update both alongside any code change to `index.html`, WLED segment indices, or power routing.

---

## 1. System Overview & Physical Layout
The system transforms a 32-cube IKEA Kallax setup into an interactive, smart vinyl library using addressable 12V LED lighting (WLED on MagWLED-2), NTAG215 NFC tags, a Supabase PostgreSQL backend, and a static web UI hosted on GitHub Pages.

### Physical Furniture Priority & Spatial Mapping
* **Unit A:** 4x4 Kallax (16 Cubes: `001A`–`004D` / `A1_1`–`A4_4`) at the main station.
* **Unit C:** 2x4 Kallax horizontal DJ console (8 Cubes: `005A`–`006D` / `C1_1`–`C2_4`).
* **Unit B:** 1x4 Kallax vertical shelf (4 Cubes: `007A`–`010A` / `B1_1`–`B1_4`).
* **Unit D:** 2x4 Kallax (8 Cubes: `011A`–`011D` / `D1_1`–`D2_4`, deferred across the apartment).
* **Virtual Holding Folders:** `000` (`In Transit`), `0000` (`Unhoused`).

---

## 2. Relational Database Schema (Supabase PostgreSQL)

### Table: `cubes`
Stores physical location properties, friendly folder names, and hardware mapping parameters. Serves as the single source of truth for LED ranges (`led_start_index` / `led_stop_index`, where `stop` is exclusive in WLED).

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `cube_id` | `TEXT` | `PRIMARY KEY` | Standard folder code (e.g., `"001A"`, `"001B"`). |
| `unit` | `TEXT` | `NOT NULL` | Physical unit identifier (`"Unit A"`, `"Unit B"`, `"Unit C"`, `"Unit D"`). |
| `row_index` | `INT` | `NOT NULL` | Physical grid row index (`1` to `4`). |
| `col_index` | `INT` | `NOT NULL` | Physical grid column index (`1` to `4`). |
| `friendly_label` | `TEXT` | `NOT NULL` | User-facing genre/folder label (e.g., `"Bangers"`, `"Indie"`). |
| `discogs_folder_id` | `INT` | `UNIQUE` | Corresponding 1:1 Discogs folder ID. |
| `wled_output_channel` | `INT` | `NOT NULL` | Controller output channel (`1` or `2`). |
| `wled_segment_id` | `INT` | `NOT NULL` | Addressable LED array segment index. |
| `led_start_index` | `INT` | `NOT NULL` | Starting LED pixel index (inclusive). |
| `led_stop_index` | `INT` | `NOT NULL` | Ending LED pixel index (exclusive in WLED). |

### Table: `records` (Active Frontend Query Contract)
The static `BrightLights` UI (`index.html`) currently queries the raw Ogger/Discogs CSV import columns directly:
* **Queried columns:** `id`, `Title`, `Artists`, `Year`, `Folder`
* **Folder parsing:** `index.html` parses `Folder` values matching `^\s*(\d{3}[A-Z])\b\.?\s*(.*)$` (e.g., `"001A. Bangers"`) into `cube` + `label`. Folders outside that pattern (e.g., `"000. In Transit"`, `"0000. Unhoused"`, `"Uncategorized"`) are grouped under **Not on a shelf**.
* **Import SOP:** Use surrogate primary keys (`BIGINT GENERATED ALWAYS AS IDENTITY`) and `TRUNCATE TABLE records RESTART IDENTITY;` when performing full CSV replacements.

*(Target/normalized schema for future SQL views or tracklist indexing: `discogs_id`, `title`, `artist`, `catalog_number`, `format_description`, `cube_id`, `status`.)*

### Table: `tracks` (Planned)
| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `track_id` | `UUID` | `PRIMARY KEY, DEFAULT gen_random_uuid()` | System track ID. |
| `discogs_id` | `BIGINT` | `REFERENCES records(discogs_id)` | Link to album record. |
| `position` | `TEXT` | `NOT NULL` | Track side/number (e.g., `"A1"`, `"B2"`). |
| `title` | `TEXT` | `NOT NULL` | Song title. |
| `bpm` | `INT` | `NULLABLE` | Track tempo. |
| `musical_key` | `TEXT` | `NULLABLE` | Musical key. |

---

## 3. Local API & Controller Contracts

### Reserved Network Endpoint
* **Controller:** MagWLED-2 (ESP32-S3 running WLED)
* **Reserved DHCP IP:** `192.168.86.26` (reserved via Google Wifi / Google Home)
* **Telemetry Endpoint:** `GET http://192.168.86.26/json/info` (includes live INA226 voltage/current/wattage readings)
* **State Endpoint:** `POST http://192.168.86.26/json/state`

### WLED HTTP JSON Trigger Specification
* **Transport Protocol:** Wi-Fi over local 2.4 GHz network (`HTTP POST`).
* **Example Payload (Illuminate Cube `001A`):**
```json
{
  "on": true,
  "bri": 180,
  "transition": 5,
  "seg": [
    {
      "id": 0,
      "start": 0,
      "stop": 30,
      "col": [[255, 180, 50]],
      "fx": 0
    }
  ]
}
```
* **Ambient Reset Payload:** Restores segment 0 across 0..totalLeds (bri: 51, transition: 10, colour [255, 200, 120], fx: 0).

* **Browser Mixed-Content Constraint:** Direct http://192.168.86.26 requests work from a local http:// server (e.g., VS Code Live Server). When BrightLights is served over https:// (GitHub Pages), browsers block direct local HTTP calls; supabase-relay mode (light_commands table + LAN listener) is the planned path for HTTPS-hosted clients.

### NFC & URL Query Contract
Tags: Quorix NTAG215 PVC cards (25mm round, 504 bytes) carrying lightweight NDEF URIs.

* **Query Parameter:** ?cube=001A filters BrightLights directly to that cube on load.

## 4. Changelog
### 2027-01-01 MagWLED-2 Bench Bring-Up & BrightLights LAN Config
* **Controller Endpoint:** Reserved and verified DHCP IP 192.168.86.26 for the MagWLED-2 controller on the local Wi-Fi network (replacing reliance on mDNS wled-kallax.local during LAN testing).

* **Frontend Lighting Contract:** Committed LIGHTS_CONFIG updates in index.html (mode: 'wled-http', wledBaseUrl: 'http://192.168.86.26') so cube highlight actions post JSON payloads to /json/state over local HTTP.

* **Verification:** Confirmed GET /json/info (200 OK), POST /json/state segment highlighting and read-back, ambient reset, and end-to-end trigger behavior from a local HTTP server serving BrightLights.

* **Open Constraints:** Final Kallax cube-to-LED segment indices in the Supabase cubes table and CUBE_MAP remain to be populated after cutting strips.
