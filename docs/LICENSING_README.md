# Vortex PT Licensing System (v4 — Native Win32 + Adaptive Fuzzy Hardware Binding)

## Overview
- **6-Signal Native Win32 Device Binding (~0.3 ms)**: Collects `machine_guid` (weight 2), `smbios_uuid` (weight 2), `board_serial` (weight 2), `cpu_id` (weight 2), `system_disk_serial` (weight 1), and `hostname` (weight 1) via native Win32 APIs (`GetSystemFirmwareTable` + `IOCTL_STORAGE_QUERY_PROPERTY` + `winreg`), filters OEM/VM junk values, and hashes each signal individually with SHA-256 + `APP_FINGERPRINT_SALT`. MAC addresses, network adapters, USB, and external drives are never collected.
- **Adaptive Disagreement-Aware Matching Rule**: Evaluates `matched_weight >= 60%` of `comparable_weight` (ignoring null/OEM missing signals) AND requires at least one unique anchor (`machine_guid`, `smbios_uuid`, or `board_serial`). Tolerates OEM null serials and Windows reinstalls while rejecting different PCs and signal-stripping attempts.
- **One Active Device per License**: Enforced via serialized DB transactions and a partial unique index (`is_active = 1`). Activating on a new PC automatically transfers the seat (deactivating the old device with `DEVICE_REPLACED`) up to `max_reactivations_per_month` (default `2`).
- **Automatic 10-Day Offline Grace + ProgramData Machine Mirror**: After online activation or heartbeat (at startup and every 24h), the client runs offline for up to `10` days using an Ed25519-signed token (or atomic DPAPI-sealed Supabase cache mirrored to `%PROGRAMDATA%\VortexPT` for multi-user / Run-as-Admin setups) with self-healing anti-clock-rollback protection (`audit.dat`). After 10 days offline, it automatically re-verifies when back online.

---

## Configuration (`core/license_config.py`)
All weights, threshold (`5`), grace period (`OFFLINE_GRACE_DAYS = 20`), heartbeat interval (`24h`), clock rollback tolerance (`1 day`), default quotas (`2/month`), and rate limits (`20 req/hr`) live in [license_config.py](file:///c:/Users/abdel/OneDrive/Documents/antigravity/splendid-newton/core/license_config.py).

Environment variables:
- `VORTEX_LICENSE_URL`: Client target URL (`https://<your-domain>` for standalone Python server, or `https://<project>.supabase.co` for Supabase).
- `VORTEX_ADMIN_KEY`: Required secret header (`X-Admin-Key`) for all HTTP `/api/admin/*` routes and `tools/license_admin.py --server`.

---

## Seamless Upgrade for Existing Customers (No New License Keys Needed)
Existing users keep their current `VTX-CLOUD-...` license keys:
1. **Before or after updating the client**: Existing `cloud_license.json` caches continue working inside their 20-day offline grace window without triggering a false `MACHINE_MISMATCH`.
2. **Supabase Cloud Migration**: Run [supabase_setup.sql](file:///c:/Users/abdel/OneDrive/Documents/antigravity/splendid-newton/tools/supabase_setup.sql) in the Supabase SQL Editor. On the user's next startup/heartbeat, `sync_license_device` automatically migrates their active `license_activations` seat into `devices` with their 5 hashed signals (consuming `0` transfer quota).
3. **Standalone SQLite Server**: `init_db()` migrates existing tables automatically, and the first `/api/license/heartbeat` or `/api/license/activate` adopts the active `license_activations` row into `devices` seamlessly.

---

## Generating the Ed25519 Key Pair
The private key (`private/license_signing_private.pem`) stays **only on the server** and must never be committed or shipped. Only the 32-byte public key hex is embedded in `core/license_config.py` (`VERIFY_PUBLIC_KEY_HEX`).

```powershell
.\.venv\Scripts\python.exe -c "from tools.license_server import load_signing_key; _, pub = load_signing_key(); print('Public Key Hex:', pub)"
```
If you rotate keys, copy the printed `Public Key Hex` into `VERIFY_PUBLIC_KEY_HEX` in `core/license_config.py` before building the client.

---

## Running the License Server
Always terminate TLS (HTTPS) in front of the server (e.g. Caddy, Nginx, or Cloudflare Tunnel) in production:

```powershell
$env:VORTEX_ADMIN_KEY = "replace-with-strong-random-secret"
.\.venv\Scripts\python.exe tools/license_server.py --host 127.0.0.1 --port 8000
```

Client API endpoints:
- `POST /api/license/activate`
- `POST /api/license/heartbeat`
- `POST /api/license/deactivate`

---

## Owner Admin Tools

### 1. CLI (`tools/license_admin.py`)
```powershell
# Create an annual or lifetime license (prints generated key)
.\.venv\Scripts\python.exe tools/license_admin.py create --customer "Acme Engineering" --plan annual
.\.venv\Scripts\python.exe tools/license_admin.py create --customer "Beta Corp" --plan lifetime --updates-until 2027-12-31

# Inspect active device signals, device history, and activation_events
.\.venv\Scripts\python.exe tools/license_admin.py view VTX-CLOUD-XXXX-XXXX-XXXX

# Reset active device slot (does NOT consume transfer quota)
.\.venv\Scripts\python.exe tools/license_admin.py reset-device VTX-CLOUD-XXXX-XXXX-XXXX

# Grant extra transfers, suspend/revoke/resume, extend, or find suspicious keys
.\.venv\Scripts\python.exe tools/license_admin.py grant-reactivations VTX-CLOUD-XXXX-XXXX-XXXX --monthly 2
.\.venv\Scripts\python.exe tools/license_admin.py suspend VTX-CLOUD-XXXX-XXXX-XXXX
.\.venv\Scripts\python.exe tools/license_admin.py resume VTX-CLOUD-XXXX-XXXX-XXXX
.\.venv\Scripts\python.exe tools/license_admin.py extend VTX-CLOUD-XXXX-XXXX-XXXX --days 90
.\.venv\Scripts\python.exe tools/license_admin.py suspicious --days 30 --min-events 3
```
Add `--server https://your-license-host` (with `VORTEX_ADMIN_KEY` set) to run any command against a remote server.

### 2. Desktop Admin GUI (`admin_license_manager.py`)
```powershell
.\.venv\Scripts\python.exe admin_license_manager.py
```
Shows the 5 hardware signal indicators per device (`GUID, Board, CPU, Disk, Host`), `activation_events` inspector, Reset Device Slot, Grant +1 Transfer, and Suspicious/Shared licenses report.

---

## Running the Test Suite
```powershell
.\.venv\Scripts\python.exe -m pytest tests/test_fuzzy_licensing.py tests/test_v132_cloud_licensing_and_admin.py -v
```
