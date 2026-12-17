---
title: 'Benchmarking BLE Reconnect Stability on Android Without Leaking GATT Clients'
published: false
description: 'One BLE connect hides GATT leaks and status 133 drops. Build a leak-free Kotlin reconnect loop with P95/P99 latency, 3 error classes, and neverForLocation.'
tags: ble, android, iot, embedded
cover_image: https://raw.githubusercontent.com/kengo-oshima/ble-tester-privacy/main/store-assets/devto/devto-cover-en.png
---

## Why One Successful BLE Connect Proves Almost Nothing

Connecting to a Bluetooth Low Energy (BLE) peripheral once on a quiet desk proves very little about firmware or link reliability. A peripheral that pairs and connects cleanly on the first tap can still stall on the twelfth cycle, throw Android GATT status `133` after repeated reconnects, drop the link half a second after `STATE_CONNECTED`, or exhibit occasional multi-second connection spikes hidden behind an otherwise normal average.

On Android, bench-testing repeated BLE reconnects is also surprisingly easy to get wrong on the client side. If your test harness leaks `BluetoothGatt` handles, collapses every failure mode into a single counter, or reports tail percentiles on a tiny sample without noting the math, you end up chasing phantom stack bugs instead of measuring the peripheral.

When designing a dedicated Android BLE reconnect benchmark utility, four concrete engineering problems shape the entire architecture:

1. **Guaranteeing `BluetoothGatt.close()` cleanup across every exit path** so repeated cycles do not exhaust Android's GATT client slots.
2. **Separating connect latency, percentiles, and sample-size limits** instead of trusting averages or misreading small-`n` P95/P99 numbers.
3. **Splitting failures into explicit categories** (`timeout`, `GATT error`, and `unexpected disconnect during hold`) paired with transparent pass-rate thresholds.
4. **Eliminating location permissions on Android 12+ (`API 31+`)** using `BLUETOOTH_SCAN` with `neverForLocation` and `BLUETOOTH_CONNECT`.

Below are the Kotlin implementation patterns and design trade-offs behind each of those four parts.

---

## 1. Designing a Leak-Free Sequential BLE Reconnect Loop

Android's BLE stack exposes a finite pool of GATT client interfaces. Calling `gatt.disconnect()` tears down the radio link, **not** the client interface allocation; `gatt.close()` is what actually releases the client slot. If a loop skips `close()` on a timeout, a status `133` failure, or a cancelled coroutine, client slots leak across iterations until Android refuses new connections altogether.

Running attempts **sequentially**—one active `BluetoothGatt` instance at a time, with no parallel connection attempts—and wrapping every attempt in a `try / finally` block makes client leaks structurally impossible.

### Per-Attempt State Machine

Each iteration of the outer `1..connectionCount` loop executes a single isolated attempt, followed by an optional inter-attempt wait (`disconnectWaitMs`, configurable from `200 ms` to `5,000 ms`) after every attempt except the last:

```text
  Outer loop: for n in 1..connectionCount
       │
       ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │ singleAttempt(device, config, n)                                    │
  │                                                                     │
  │  1. connectGatt(ctx, autoConnect=false, cb, TRANSPORT_LE)           │
  │       ├─ null ──────────────────────────────► FAIL_GATT_ERROR (0ms) │
  │       ▼                                                             │
  │  2. Await onConnectionStateChange (timeout: connectionTimeoutMs)    │
  │       ├─ timeout ───────────────────────────► FAIL_TIMEOUT          │
  │       ├─ non-CONNECTED (e.g. status 133) ───► FAIL_GATT_ERROR       │
  │       └─ STATE_CONNECTED ──► record connect latency (now - t0)      │
  │       ▼                                                             │
  │  3. Single-shot readRemoteRssi() (2,000 ms cap; null does NOT fail) │
  │       ▼                                                             │
  │  4. Optional discoverServices() (15,000 ms cap; excluded from       │
  │     connect latency; failure/timeout does NOT fail the attempt)     │
  │       ▼                                                             │
  │  5. Hold phase (holdDurationMs): watch for unexpected disconnect    │
  │       ├─ STATE_DISCONNECTED during hold ────► FAIL_DISCONNECTED     │
  │       ▼                                                             │
  │  6. gatt.disconnect() ──────────────────────► SUCCESS               │
  │                                                                     │
  │  finally { gatt.close() }   ◄── runs on EVERY exit & cancellation   │
  └─────────────────────────────────────────────────────────────────────┘
       │
       ├─ stopOnFailure && result != SUCCESS ──► Aborted
       ├─ n < connectionCount ─────────────────► delay(disconnectWaitMs)
       └─ n == connectionCount ────────────────► Completed
```

