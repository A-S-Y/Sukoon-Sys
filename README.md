# Sukoon System (نظام السكون)

**Network Management & Monitoring Platform**

> Calm control for complex network operations.

![Laravel](https://img.shields.io/badge/Laravel-12-red)
![Next.js](https://img.shields.io/badge/Next.js-15-black)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue)
![Redis](https://img.shields.io/badge/Redis-Runtime-critical)
![Reverb](https://img.shields.io/badge/Reverb-Realtime-purple)

Sukoon System (نظام السكون) is built for the part of network operations where uncertainty is expensive.

Devices go silent. Sites drift out of sync. Faults wait for confirmation. Warehouse stock becomes unclear.

Teams lose time asking whether a problem is in the server, the deployed device, the customer-owned equipment, or the records themselves.

Sukoon System brings those signals into one controlled operating surface:

- sites
- servers
- inventory
- deployments
- faults
- customer-owned devices
- monitoring history

It then turns scheduled health checks into durable operational evidence.

At its core, Sukoon System is designed around its name: stability, control, and calm visibility over a changing network.

---

## Table of Contents

- [At a Glance](#at-a-glance)
- [Tech Stack](#tech-stack)
- [Architecture Snapshot](#architecture-snapshot)
- [Core Architecture Principles](#core-architecture-principles)
- [1. System Overview](#1--system-overview)
- [2. Core Concepts](#2--core-concepts)
- [3. System Architecture](#3--system-architecture)
- [4. Data Flow](#4--data-flow)
- [5. Realtime System](#5--realtime-system)
- [6. Monitoring Engine](#6--monitoring-engine-deep-dive)
- [7. Device State Logic](#7--device-state-logic)
- [8. Device Scanning Logic](#8--device-scanning-logic)
- [9. DeviceDiagnosticLog System](#9--devicediagnosticlog-system)
- [10. Features Breakdown](#10--features-breakdown)
- [11. Permissions System](#11--permissions-system)
- [12. Performance & Optimization](#12--performance--optimization)
- [13. Setup & Development](#13--setup--development)
- [14. Design Principles](#14--design-principles)
- [15. Future Improvements](#15--future-improvements)
- [Operational Summary](#operational-summary)
- [Vision](#vision)
- [Author & System Architect](#author--system-architect)

---

## At a Glance

- Unified platform for network management, deployment tracking, inventory, faults, and monitoring.
- Laravel is the backend authority and decision layer.
- Next.js is the operational control room under `frontend-next/`.
- MySQL is the durable source of truth.
- Redis coordinates runtime state, locks, queues, telemetry, and scan slots.
- Reverb provides realtime awareness without replacing database reads.
- The monitoring engine scans eligible servers and devices through Laravel Scheduler and Queue Jobs.

---

## Tech Stack

| Layer | Technology | Role |
| --- | --- | --- |
| Backend | Laravel 12 | APIs, domain logic, permissions, jobs, scheduler, broadcasting |
| Frontend | Next.js 15 | Main operational UI and dashboard experience |
| Database | MySQL | Durable source of truth for business and monitoring records |
| Runtime | Redis | Queues, locks, cache, sessions, slots, and runtime telemetry |
| Realtime | Laravel Reverb + Echo | Push notifications for monitoring/status changes |
| Monitoring | `MonitoringCycleRunner`, `CheckDeviceHealthJob`, `RouterService` | Unified server/device health checks |
| Network integration | RouterOS / MikroTik API | Server reachability and device ping checks |

---

## Architecture Snapshot

At runtime, Sukoon System (نظام السكون) follows a simple operating chain:

```text
Next.js UI -> Laravel API -> MySQL truth
                       -> Redis runtime coordination
                       -> Reverb realtime notification
                       -> Monitoring Engine -> RouterOS / devices
```

This compact view is expanded in the architecture and monitoring sections below.

---

## Core Architecture Principles

Sukoon System stays predictable because each layer has a clear boundary:

- **MySQL owns truth.** Durable state, diagnostic history, inventory, faults, settings, and permissions live in the database.
- **Redis owns runtime coordination.** It stores temporary locks, queue state, scan slots, and telemetry, not canonical business facts.
- **Realtime is a notification path.** Reverb tells the UI that something changed; the frontend fetches canonical state from Laravel/MySQL.
- **Monitoring is Laravel-managed.** The scheduler starts the cycle, `MonitoringCycleRunner` orchestrates it, and jobs persist the result.
- **Next.js is the primary UI direction.** Legacy Livewire and legacy React surfaces are transitional and should not receive large new operational features.

---

## 1. 🚀 System Overview

Sukoon System exists to remove blind spots from network operations.

At the product level, it is a unified control surface: one place to see what is installed, what is failing, what is in stock, what is under maintenance, and what the monitoring engine is doing now.

At the engineering level, it is a Laravel + Next.js platform with:

- durable state in MySQL
- runtime coordination in Redis
- realtime updates over Reverb
- a Laravel-managed monitoring engine that scans MikroTik/RouterOS-backed infrastructure

It is used by operators, administrators, warehouse teams, maintenance teams, and Super Admin users who need fast answers to operational questions:

- Which devices are installed, in stock, damaged, under maintenance, online, offline, floating, or unknown?
- Which server owns a device and which site does that server belong to?
- Which faults are open, assigned, repaired, or awaiting verification?
- Which customer-owned devices are deployed without polluting warehouse inventory?
- What is the health of every server/device scan cycle right now?
- What did the monitoring engine do recently, and how long did each server cycle take?

The platform removes four recurring sources of operational friction:

1. It centralizes network inventory and site deployment data.
2. It continuously checks server and device health through a Laravel-managed monitoring engine.
3. It records durable diagnostic and audit history in MySQL instead of relying on transient runtime state.
4. It pushes monitoring changes to the frontend through Reverb while keeping MySQL as the source of truth.

---

## 2. 🧩 Core Concepts

Sukoon System is easiest to understand as a chain of operational responsibility:

```text
Location -> Server -> Device -> Monitoring Cycle -> Diagnostic Log -> Dashboard Awareness
```

At a high level:

- locations describe where work happens
- servers provide the network vantage point
- devices represent what is deployed or stored
- faults explain why something is not healthy
- monitoring cycles convert network checks into auditable evidence

The technical model keeps those concepts separated so inventory, customer-owned equipment, monitoring, and maintenance do not overwrite each other's meaning.

### Servers

In the product story, a server is the operational anchor for a site. If the server is unreachable, the platform knows the devices behind it cannot be trusted as individually measured in that cycle.

Technically, servers represent MikroTik/RouterOS endpoints used to validate site/server reachability and to ping devices behind them.

A server stores connection fields such as IP address, port, username, password, interface, location, monitoring state, last ping time, status, and failed ping attempts.

Servers are monitored only when they are eligible:

- `monitoring_enabled = true`
- `status` is not `maintenance`
- `status` is not `disabled`

Each server and its devices form one unified monitoring cycle.

### Devices

Devices are the managed assets Sukoon System follows across stock, deployment, maintenance, and monitoring.

Technically, network-owned devices live in the `devices` table. They can represent warehouse stock, installed network devices, maintenance items, damaged devices, and returned devices.

Installed network devices can be monitored when they have a `device_ip`, are attached to a server, are eligible by status, and have `monitoring_enabled = true`.

### Customer Owned Devices

Customer-owned devices are tracked because operations needs visibility over them, but they are not treated as warehouse inventory.

Technically, customer-owned devices live in `customer_owned_devices`, not in `devices`.

This is intentional.

When deployment uses customer-owned mode, the system does not create a warehouse inventory record. Instead, it creates or updates a `CustomerOwnedDevice` record.

Any dashboard, monitoring, maintenance-admin, or reporting feature that wants a full installed-device view must explicitly include this table.

Customer-owned devices also have monitoring fields, but their display logic differs from normal network devices:

- If `ping_customer_owned_devices=false`, customer-owned installed devices are treated as online for connectivity display and are skipped by monitoring.
- If `ping_customer_owned_devices=true`, they are pinged.
- Repeated failed pings classify them as `floating` in the user-facing connectivity layer.

### Monitoring Cycles

Monitoring cycles are the heartbeat of the platform. Each cycle turns "we think this site is healthy" into a measured record.

The current monitoring model is unified:

- One server plus its devices is one cycle.
- The cycle starts by testing the server.
- If the server is reachable, the system scans its eligible devices.
- If the server is unreachable, the dependent devices are marked with unknown ping status.
- A `job_finished` diagnostic log is written with cycle duration, scanned device count, and failed device count.

The old conceptual split between "server scan interval" and "device scan interval" is no longer the runtime model.

### Device States

Device state is intentionally split so the system can say both what a device is operationally and what the last network signal says about it.

The system distinguishes inventory category from connectivity state.

Inventory/category examples:

- `installed`
- `warehouse`
- `maintenance`
- `suspended`

Connectivity examples:

- `online`
- `offline`
- `floating`
- `unknown`

`DeviceState` is the central support class that resolves these labels for both network-owned devices and customer-owned devices.

### Faults

Faults represent reported device problems and maintenance workflow.

Open fault states can exclude a device from periodic monitoring while it is pending, claimed, or repaired. Fault verification and close flows interact with server/device data and are visible in maintenance reporting.

### Inventory

Inventory and warehouse features manage device models, stock entry, device lifecycle, cables, and stock adjustments.

Network-owned devices are inventory entities; customer-owned devices are deliberately not warehouse inventory.

### Locations

Locations represent sites. They link to servers, devices, customer-owned devices, responsible people, deployment data, maps, and reporting filters.

### A Device's Journey

A typical network-owned device enters Sukoon System through inventory, receives model and stock context, moves into deployment, becomes attached to a location and server, and then starts participating in monitoring cycles.

From that point forward, each scan can update its ping state, RTT, diagnostic log trail, and dashboard visibility.

If the device develops an operational issue, it moves through the faults workflow. If it is returned, damaged, or placed under maintenance, the category changes without erasing its history.

A customer-owned device follows a different path: it is registered directly in deployment, stored in `customer_owned_devices`, and monitored only when customer-owned ping is enabled.

That separation keeps warehouse inventory clean while still giving operations real-time awareness.

### Relationship Model

The diagram below shows the durable relationships behind the operating model.

It is the reason dashboard, monitoring, deployment, reports, and server details can all speak about the same network from different angles.

```mermaid
erDiagram
    LOCATION ||--o{ SERVER : hosts
    LOCATION ||--o{ DEVICE : contains
    LOCATION ||--o{ CUSTOMER_OWNED_DEVICE : contains
    SERVER ||--o{ DEVICE : monitors
    SERVER ||--o{ CUSTOMER_OWNED_DEVICE : monitors
    SERVER ||--o{ DEVICE_DIAGNOSTIC_LOG : records
    DEVICE ||--o{ DEVICE_DIAGNOSTIC_LOG : has
    CUSTOMER_OWNED_DEVICE ||--o{ DEVICE_DIAGNOSTIC_LOG : has
    DEVICE ||--o{ FAULT : reports
    CUSTOMER_OWNED_DEVICE ||--o{ FAULT : reports
    DEVICE ||--o{ HISTORY : audits
    SERVER ||--o{ HISTORY : audits
```

After these relationships are persisted, the monitoring engine can safely layer runtime checks on top without making Redis or realtime broadcasts the system of record.

---

## 3. 🏗️ System Architecture

Sukoon System is designed as a control plane with a clear separation of responsibilities.

For non-engineers:

- the frontend is the control room
- Laravel is the decision center
- MySQL is the official record
- Redis is the runtime coordination layer
- Reverb is the live notification channel
- the monitoring engine is the field operator that checks the network

For engineers: each layer has a narrow job, which keeps the system predictable under monitoring load and prevents temporary runtime state from becoming business truth.

### Laravel Backend

Laravel is the authoritative application layer. It owns:

- API controllers under `app/Http/Controllers/Api/`
- Eloquent models and persistence rules
- monitoring orchestration
- queue jobs
- scheduler registration
- permissions and gates
- event broadcasting
- diagnostic log writes
- audit history writes

### Next.js Frontend

Next.js in `frontend-next/` is the modern UI. It consumes Laravel through the proxy route:

- `frontend-next/app/api/proxy/[...path]/route.ts`

Frontend API calls go through:

- `frontend-next/lib/api.ts`

Realtime subscription is centralized in:

- `frontend-next/lib/realtime.ts`
- `frontend-next/lib/device-status.ts`

### Redis Runtime Layer

Redis stores runtime-only state:

- queue data
- cache
- session data
- monitoring locks
- server queued flags
- parallel scan slots
- monitoring runtime telemetry
- frontend sync markers

Redis is not the source of truth for business data.

### MySQL Persistence Layer

MySQL is the durable source of truth for:

- devices
- customer-owned devices
- servers
- sites/locations
- faults
- diagnostic logs
- settings
- inventory
- permissions
- history/audit data

### Realtime Layer

Reverb broadcasts device status events. Next.js subscribes through Laravel Echo.

Realtime exists to notify the UI to update. It does not replace MySQL reads.

### Monitoring Engine

The monitoring engine consists primarily of:

- `MonitoringCycleRunner`
- `CheckDeviceHealthJob`
- `RouterService`
- `RouterosAPI`
- `DeviceState`
- `DeviceDiagnosticLog`

The diagram below places those layers in one production flow. Notice that monitoring writes to MySQL and Redis, but only MySQL carries durable truth.

```mermaid
graph TD
    User[User] --> NextJS[Next.js Frontend]
    NextJS --> Proxy[Next API Proxy]
    Proxy --> Laravel[Laravel Backend]
    Laravel --> MySQL[(MySQL Source of Truth)]
    Laravel --> Redis[(Redis Runtime Layer)]
    Laravel --> Reverb[Reverb WebSocket]
    Reverb --> NextJS
    Laravel --> MonitoringEngine[Monitoring Engine]
    MonitoringEngine --> RouterOS[RouterOS / MikroTik API]
    RouterOS --> Devices[Servers and Devices]
    MonitoringEngine --> MySQL
    MonitoringEngine --> Redis
    MonitoringEngine --> Reverb
```

The result is a platform that can react quickly without losing auditability: realtime events move fast, Redis coordinates work, and MySQL remains the record the product can defend.

---

## 4. 🔄 Data Flow

Every screen follows the same principle: show the user a clear operational view, but fetch the answer from the backend authority.

### Request Flow

Normal frontend reads and writes follow the path below. The proxy keeps the browser-facing Next.js application aligned with Laravel sessions, cookies, and XSRF behavior.

```mermaid
sequenceDiagram
    participant User
    participant Next as Next.js UI
    participant Proxy as Next API Proxy
    participant Laravel
    participant DB as MySQL
    participant Redis

    User->>Next: Use dashboard/settings/servers/etc.
    Next->>Proxy: fetch /api/proxy/app-api/...
    Proxy->>Laravel: Forward request with cookies and XSRF
    Laravel->>DB: Read/write durable data
    Laravel->>Redis: Read/write cache or runtime markers when needed
    Laravel-->>Proxy: JSON response
    Proxy-->>Next: JSON response
    Next-->>User: Render current state
```

This flow gives the frontend a stable interface while Laravel keeps control of validation, permissions, persistence, and side effects.

### Response Flow

Laravel returns JSON to the Next proxy. The proxy preserves response headers and cookies where needed. For GET responses without cache headers, the proxy may set a short private cache policy.

### Redis Role

Redis is the coordination layer. It helps the system move quickly, but it is not used as the final answer to operational questions.

Redis is used for:

- queue execution
- locks such as `monitoring:orchestrator:cycle:lock`
- server locks such as `monitoring_server_{id}_lock`
- parallel slots such as `monitoring:parallel-slot:{n}`
- queued flags such as `monitoring_server_{id}_queued`
- telemetry such as `monitoring_last_cycle_duration`
- frontend sync markers through `FrontendSync`

### Database Role

MySQL is the record of operational truth. When a device changes state, a diagnostic log is written, a fault moves through its workflow, or a server is edited, MySQL is where that durable fact belongs.

MySQL is used for:

- canonical server/device status
- monitoring settings
- diagnostic logs
- audit history
- inventory and deployment data
- faults and maintenance flows
- permission data

The UI should refresh from Laravel/MySQL after realtime events instead of treating the event payload as the final state.

---

## 5. ⚡ Realtime System

Realtime is how Sukoon System feels alive without turning the browser into the source of truth.

At a product level, operators see monitoring progress and terminal changes quickly enough to react.

At a technical level, Laravel broadcasts compact events, Next.js receives them through Echo, and the UI refreshes from Laravel/MySQL when the event indicates that canonical state may have changed.

Realtime is centered on:

- Event: `App\Events\DeviceStatusUpdated`
- Channel: `devices.status`
- Broadcast name: `device.status.updated`
- Next subscriber: `frontend-next/lib/device-status.ts`

The event payload includes:

- `server_id`
- `device_serial`
- `run_uuid`
- `stage`
- `status`
- `message`
- `checked_at`
- `monitoring_updated_at`
- `topology_updated_at`

Realtime is not the source of truth because:

- broadcasts can fail or be temporarily cooled down
- events are incremental
- Redis runtime state is temporary
- durable data must remain in MySQL

The current job implementation also avoids broadcasting every scheduled `device_result`.

Scheduled result logs are persisted, but noisy realtime broadcast is suppressed unless the scan is manual or reaches a terminal stage.

The sequence below shows the important boundary: the event wakes the interface up, then the interface fetches the latest durable data.

```mermaid
sequenceDiagram
    participant Engine as Monitoring Engine
    participant Laravel
    participant DB as MySQL
    participant Redis
    participant Reverb
    participant Frontend as Next.js Frontend
    participant API as Laravel API

    Engine->>Laravel: CheckDeviceHealthJob updates status
    Laravel->>DB: Persist server/device/log state
    Laravel->>Redis: Update runtime markers and telemetry
    Laravel->>Reverb: Broadcast DeviceStatusUpdated
    Reverb-->>Frontend: Push status event
    Frontend->>API: Fetch latest source-of-truth data
    API->>DB: Read current state
    API-->>Frontend: Return fresh JSON
```

That boundary is what keeps realtime useful without making it fragile.

---

## 6. 🔁 Monitoring Engine (Deep Dive)

The monitoring engine is where Sukoon System turns network uncertainty into measured, timestamped operational state.

At a high level, the engine asks one question repeatedly: for each eligible server, is the server reachable, and if so, what is the condition of its devices?

Technically, the engine is Laravel-managed. The central command is:

```bash
php artisan monitoring:run-cycle
```

The command is registered in `routes/console.php` and scheduled every minute in `bootstrap/app.php`. The scheduler runs every minute, but `MonitoringCycleRunner` decides whether the configured interval has elapsed.

### MonitoringCycleRunner

`MonitoringCycleRunner` is the scheduler-facing coordinator.

It does not ping devices itself. It decides whether a cycle should start, which servers are eligible, and whether to run server jobs sequentially or in parallel.

It performs orchestration:

1. Check `MONITORING_ORCHESTRATOR`.
2. Skip unless the value is `laravel` or `hybrid`.
3. Check `monitoring_enabled`.
4. Acquire `monitoring:orchestrator:cycle:lock`.
5. Check `auto_scan_devices`, which currently enables/disables the unified automatic cycle.
6. Check whether `monitoring_cycle_interval_minutes` has elapsed since `monitoring:orchestrator:last_started_at`.
7. Load eligible servers.
8. Run jobs sequentially or dispatch jobs in parallel depending on `server_scan_mode`.
9. Release the orchestrator lock.

### Unified Cycle Model

This is the main operational model of Sukoon System's monitoring layer. It replaces the older split between server interval and device interval.

The current runtime model is:

```text
One server + its devices = one monitoring cycle
```

For each eligible server:

1. Test the server connection.
2. If connected, scan eligible devices under that server.
3. If unreachable, mark dependent devices' last ping status as unknown.
4. Write a `job_finished` diagnostic note with duration and counts.

The active timing key is:

- `monitoring_cycle_interval_minutes`

Default and bounds:

- default: 5 minutes
- min: 1 minute
- max: 59 minutes

The older keys `scan_interval`, `server_scan_interval_minutes`, and `auto_scan_servers` may remain for compatibility, but they no longer drive the unified cycle interval in `MonitoringCycleRunner`.

### Sequential Mode

Sequential mode favors operational predictability over concurrency.

In sequential mode:

- `MonitoringCycleRunner` calls `CheckDeviceHealthJob::dispatchSync(...)` for each eligible server.
- A server job completes before the next server starts.
- This gives simpler execution and lower concurrency.

### Parallel Mode

Parallel mode favors throughput while still protecting the environment from uncontrolled fan-out.

In parallel mode:

- `MonitoringCycleRunner` dispatches one monitoring job per eligible server.
- `monitoring_server_{id}_queued` prevents duplicate queued jobs per server.
- `CheckDeviceHealthJob` uses Redis slots to limit concurrency.
- If no slot is available, the job releases itself for 15 seconds.

Parallel slot keys:

- `monitoring:parallel-slot:1`
- `monitoring:parallel-slot:2`
- up to `parallel_server_limit`

`parallel_server_limit` is bounded between 2 and 4.

### Redis Locking Model

| Purpose | Redis key |
| --- | --- |
| Orchestrator lock | `monitoring:orchestrator:cycle:lock` |
| Last cycle start | `monitoring:orchestrator:last_started_at` |
| Server lock | `monitoring_server_{id}_lock` |
| Queued server marker | `monitoring_server_{id}_queued` |
| Parallel slots | `monitoring:parallel-slot:*` |
| Engine status | `monitoring_engine_status` |
| Last cycle timestamp | `monitoring_last_cycle_timestamp` |
| Last cycle duration | `monitoring_last_cycle_duration` |
| Last scanned count | `monitoring_last_cycle_devices_scanned` |
| Last failed count | `monitoring_last_cycle_failed_devices` |

### Job Lifecycle

The lifecycle below follows a monitoring cycle from the scheduler decision to the final diagnostic log and broadcast. It mirrors the actual Laravel orchestration and job boundaries.

```mermaid
flowchart TD
    Start([Scheduler every minute]) --> Command[monitoring:run-cycle]
    Command --> Runner[MonitoringCycleRunner]
    Runner --> OrchestratorLock{Acquire orchestrator lock?}
    OrchestratorLock -- No --> SkipLocked[Skip: cycle already running]
    OrchestratorLock -- Yes --> Due{Unified cycle due?}
    Due -- No --> SkipDue[Skip: no cycle due yet]
    Due -- Yes --> Servers[Load eligible servers]
    Servers --> Mode{server_scan_mode}
    Mode -- sequential --> SyncJobs[dispatchSync per server]
    Mode -- parallel --> QueueJobs[dispatch monitoring jobs]
    QueueJobs --> QueuedKey[Set monitoring_server_id_queued]
    SyncJobs --> Job[CheckDeviceHealthJob]
    QueuedKey --> Job
    Job --> ServerLock{Acquire server lock?}
    ServerLock -- No --> JobSkipped[job_skipped]
    ServerLock -- Yes --> TestServer[Test RouterOS connection]
    TestServer --> ServerOK{Server reachable?}
    ServerOK -- No --> MarkUnknown[Mark dependent devices unknown]
    ServerOK -- Yes --> ResolveDevices[Resolve eligible devices]
    ResolveDevices --> ScanDevices[Ping devices via RouterService]
    MarkUnknown --> Metrics[Update Redis metrics]
    ScanDevices --> Metrics
    Metrics --> Log[Write DeviceDiagnosticLog]
    Log --> Broadcast[Broadcast terminal event when applicable]
    Broadcast --> Release[Release locks and slots]
```

Once a job reaches the final stage, the platform has three useful outcomes: durable diagnostic evidence in MySQL, runtime metrics in Redis, and a realtime signal for the UI.

---

## 7. 🧠 Device State Logic

Device state is one of the most important product concepts in Sukoon System because a device can be valid inventory, correctly deployed, and still operationally unreachable.

At the user level, the platform separates "what this device is" from "what the network just told us".

At the code level, device state is resolved in `app/Support/DeviceState.php`. The system separates category from connectivity.

### Categories

| Category | Meaning |
| --- | --- |
| `installed` | Device is deployed or considered operationally installed |
| `warehouse` | Device is inventory/stock or returned |
| `maintenance` | Device has maintenance state or open maintenance fault |
| `suspended` | Device is damaged or in a repaired/damaged fault state |

### Connectivity

| Connectivity | Meaning |
| --- | --- |
| `online` | Last ping succeeded or customer-owned ping is disabled |
| `offline` | Network-owned device reached failure threshold |
| `floating` | Customer-owned device reached failure threshold |
| `unknown` | Not enough signal yet, first failures, or not installed |

### Failure Threshold

The classification threshold is controlled by:

- `max_failed_attempts`

Bounds:

- default: 3 cycles
- min: 1
- max: 10

The practical logic is:

1. A successful ping sets `last_ping_status=online`, resets `failed_ping_attempts`, and stores RTT.
2. A failed ping increments `failed_ping_attempts`.
3. Before the threshold, the device is `unknown`.
4. At or beyond the threshold, network-owned devices become `offline`.
5. At or beyond the threshold, customer-owned devices display as `floating`.

### Disabled Monitoring

Devices with `monitoring_enabled=false` are excluded from periodic monitoring. Dashboard device lists show a note that automatic scanning is disabled for that device.

---

## 8. 📡 Device Scanning Logic

Scanning is intentionally strict. Sukoon System should not tell an operator a device is online because of stale or ambiguous network behavior.

At the user level, this improves trust in the dashboard.

At the code level, device scanning is implemented through:

- `app/Services/RouterService.php`
- `app/Services/RouterosAPI.php`

### Server Connectivity

`RouterService::testConnection()` validates the server/router through RouterOS API credentials.

Current behavior:

- connection timeout: 4 seconds
- API attempts: 2
- delay between attempts: 1 second
- default RouterOS port fallback: `8728`

If the server is unreachable, the job does not scan the dependent devices. It updates the server status and marks dependent device ping state as unknown.

### Device Ping

`RouterService::pingDeviceDetailed(...)` uses RouterOS `/ping` with:

- `address`
- `interface`
- `arp-ping=yes`
- `count=3`

The validation is intentionally strict. A ping is successful only when the RouterOS response includes either:

- `received > 0` and `time`
- `packet-loss != 100%` and `time`

The `time` requirement prevents stale ARP cache or proxy ARP behavior from being treated as a real online signal.

### Ping Timeout

The device ping timeout is controlled by:

- `device_ping_timeout_seconds`

Bounds:

- default: 6 seconds
- min: 1 second
- max: 10 seconds

The value is applied to `RouterosAPI::$timeout` during device ping checks.

---

## 9. 🧪 DeviceDiagnosticLog System

`DeviceDiagnosticLog` is the memory of the monitoring engine.

At the product level, it gives operators an answer to "what happened, when, and against which target?"

At the code level, it is the durable monitoring log model. It stores server-level and device-level diagnostic records in MySQL.

Model:

- `app/Models/DeviceDiagnosticLog.php`

Important fields:

- `run_uuid`
- `server_id`
- `device_serial_number`
- `stage`
- `status`
- `message`
- `output`
- `last_seen_at`

Important stages:

| Stage | Meaning |
| --- | --- |
| `router_connect` | Server/router connection result |
| `device_scan` | Device scan started |
| `device_result` | Device ping result |
| `job_finished` | Server cycle finished |
| `job_failed` | Monitoring job failed |
| `job_skipped` | Monitoring job skipped |

### Metadata in `output`

The `output` JSON field may store:

- `rtt`
- `duration_seconds`
- `devices_scanned`
- `failed_devices`

Dashboard and device log views read RTT from this metadata where available.

### Deduplication

Scheduled scans collapse repeated `device_result` and `router_connect` logs when the latest matching log has the same status. This limits unbounded log growth.

Manual scans do not collapse logs the same way, because a manual run is expected to show a detailed run history tied to its `run_uuid`.

### Manual vs Scheduled

| Scan type | Behavior |
| --- | --- |
| Manual | Keeps detailed run logs, broadcasts more useful run-level events |
| Scheduled | Deduplicates repetitive logs, suppresses noisy `device_result` realtime broadcasts |

---

## 10. ⚙️ Features Breakdown

The modules below are different views into the same operating system. They are not isolated tools; they share the same source of truth and each one serves a different operational moment.

### Dashboard

Frontend:

- `frontend-next/app/dashboard/page.tsx`

Backend:

- `DashboardDataController`

What it does:

- gives operators the current health picture
- shows device and server health summaries
- shows open fault and history snapshots
- shows monitoring telemetry from Redis
- displays recent diagnostic logs
- displays RTT in device logs and diagnostic streams
- lists devices by connectivity state
- shows a note when automatic scanning is disabled for a device

How it works internally:

- reads canonical data from MySQL through Laravel
- includes both `Device` and `CustomerOwnedDevice`
- uses `DeviceState` to resolve connectivity
- subscribes to `devices.status`
- refreshes data when terminal monitoring stages or sync marker changes are detected

### Servers

Frontend:

- `frontend-next/app/servers/page.tsx`

Backend:

- `ReactServerManagerApiController`

What it does:

- acts as the control surface for server ownership and reachability
- manages server records
- shows server status and site location
- triggers manual server checks
- displays manual run logs
- opens a details modal with server data, cycle notes, diagnostic logs, and audit history

How it works internally:

- `POST /app-api/servers/{server}/check-status` dispatches `CheckDeviceHealthJob` with a `runUuid`
- `GET /app-api/server-runs/{runUuid}/logs` returns manual run diagnostic logs
- `GET /app-api/servers/{server}/details` returns cycle notes, diagnostic logs, and `history` records

### Deployment

Frontend:

- `frontend-next/app/deployment/page.tsx`

Backend:

- `ReactSiteApiController`

What it does:

- moves a device from inventory or customer-owned registration into an operational site context
- deploys devices to locations and servers
- supports network-owned devices from stock
- supports customer-owned devices without creating warehouse inventory
- stores deployment details such as IP, MAC, responsible person, map fields, coverage fields, and notes
- optionally allows disabling automatic monitoring for the deployed device

How it works internally:

- customer-owned mode writes to `customer_owned_devices`
- normal deployment updates `devices`
- the "disable automatic scan" checkbox appears only when `show_device_monitoring_toggle_in_deployment=true`

### Maintenance Admin

Frontend:

- `frontend-next/app/maintenance-admin/MaintenanceAdminClient.tsx`

Backend:

- `ReactMaintenanceAdminApiController`

What it does:

- gives Super Admin users a low-level operational console
- provides a Super Admin maintenance control surface
- lists network-owned and customer-owned devices together
- filters by category, connectivity, location, server, responsible person, ownership, and dates
- exposes selected admin actions based on settings
- shows database statistics
- shows monitoring runtime state

How it works internally:

- merges `Device` and `CustomerOwnedDevice`
- computes connectivity through `DeviceState`
- exposes `monitoringRuntimeStats()` for Redis, jobs, schedule, and recent cycle telemetry
- shows recent server cycle notes with server location

### Device Reports

Frontend:

- `frontend-next/app/device-reports`

Backend:

- `ReactMaintenanceAdminApiController::deviceReports()`

What it does:

- gives reporting users device visibility without exposing the full maintenance console
- provides a report-oriented device view without full maintenance-admin authority
- uses the same unified device dataset
- exposes actions only when Super Admin settings allow them

### Inventory & Warehouse

Frontend:

- `frontend-next/app/warehouse`
- `frontend-next/app/inventory`
- `frontend-next/app/stock-entry`
- `frontend-next/app/device-models`
- `frontend-next/app/device-lifecycle`

Backend:

- `ReactWarehouseApiController`
- `ReactInventoryApiController`

What it does:

- protects the inventory side of the operation from deployment ambiguity
- manages stock and device models
- adjusts inventory items and cables
- records warehouse device archive
- handles device lifecycle transitions

Important boundary:

- customer-owned devices are not warehouse inventory
- lifecycle and stock operations apply to network-owned inventory devices

### Faults

Frontend:

- `frontend-next/app/faults/page.tsx`

Backend:

- `ReactFaultManagerApiController`

What it does:

- turns operational incidents into trackable workflow
- reports device faults
- assigns faults
- marks repairs
- verifies and closes faults
- records lifecycle context and snapshots

How it affects monitoring:

- devices with active fault states such as pending, claimed, or repaired can be excluded from periodic device scanning

---

## 11. 🔐 Permissions System

Permissions keep Sukoon System usable as a shared operational platform instead of a single-user tool.

At the product level, different teams can use the same system without receiving the same authority.

At the code level, permissions are enforced through Laravel middleware and gates.

Key pieces:

- `RolePermission`
- `PermissionResolver`
- `CheckPermission` middleware alias: `permission`
- `ReactPermissionManagerApiController`

Most modern app routes are protected by:

- `auth`
- `approved`
- `permission:{page},{action}`

Examples:

| Capability | Pattern |
| --- | --- |
| Dashboard view | `dashboard,view` |
| Server listing | `servers,view` |
| Server check | `servers,check_status` |
| Settings update | `settings,update` |
| Maintenance Admin view | `maintenance-admin,view` |
| Maintenance Admin reset | `maintenance-admin,reset_database` |
| Permissions update | `permissions,update` |

Super Admin capabilities are important for:

- advanced scan settings
- Maintenance Admin access
- device report admin actions
- runtime visibility into Redis, queue jobs, and monitoring schedule state

---

## 12. ⚡ Performance & Optimization

The system is built around a practical constraint: monitoring networks can be slow, and repeated timeouts can degrade the experience for everything else.

Sukoon System responds with bounded concurrency, Redis coordination, log deduplication, and configurable scan cadence for devices that are already known to be slow or unreachable.

### Redis Runtime State

Redis avoids unnecessary database writes for temporary runtime coordination:

- locks prevent overlapping cycles
- queued markers prevent duplicate server jobs
- parallel slots enforce bounded concurrency
- monitoring telemetry gives admin visibility without querying logs for every runtime value
- `FrontendSync` markers help the frontend decide when to refresh

### Queue Strategy

Monitoring runs on the `monitoring` queue. The development script starts multiple workers:

```bash
php artisan queue:work redis --queue=monitoring,default --tries=20 --timeout=210 --sleep=3 --memory=256 --max-time=3600
```

`CheckDeviceHealthJob` has:

- job timeout: 180 seconds
- worker timeout should be higher than job timeout
- `failOnTimeout=true`

### Log Deduplication

Scheduled `device_result` and `router_connect` records are collapsed when repeated with the same status. Manual scan logs remain detailed.

### Parallel Scanning

Parallel scan mode dispatches jobs concurrently but limits active server scans with Redis slots. This gives better throughput without allowing unbounded scan fan-out.

### Offline and Floating Device Cadence

Periodic scans can skip offline or floating devices until a configured interval passes. This reduces repeated timeouts and improves scan speed for devices more likely to respond.

---

## 13. 🛠️ Setup & Development

Development mode starts the complete local operating environment: Laravel, queue workers, scheduler, Reverb, legacy Vite, and the Next.js frontend.

### Requirements

- PHP 8.2+
- Composer
- Node.js and npm
- MySQL
- Redis
- Laravel Reverb-compatible environment

### Install

```bash
composer install
npm install
npm --prefix frontend-next install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
```

### Development

The main local command is:

```bash
composer dev
```

It starts:

- Laravel app server
- four Redis queue workers for `monitoring,default`
- Laravel scheduler worker
- Reverb on port `8090`
- legacy Vite dev server
- Next dev server from `frontend-next`

### Manual Services

Run Laravel:

```bash
php artisan serve
```

Run monitoring worker:

```bash
php artisan queue:work redis --queue=monitoring,default --tries=20 --timeout=210 --sleep=3 --memory=256 --max-time=3600
```

Run scheduler:

```bash
php artisan schedule:work
```

Run Reverb:

```bash
php artisan reverb:start --port=8090
```

Run Next:

```bash
npm --prefix frontend-next run dev
```

Build Next:

```bash
npm --prefix frontend-next run build
```

Run one monitoring orchestration cycle:

```bash
php artisan monitoring:run-cycle
```

Restart queue workers after deploy:

```bash
php artisan queue:restart
```

### Important Environment Variables

Backend and runtime:

```env
APP_URL=
DB_CONNECTION=mysql
DB_HOST=
DB_PORT=
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
SESSION_DRIVER=
CACHE_STORE=
QUEUE_CONNECTION=redis
REDIS_QUEUE_RETRY_AFTER=
REDIS_HOST=
REDIS_PORT=
```

Realtime:

```env
BROADCAST_CONNECTION=reverb
REVERB_APP_KEY=
REVERB_APP_SECRET=
REVERB_APP_ID=
REVERB_HOST=
REVERB_PORT=
REVERB_SCHEME=
```

Monitoring:

```env
MONITORING_ORCHESTRATOR=laravel
```

Next:

```env
NEXT_PUBLIC_BACKEND_URL=http://127.0.0.1:8000
NEXT_PUBLIC_REVERB_APP_KEY=
NEXT_PUBLIC_REVERB_HOST=127.0.0.1
NEXT_PUBLIC_REVERB_PORT=8090
NEXT_PUBLIC_REVERB_SCHEME=http
```

---

## 14. 🧠 Design Principles

These rules preserve Sukoon System's product identity: calm control, durable truth, and realtime awareness without architectural drift.

The project follows these operational rules:

1. Laravel is the source of decisions and durable state.
2. Next.js is the frontend that should continue to grow.
3. MySQL is the final source of truth.
4. Redis is runtime infrastructure, not a permanent record.
5. Broadcast events are notifications, not database rows.
6. Do not add polling where Reverb plus `FrontendSync` markers can solve the refresh path.
7. Do not build new large operational features in Livewire or legacy React.
8. Do not introduce an external monitoring orchestrator.
9. Treat `Device` and `CustomerOwnedDevice` as separate tables with explicit joins/merges where needed.
10. When changing monitoring, review `MonitoringCycleRunner`, `CheckDeviceHealthJob`, `RouterService`, `DeviceState`, `DashboardDataController`, settings, dashboard, servers, maintenance-admin, and deployment together.

---

## 15. 📈 Future Improvements

The current platform is already structured for production-style operation. Future work should deepen observability and scale the same architecture rather than replacing its core principles.

Useful next steps for scaling and hardening:

- Add structured monitoring dashboards for long-term trend analysis over `DeviceDiagnosticLog`.
- Add explicit retention or archival policy for diagnostic logs.
- Add operational alerts when queue backlog, failed jobs, or Redis lock age crosses thresholds.
- Add per-server scan duration analytics to identify slow or unreachable sites.
- Add deeper indexing around diagnostic-log queries if log volume grows.
- Continue migrating any remaining operational surfaces away from Livewire/legacy React into `frontend-next`.
- Add production process manager documentation for Laravel workers, Reverb, scheduler, and Next deployment.

---

## Operational Summary

Sukoon System (نظام السكون) is a Laravel + Next.js production operations platform with a Laravel-managed monitoring engine.

It treats MySQL as the durable source of truth, Redis as runtime coordination, and Reverb as a notification channel.

Its most important current behavior is the unified monitoring cycle.

Every eligible server and its devices are scanned as one operational unit, with duration and results persisted to `DeviceDiagnosticLog` and reflected through the dashboard, server details, and maintenance-admin runtime panels.

That combination is the product promise: a calmer, clearer, more controlled view of the network.

---

## Vision

Sukoon System is built with a vision to simplify complex network environments and provide real-time operational awareness with stability and precision.

---

## Author & System Architect

**Sukoon System (نظام السكون)** is designed, developed, and architected by:

### **Asaad ("Alsiynii")**

Specialized in:

- Network Management Systems
- Real-time Monitoring Architectures
- Laravel + Next.js Systems
- High-performance backend design

This system reflects a deep focus on operational clarity, performance, and real-world network reliability.

