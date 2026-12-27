# PandaBeFree × 135er-PRINTBENCH Integration Contract

Status: implementation specification / not yet hardware-verified  
Target: Bambu Lab P2S (N7) + AMS 2 Pro  
Primary repository: `jygnw29kms-bit/Printbench-Studio`  
Reference project: `MiguelSchulz/panda-be-free`

## 1. Product decision

PandaBeFree capabilities become part of the 135er-PRINTBENCH product. The projects complement one another; they do not run as competing printer controllers.

- **PRINTBENCH Windows** remains the primary application, slicer, printer owner, command authority, print queue, profile manager and history store.
- **PRINTBENCH Mobile (iOS)** becomes the companion experience. It adopts PandaBeFree's useful interaction and monitoring capabilities: live dashboard, AMS detail, camera, print controls, drying workflows, widgets, Live Activity and notifications.
- **OrcaSlicer DeviceManager / MachineObject** remains the only desktop Bambu LAN transport owner.
- PandaBeFree is a protocol and feature reference. Its Swift UI and direct MQTT connection are not embedded into the Windows application and its MQTT client must not run alongside Orca's native transport for the same printer.

## 2. One printer connection, one state authority

Required data path:

`P2S + AMS 2 Pro -> Orca Bambu LAN transport -> MachineObject / DeviceCore -> PrintbenchCollector -> PrintbenchSnapshot`

The normalized snapshot is consumed by:
1. Native PRINTBENCH FINAL-MASTER desktop UI.
2. Authenticated PRINTBENCH companion API.
3. iOS app, widgets and Live Activity through the companion API.

There must be no second MQTT session from the iPhone, no duplicate printer credentials on mobile, and no competing Pi-side controller. The optional Pi may provide camera relay or always-on connectivity only where the Windows host is unavailable by design; it must not become a second command authority. Windows desktop slicing and local printer control must continue when the Pi, phone, cloud or internet is offline.

## 3. Shared normalized device contract

Extend `PrintbenchSnapshot` and the API DTO from the same source model. Do not maintain separate desktop and mobile interpretations.

Required groups:

- **Connection:** online, last-seen timestamp, connection quality, capability set.
- **Print:** state, job name, progress, ETA, elapsed time, current/total layer, pause/resume/stop capability.
- **Thermals:** nozzle and target, bed and target, chamber, AMS temperature and humidity.
- **Fans / environment:** part, auxiliary and chamber fan actual/target percentage where available; airduct mode and supported modes.
- **Lighting:** chamber light state and writable capability.
- **AMS:** unit identity, slot presence, material, color, remaining percentage, RFID-derived material metadata only when safe to expose, drying state, remaining drying time, supported presets and writable capabilities.
- **Camera:** availability, stream endpoint/token scoped to the paired client, resolution and recording state.
- **Diagnostics:** field freshness and source timestamp so clients can distinguish unavailable data from a real zero.

Use explicit optional/unknown states. Never map missing fan speed, humidity, filament percentage or temperatures to zero. Do not expose raw RFID/NFC UIDs, printer access codes, serial secrets or raw MQTT payloads through the API.

## 4. Capability-gated command path

All state-changing commands must pass through one PRINTBENCH command service:

`iOS / Desktop -> authenticated command API or native UI -> capability validation -> Orca DeviceCore command -> observed state verification -> result`

PandaBeFree identifies useful command families to support where verified on the P2S N7:

- Pause, resume, stop.
- Silent / standard / sport / ludicrous speed profile.
- Chamber light.
- Airduct mode.
- AMS drying start/stop and supported presets.
- AMS filament metadata edits.
- Supported temperature and fan controls.

Important rules:

- Do not copy Panda's raw MQTT publishing implementation into Printbench.
- Translate each feature into an existing Orca native command if available; otherwise add a typed, narrow DeviceCore command adapter.
- No generic MQTT, G-code or arbitrary command endpoint.
- Stop, drying start/stop, filament writes and other disruptive actions require explicit confirmation in the client.
- Validate current state and capability before sending.
- A successful transport publish is not success. Wait for a correlated response or observed state transition, with timeout and a clear failure result.
- Unknown or unverified N7 commands stay disabled. In particular, do not expose P2S timelapse control as supported when the printer rejects the generic command.

## 5. Feature ownership and user experience