Four implementation details in that flow are easy to gloss over, so they are worth stating plainly:

- **Connect latency scope:** Latency is measured from right before `connectGatt(...)` until `STATE_CONNECTED`. Optional GATT service discovery is intentionally excluded from the connect latency metric so toggling discovery does not shift the baseline. On `FAIL_TIMEOUT`, the recorded latency is the configured timeout value itself (and failed attempts are excluded from latency statistics anyway).
- **Single-shot RSSI, not continuous sampling:** Right after connecting, the loop calls `gatt.readRemoteRssi()` once with a `2,000 ms` cap. If that read times out or fails, the attempt keeps `rssi = null` and is **not** marked as failed. During a run, the live RSSI trend chart plots one point per successful read (once at least two points exist)—it is a per-attempt snapshot, not a continuous background RSSI sampler (live advertising RSSI appears on the scan screen instead).
- **Optional GATT service discovery:** `discoverServices()` is controlled by a `gattDiscovery` flag (off in Quick, on in Standard and Stress) with a `15,000 ms` wait. In this harness, the discovery result is not checked and a discovery timeout does not fail the attempt—it exercises the GATT discovery transaction on the link while keeping the verdict focused on connection and hold stability.
- **Honest cleanup order:** On the success path, the code calls `gatt.disconnect()` and then immediately calls `gatt.close()` in the `finally` block—it does **not** wait for a `STATE_DISCONNECTED` callback before closing. The `finally` block also runs on timeouts, GATT errors, unexpected drops during hold, and coroutine cancellation (for example, when the user aborts mid-run; partial results are still saved and scored over completed attempts only).

### Preset Matrix

Different stages of bench testing call for different cycle counts and hold windows:

| Preset | Connections | Timeout | Hold Duration | Disconnect Wait | GATT Discovery | Stop on Failure |
|---|---:|---:|---:|---:|---|---|
| **Quick** | `10` | `10,000 ms` | `1,000 ms` | `500 ms` | **Off** | Off |
| **Standard** | `50` | `10,000 ms` | `2,000 ms` | `1,000 ms` | On | Off |
| **Stress** | `200` | `15,000 ms` | `3,000 ms` | `500 ms` | On | Off |

*(In custom configurations, connection count ranges from `1–10` on Free or `1–500` on Pro, timeout `3–30 s`, hold `0.5–10 s`, and disconnect wait `0.2–5 s`. The underlying `TestConfig` default constructor uses `10 / 10 s / 2 s / 1 s` with discovery on, which differs from the Quick preset.)*

### Leak-Free Single Attempt in Kotlin

Bridging `BluetoothGattCallback` to `CompletableDeferred` lets the entire per-attempt lifecycle read top-to-bottom inside a single suspending function with one `finally` cleanup point:

```kotlin
@SuppressLint("MissingPermission")
private suspend fun singleAttempt(
    device: BluetoothDevice,
    config: TestConfig,
    n: Int
): AttemptResult {
    val t0 = System.currentTimeMillis()
    val connected = CompletableDeferred<Pair<Int, Int>>()   // status, newState
    val servicesDone = CompletableDeferred<Boolean>()
    val rssi = CompletableDeferred<Int?>()
    val droppedEarly = CompletableDeferred<Unit>()
    var wasConnected = false

    val cb = object : BluetoothGattCallback() {
        override fun onConnectionStateChange(g: BluetoothGatt, status: Int, state: Int) {
            when (state) {
                BluetoothProfile.STATE_CONNECTED -> {
                    wasConnected = true
                    connected.complete(status to state)
                }
                BluetoothProfile.STATE_DISCONNECTED -> {
                    if (!connected.isCompleted) connected.complete(status to state)
                    else if (wasConnected) droppedEarly.complete(Unit)
                }
            }
        }

        override fun onServicesDiscovered(g: BluetoothGatt, status: Int) {
            servicesDone.complete(status == BluetoothGatt.GATT_SUCCESS)
        }

        override fun onReadRemoteRssi(g: BluetoothGatt, r: Int, status: Int) {
            rssi.complete(if (status == BluetoothGatt.GATT_SUCCESS) r else null)
        }
    }

    val gatt = device.connectGatt(context, false, cb, BluetoothDevice.TRANSPORT_LE)
        ?: return failure(n, FAIL_GATT_ERROR, t0, "connectGatt() returned null")
    try {
        // Real implementation records config.connectionTimeoutMs as latency on FAIL_TIMEOUT.
        val ev = withTimeoutOrNull(config.connectionTimeoutMs) { connected.await() }
            ?: return failure(n, FAIL_TIMEOUT, t0, "Connection timeout")
        if (!wasConnected) return failure(n, FAIL_GATT_ERROR, t0, "GATT error ${ev.first}")
        val latency = System.currentTimeMillis() - t0

        gatt.readRemoteRssi()
        val rssiDbm = withTimeoutOrNull(2_000) { rssi.await() }

        if (config.gattDiscovery) {
            gatt.discoverServices()
            withTimeoutOrNull(15_000) { servicesDone.await() }
        }

        val heldOk = withTimeoutOrNull(config.holdDurationMs) { droppedEarly.await(); false } ?: true
        if (!heldOk) return failure(n, FAIL_DISCONNECTED, t0, "Unexpected disconnection during hold")

        gatt.disconnect()
        return success(n, latency, rssiDbm)
    } finally {
        gatt.close() // Runs on every exit path, including coroutine cancellation
    }
}
```

---

## 2. Percentiles, 8-Bucket Histograms, and Why Sample Size Matters

Average connect latency hides occasional stalls. A peripheral that connects in `250 ms` most of the time and stalls for `900 ms` once every ten tries still produces an unremarkable mean—until an application layer with a tight connect timeout starts failing in the field.

To keep latency statistics honest, compute them **only across `SUCCESS` attempts**, sorted ascending. Excluding failed attempts prevents timeout values (e.g., `10,000 ms`) from polluting the connect-latency distribution while keeping failures clearly visible in the success rate and error breakdown. *(By contrast, average RSSI averages every attempt that produced a non-null `rssiOnConnect` reading.)*

### Floor-Index Percentiles and 8-Bucket Histogram in Kotlin

The snippet below computes Median (`p = 50`), `P95`, and `P99` using a floor-index nearest-rank formula (`floor(n * p / 100)`, clamped to `[0, n - 1]`, with no interpolation and no minimum sample size) alongside an 8-bucket histogram:

```kotlin
fun percentile(sorted: List<Long>, p: Int): Double {
    if (sorted.isEmpty()) return 0.0
    val i = (sorted.size * p / 100.0).toInt().coerceIn(0, sorted.size - 1)
    return sorted[i].toDouble()
}

data class Histogram(val buckets: List<Int>, val minMs: Long, val sizeMs: Long)

fun histogram(sorted: List<Long>, bucketCount: Int = 8): Histogram {
    if (sorted.isEmpty()) return Histogram(emptyList(), 0, 0)
    val min = sorted.first()
    val max = sorted.last()
    if (min == max) {
        return Histogram(MutableList(bucketCount) { 0 }.also { it[0] = sorted.size }, min, 1)
    }
    val size = ((max - min).toDouble() / bucketCount).toLong().coerceAtLeast(1)
    val b = MutableList(bucketCount) { 0 }
    sorted.forEach { b[((it - min) / size).toInt().coerceIn(0, bucketCount - 1)]++ }
    return Histogram(b, min, size)
}
```