| Feature | Windows PRINTBENCH | iOS companion |
|---|---|---|
| Slicing, profiles, print preparation | Primary | Submit STL/3MF to existing queue |
| Queue ordering and approval | Shared through existing queue API | Shared |
| Live telemetry and print status | Native FINAL-MASTER | Panda-inspired live dashboard |
| AMS slots / material / humidity | Native panel | Detailed AMS view + widget |
| AMS drying | Native capability-gated controls | Presets, progress and confirmation |
| Pause / resume / stop / speed | Native controls | Remote controls via API |
| Light / fans / airduct | Native controls | Remote controls via API |
| Camera | Native stream | Authenticated stream |
| Print history and diagnostics | Authoritative store | Read-only synchronized view |
| Widgets / Live Activity | Not applicable | iOS presentation of API state |
| Notifications | Desktop notifications if supported | Local notifications; remote alerts require a deliberate push design |

The FINAL-MASTER desktop layout and visual source of truth remain unchanged. The iOS app uses the same information hierarchy and design language with responsive native mobile layouts; it is not a pixel-for-pixel desktop port.

## 6. Mobile pairing and security

- Pair iOS with PRINTBENCH using a one-time local pairing flow / QR code.
- Issue a revocable, device-scoped token with least-privilege scopes.
- Keep printer access code, serial and MQTT credentials on the Windows host only.
- Use TLS when available; on trusted LAN, reject unknown hosts and make pairing explicit.
- Separate read-only telemetry from write permissions.
- Log command identity, client, timestamp, requested action and verified outcome without logging secrets or raw payloads.
- Revoke a lost phone without changing printer credentials.
- Cloud access, if added later, must be an optional authenticated relay and must never be required for local desktop operation.

## 7. iOS capabilities to carry over from PandaBeFree

Implement these as PRINTBENCH Mobile features, backed by the shared API:

1. Live dashboard and camera.
2. AMS slots, material/color/remain, humidity and drying status.
3. Confirmed printer controls.
4. Print-state and AMS widgets.
5. Live Activity / Dynamic Island using last known state plus freshness indicator.
6. Local notifications for print and drying completion while the app can observe state.
7. Explicit stale/offline indicators when iOS background execution or network access prevents fresh updates.

Do not promise continuous background MQTT or instant remote push notifications from a LAN-only iPhone app. Reliable remote alerts require an always-on host and a separately designed notification relay.

## 8. Implementation sequence

### Phase 0 — inventory and compatibility
- Map Panda feature payloads to Orca DeviceCore APIs.
- Inventory the existing Printbench mobile inbox/API and preserve its current queue behavior.
- Confirm exact N7 / AMS 2 Pro capabilities against source and hardware.
- Record gaps; do not send experimental commands to the printer.

### Phase 1 — shared state and read-only API
- Extend collector snapshot with typed fan, airduct, drying and freshness fields.
- Add versioned read-only API DTO and authenticated pairing.
- Verify desktop and mobile show identical state from the same snapshot.

### Phase 2 — native command adapters
- Add only missing typed DeviceCore adapters.
- Implement capability checks, confirmations, correlated response/state verification and audit logging.
- Test one command family at a time; no automatic print start.

### Phase 3 — iOS companion
- Build PRINTBENCH-branded iOS client using the API, not direct MQTT.
- Add Panda-inspired dashboard, AMS, camera, controls, widgets and Live Activity.
- Keep queue submit/reorder/remove behavior compatible with existing PRINTBENCH mobile inbox.

### Phase 4 — acceptance
- Verify P2S + AMS 2 Pro live telemetry, camera, all four AMS slots and drying.
- Verify state synchronization between Windows and iPhone.
- Verify stale/offline behavior when Windows, Pi, LAN or internet is unavailable.
- Verify permission revocation and no secrets in mobile storage/logs.
- Preserve FINAL-MASTER screenshot comparison and existing slicer/queue workflows.

## 9. Acceptance criteria

Integration is complete only when:

- Windows and iOS render the same normalized printer state.
- There is exactly one active Bambu LAN command authority.
- iOS contains no printer access code, MQTT credential or independent MQTT control connection.
- Every write is capability-gated, explicitly authorized and verified by resulting state.
- Unsupported P2S commands are disabled, not simulated.
- Existing queue, slicing and native FINAL-MASTER behavior remain intact.
- Windows local operation works without Pi, cloud or internet.
- Hardware acceptance on the actual P2S + AMS 2 Pro is recorded.

## 10. Reference implementation notes

PandaBeFree's `PrinterCommand` defines useful feature families including speed, chamber light, airduct, AMS drying and filament settings. Its `DashboardViewModel` also demonstrates AMS drying state, fan command state, widgets, notification scheduling and Live Activity updates. These are behavioral references only: PRINTBENCH must route operations through Orca's native device model and its own security/capability layer.

PandaBeFree is MIT-licensed. If any source code is copied or adapted, preserve its copyright and license notice and record the provenance. A protocol concept or independently implemented adapter does not justify copying unrelated Swift UI code.

---

**Current status:** This document establishes the integration contract. It does not claim that the features have already been implemented, compiled or verified against hardware.