Edge cases worth knowing in `histogram`:
- When `min == max`, all samples land in bucket `0` with `sizeMs = 1`.
- Values right at `max` clamp into the final bucket (`bucketCount - 1`), so no sample falls off the top edge.
- An empty list returns `0.0` for percentiles and an empty bucket list.

### Illustrative Arithmetic Example (Synthetic Data — Not a Hardware Measurement)

To see why sample size matters, plug **10 synthetic connect latencies** (in milliseconds) into the exact functions above:

```text
sorted = [220, 240, 250, 260, 270, 280, 300, 320, 410, 900]   // n = 10 (illustrative only)
```

| Statistic | Formula / Index | Result |
|---|---|---:|
| **Min** | `sorted[0]` | `220 ms` |
| **Avg** | `3,450 / 10` | `345.0 ms` |
| **Median (`p = 50`)** | `floor(10 * 50 / 100) = 5` → `sorted[5]` (upper median, no interpolation) | `280 ms` |
| **P95 (`p = 95`)** | `floor(10 * 95 / 100) = 9` → `sorted[9]` | `900 ms` |
| **P99 (`p = 99`)** | `floor(10 * 99 / 100) = 9` → `sorted[9]` | `900 ms` |
| **Max** | `sorted[9]` | `900 ms` |
| **8-Bucket Histogram** | `size = floor((900 - 220) / 8) = 85 ms` | `[7, 1, 1, 0, 0, 0, 0, 1]` |

Look closely at two things this small-`n` arithmetic exposes:

1. **At `n = 10`, `P95` and `P99` both collapse to `Max`.** Because there is no minimum sample guard in `percentile()`, index `9` is selected for both `95` and `99`. A quick 10-cycle check is useful for smoke testing and spotting an obvious spike in the histogram (`7` fast connects vs. `1` outlier in the last bucket), **but P95 and P99 only carry real tail-latency resolution on larger runs**—for instance, at `n = 100`, `P95` reads index `95` while `P99` reads index `99`.
2. **Pass-rate granularity is equally coarse at `n = 10`.** As shown in Section 3 below, a single failed attempt out of `10` drops the success rate straight to `90%` (`WARNING`), and two failures drop it to `80%` (`FAIL`). Reaching `PASS` (`>= 95%`) on a 10-cycle run requires `10/10` (`100%`), whereas a 50-cycle run distinguishes `49/50` (`98%`, `PASS`), `48/50` (`96%`, `PASS`), and `47/50` (`94%`, `WARNING`).

---

## 3. Three Failure Categories and Success-Rate Verdicts

A raw "failed" count does not tell you *where* in the connection lifecycle a peripheral broke. Separating non-`SUCCESS` attempts into three distinct failure classes maps each failure directly to the stage that tripped:

| `AttemptStatus` | Meaning | How It Is Triggered |
|---|---|---|
| **`FAIL_TIMEOUT`** | Connection timeout | No `onConnectionStateChange` callback arrived within `connectionTimeoutMs` |
| **`FAIL_GATT_ERROR`** | GATT stack or connect error | `connectGatt()` returned `null`, or the connection callback arrived in a non-connected state (preserving the Android `status` code, such as `133`) |
| **`FAIL_DISCONNECTED`** | Unexpected disconnect | The link reached `STATE_CONNECTED`, then emitted `STATE_DISCONNECTED` before the hold phase finished (including during RSSI read or optional service discovery) |

That three-way split makes bench triage much faster:
- Mostly **`FAIL_TIMEOUT`** points toward advertising intervals, RF range, radio contention, or a peripheral slow to resume advertising after a disconnect (try increasing `disconnectWaitMs`).
- Mostly **`FAIL_GATT_ERROR`** (with preserved status codes) points toward Android GATT stack state, peripheral connection-parameter negotiation, or controller errors.
- Mostly **`FAIL_DISCONNECTED`** means the initial handshake succeeded, but the peripheral dropped the connection during the hold window (supervision timeout, firmware watchdog reset, or brownout).

### Success-Rate Verdict Rules

Each completed run (including a user-aborted run, scored over completed attempts only) is summarized into a three-level `Verdict` (`PASS`, `WARNING`, `FAIL`):

| Verdict | Threshold | Notes |
|---|---|---|
| **`PASS`** | `successRate >= 95%` | Requires `10/10` on a 10-cycle run; allows up to `2` failures on `50` cycles |
| **`WARNING`** (WARN) | `90% <= successRate < 95%` | `9/10` (`90.0%`) lands here, not `PASS` |
| **`FAIL`** | `successRate < 90%` | Also returned for an empty run (`0` attempts → `0%`) |

One deliberate simplification to note: **the verdict depends exclusively on the success rate.** Connect latency percentiles, RSSI, and the error-category mix are displayed alongside it for diagnosis, but they do not alter the `PASS` / `WARNING` / `FAIL` badge.

```kotlin
enum class AttemptStatus { SUCCESS, FAIL_TIMEOUT, FAIL_GATT_ERROR, FAIL_DISCONNECTED }
enum class Verdict { PASS, WARNING, FAIL }

fun verdict(success: Int, fail: Int): Verdict {
    val total = success + fail
    val rate = if (total > 0) success.toFloat() / total * 100f else 0f
    return when {
        rate >= 95f -> Verdict.PASS
        rate >= 90f -> Verdict.WARNING
        else        -> Verdict.FAIL
    }
}

fun errorBreakdown(attempts: List<AttemptResult>): Map<AttemptStatus, Int> =
    attempts.filter { it.status != AttemptStatus.SUCCESS }
            .groupBy { it.status }
            .mapValues { it.value.size }
```

---

## 4. Avoiding Location Permissions on Android 12+ (`neverForLocation`)

Historically, Android forced every BLE scanner to request `ACCESS_FINE_LOCATION` because nearby BLE advertisements can be used to infer a user's physical location. Engineers installing a bench diagnostic utility rightly raise an eyebrow when a BLE test tool asks for GPS/location access on a modern phone.

On **Android 12 (`API 31`) and higher**, you can avoid location permissions altogether by capping legacy Bluetooth and location permissions at `maxSdkVersion="30"` and declaring `BLUETOOTH_SCAN` with `android:usesPermissionFlags="neverForLocation"` alongside `BLUETOOTH_CONNECT`:

```xml
<!-- Android 11 (API 30) and below only -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30" />

<!-- Android 12 (API 31) and above: no location permission required -->
<!-- requires xmlns:tools="http://schemas.android.com/tools" on <manifest> -->
<uses-permission
    android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation"
    tools:targetApi="s" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

Pairing the manifest with a small, unit-testable policy object keeps runtime permission checks and OS version branching out of your UI layer:

```kotlin
object BlePermissionPolicy {
    const val API_S = 31

    fun requiredPermissions(sdkInt: Int): List<String> =
        if (sdkInt >= API_S)
            listOf(Manifest.permission.BLUETOOTH_SCAN, Manifest.permission.BLUETOOTH_CONNECT)
        else
            listOf(Manifest.permission.ACCESS_FINE_LOCATION)

    fun isSatisfied(sdkInt: Int, granted: Map<String, Boolean>) =
        requiredPermissions(sdkInt).all { granted[it] == true }

    // Android 11 and below: BLE scan results require the system Location toggle ON
    fun requiresLocationServiceEnabled(sdkInt: Int) = sdkInt < API_S
}
```

Two practical details to keep in mind:
- **Android 11 (`API 30`) and below:** Even with `ACCESS_FINE_LOCATION` granted, Android requires the system Location toggle to be turned on before `BluetoothLeScanner` returns scan results. Checking `LocationManagerCompat.isLocationEnabled(...)` lets the app prompt the user to flip the toggle without ever requesting or storing actual location coordinates.
- **General Android caveat on `neverForLocation`:** As general Android OS behavior, declaring `neverForLocation` tells the system your app will not derive physical location from scan results, and Android may filter out certain beacon-type advertisements as a result. That trade-off is well-suited for a peripheral connection stability tool, though it would be the wrong choice for an iBeacon/Eddystone ranging app.

---

## 5. The Tool I Built: Transparent Disclosure, Free vs. Pro, and Current Limits

Full disclosure: I'm an independent developer (BigIsland), and the patterns above come directly from an Android utility I built called **BLE Stability Tester** (**Android only — not available on iOS**).

Under the hood, it is written in Kotlin with Jetpack Compose, Hilt, Room (local run history), `kotlinx-serialization`, `opencsv`, MPAndroidChart, and Google Play Billing (`minSdk 26`, `targetSdk 36`, requiring BLE hardware). There are no user accounts, no ad SDKs, and no developer analytics SDKs in the dependency list. Because the app integrates Google Play Billing for optional Pro unlocks and restores, the merged manifest includes `INTERNET` and `ACCESS_NETWORK_STATE` alongside `com.android.vending.BILLING`—so I do not describe it as an offline-only app.

### Free vs. Pro Breakdown

- **Free:**
  - Unlimited BLE scanning (`SCAN_MODE_LOW_LATENCY`) with name substring filter, RSSI threshold filter (default `-100 dBm`), and sorting by RSSI, name, or last seen
  - Up to **10 connections per run** (runs the full **Quick** preset; **Standard** 50 and **Stress** 200 show a lock icon and open the upgrade dialog)
  - Full result statistics (Avg, Median, Min, Max, P95, P99, 8-bucket latency histogram, 3-category error breakdown, and `PASS` / `WARNING` / `FAIL` verdict) plus local test history
- **Pro (US $5.99 one-time purchase — no subscription; actual price is shown by Google Play and may differ by country):**
  - Up to **500 connections per run**, including the **Standard (50)** and **Stress (200)** presets
  - **CSV and JSON text export** via Android's plain-text share sheet (`Intent.ACTION_SEND` / `text/plain` using `EXTRA_TEXT`, with the filename in `EXTRA_SUBJECT`)—built for quick pasting into notes, email, or chat rather than generating file attachments or PDF reports

Three honest details about the Pro export format before you rely on it in a workflow:
1. **Plain text share, not file attachments or PDFs:** Receiving apps receive raw CSV or JSON text via `EXTRA_TEXT`; no file is attached and there is no PDF report generator.
2. **Summary blocks omit percentiles:** The JSON `summary` object contains `totalAttempts`, `successCount`, `failCount`, `successRate`, and `avgLatencyMs`, and the CSV header includes Total / Success / Fail / Rate. Neither summary block includes Median, P95, or P99—though every individual attempt's latency is exported in the rows/array if you want to compute percentiles in a script or spreadsheet.
3. **MAC addresses are included in exports:** Both CSV and JSON exports contain the target peripheral's MAC address, so mask or strip it before pasting output into public issue trackers or forums.

### Current Limits

I prefer stating what a tool does *not* do up front:

- **Android only.** There is no iOS version.
- **Foreground-only execution (no screen wake lock).** Tests run inside the screen's `viewModelScope` with no Foreground Service, no background worker, and no `FLAG_KEEP_SCREEN_ON` or wake lock. Keep the app in the foreground and the screen on during a test; background completion is not supported.
- **Focused scope.** It measures connect latency, optional GATT service discovery, hold-time stability, and single-shot RSSI at connect. It has no demo/simulator mode, does not perform GATT Read/Write/Notify throughput or load testing, and does not export PDFs or file attachments.

**Google Play (Android only):** https://play.google.com/store/apps/details?id=com.bigbirdtech.blestabilitytester

*Trademark notice: Bluetooth® is a registered trademark of Bluetooth SIG, Inc. This app and article are independent and not affiliated with or endorsed by Bluetooth SIG, Inc.*

---

## Questions for Embedded & BLE Engineers

If you build or QA BLE peripherals against Android phones, I would be interested in your engineering perspective in the comments:

1. **Most revealing bench parameters:** Beyond reconnect cycles, optional service discovery, and hold duration, which GATT operations (for example, MTU negotiation, a single characteristic read/write round trip, or notification subscription) catch the highest percentage of real firmware regressions in your test bench?
2. **Android stack quirks across OEMs:** When running 50–200 consecutive reconnect cycles on Android devices, what inter-attempt cooldown (`disconnectWaitMs`) or `disconnect()` / `close()` timing strategies have been most reliable in your experience for keeping status `133` noise out of your measurements?
