# Deep Code, Architecture, Security & UI Audit Report

**Project:** `desktop-design-system` (`v0.3.1`)  
**Audit Date:** 2026-12-08  
**Scope:** Rust backend (`src/`), isolated examples (`examples/`), Slint design system & tokens (`ui/`), build pipeline (`build.rs`, `Cargo.toml`), and project documentation (`README.md`, `AGENTS.md`).

---

## Executive Summary

Overall, the codebase is well-structured as a dual library + binary crate with a clear atomic design hierarchy (`atoms` -> `molecules` -> `organisms`), bundled SQLite WAL persistence, and zero Electron/Webview overhead. However, a deep audit uncovered **several concrete bugs, architectural/DRY gaps, documentation drift, UI alignment defects, resource/threading violations, and missing desktop UX features** (such as window geometry persistence).

### Severity Breakdown
| Category | Critical / High | Medium | Low / Polish |
| :--- | :---: | :---: | :---: |
| **Security & Process Safety** | 2 | 2 | 1 |
| **Memory, Threads & Real-Time** | 2 | 4 | 1 |
| **CSS / Slint Tokens & DRY** | 1 | 3 | 2 |
| **UI Alignment (Top-Pinned Pills)** | 0 | 2 | 1 |
| **Window State Persistence** | 1 (Missing Feature) | 0 | 0 |
| **Documentation Drift** | 0 | 2 | 1 |

---

## 1. Security Vulnerabilities & Safety Issues

### 1.1 Command Injection & Path Traversal in `src/receipt_printer.rs` (HIGH)
- **Location:** [`src/receipt_printer.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/receipt_printer.rs#L210-L244)
- **Findings:**
  1. `save_receipt_to_disk` constructs filenames using `receipts_dir.join(format!("{}.txt", data.order_no))` without sanitizing `data.order_no`. If `order_no` contains path traversal sequences (`../`) or invalid characters, it can write outside `receipts/`.
  2. `spool_receipt_print` spawns `cmd /c start "" <path>` (line 238). Besides violating the project rule against spawning `cmd.exe` (which flashes `conhost.exe`), passing unvalidated paths into `cmd /c start` is a classic shell metacharacter / command injection vector.
- **Recommendation:** Sanitize `order_no` to `[A-Za-z0-9_-]` before building paths, and replace `cmd /c start` with Windows ShellExecuteW (`ShellExecute` / `open` crate) or `std::process::Command` directly on a safe viewer without `cmd /c`.

### 1.2 UTF-8 Byte-Slice Panic in `src/receipt_printer.rs` (MEDIUM)
- **Location:** [`src/receipt_printer.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/receipt_printer.rs#L35-L42)
- **Finding:** `center_text` truncates long strings via `&text[..width]`. In Rust, slicing a `&str` by byte index panics at runtime if `width` lands inside a multi-byte UTF-8 character (e.g., `•`, `₹`, `é`).
- **Recommendation:** Use `text.chars().take(width).collect::<String>()` and `.chars().count()` for width calculations.

### 1.3 Unprotected `Mutex::lock().unwrap()` & Plaintext Licensing in `examples/billing_hub.rs` (MEDIUM)
- **Location:** [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L179-L355)
- **Findings:**
  1. Multiple UI callbacks call `db.lock().unwrap()`. If any thread panics while holding the mutex, the lock is poisoned and crashes the entire app.
  2. `billing_hub.db` stores plaintext license keys (`LIC-ED25519-...`) without actual cryptographic signature verification (Ed25519 verification is simulated in toast copy only). Acceptable for a demo, but must be documented clearly so consumers do not copy-paste it as production DRM.

### 1.4 `unsafe` Win32 Clipboard FFI in Examples (LOW)
- **Location:** [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L14-L47) and [`examples/dev_forge.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/dev_forge.rs#L31)
- **Finding:** Raw Win32 `OpenClipboard` / `GlobalAlloc` / `GlobalLock` FFI is duplicated across examples. If `GlobalLock` fails or panics occur, `CloseClipboard` / `GlobalUnlock` cleanup relies on linear execution.
- **Recommendation:** Extract a single shared, tested helper (or use `arboard`/`clipboard-win` which are already in the dependency tree via Slint/transitive deps, or wrap the Win32 handle in a Drop guard).

---

## 2. Memory Leaks, Resource Over-Usage & Real-Time Connections

### 2.1 Reference-Cycle Timer Memory Leak in `examples/billing_hub.rs` (HIGH)
- **Location:** [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L302-L358)
- **Finding:** Inside `on_simulate_crypto`, a new `Rc<slint::Timer>` is created on every click and cloned into its own repeating closure (`timer_clone`). Because `Timer` owns the closure and the closure owns `Rc<Timer>`, stopping the timer (`timer_clone.stop()`) **does not break the `Rc` reference cycle**. Every click leaks a `Timer` allocation until process exit.
- **Recommendation:** Store a single reusable `slint::Timer` in `main()` (like `toast_timer` in `src/main.rs`) or pass a `Weak` / break the cycle when finished.

### 2.2 Blocking I/O & Heavy Telemetry on the UI Thread in `src/main.rs` (HIGH)
- **Locations:**
  - Startup opens `DatabaseManager::new("desktop_crud.db")` **3 separate times** synchronously on the UI thread ([`src/main.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L68), [`L100`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L100), [`L595`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L595)) before spawning the background DB actor (which opens a 4th connection).
  - [`on_refresh_hardware_diagnostics`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L685-L695) runs `SystemDiagnostics::query()` synchronously on the UI thread.
  - [`on_tree_toggle_expand`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L706), [`on_tree_refresh_scan`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L732), [`on_tree_load_path`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L781), and [`on_tree_quick_jump`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L814) all run recursive `std::fs::read_dir` / `fs::metadata` scans synchronously on the UI thread (only `on_tree_browse_folder` spawns a background thread).
  - [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L197-L358) locks SQLite on the UI thread instead of using an `mpsc` worker actor.
- **Recommendation:** Consolidate startup preference reads into 1 connection (or load asynchronously via `DbCmd`), move `SystemDiagnostics::query()` and `FileTreeManager` scans off the UI thread, and use `slint::invoke_from_event_loop`.

### 2.3 Redundant `sysinfo` Refresh & Inaccurate CPU Usage in `src/system_info.rs` (MEDIUM)
- **Location:** [`src/system_info.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/system_info.rs#L48-L80)
- **Finding:** `System::new_all()` already refreshes system data, and line 52 immediately calls `sys.refresh_all()` a second time (enumerating all OS processes twice). Furthermore, `sys.global_cpu_usage()` requires two snapshots separated by `sysinfo::MINIMUM_CPU_UPDATE_INTERVAL` (~200ms) to compute a valid delta; querying a brand-new `System` on demand returns stale/0% readings.
- **Recommendation:** Keep a persistent `System` instance in a background telemetry thread (or `Mutex<System>`) and call `refresh_cpu_usage()` + `refresh_memory()` + `refresh_processes(...)` rather than `new_all()` + `refresh_all()` on every poll.

### 2.4 Real-Time Timers & Unbounded/Simulated State (MEDIUM)
- **Findings:**
  1. [`src/main.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L149-L220): The Live Feed timer runs every 1.8s and properly bounds `feed_items` to 40 items (good), **but** startup pushes hardcoded timestamps `"18:54:00"`, `"18:54:01"`, `"18:54:02"` ([lines 116-135](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L116-L135)) and displays `"Active: Clean Light"` even when Vintage Sepia is active ([line 128](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L128)).
  2. [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L167): `now_str()` hardcodes the date `"2026-11-02"` in all ledger entries.
  3. [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L390): `on_toggle_theme` is an empty no-op stub.

---

## 3. Styling Standardization, Design Tokens & DRY Violations

### 3.1 Hardcoded Hex Colors Outside `ui/tokens/colors.slint` (HIGH)
While [`ui/tokens/colors.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/tokens/colors.slint) defines `Palette` with Light, Dark, and Vintage Sepia modes, **226 hardcoded hex color literals** still exist across `ui/atoms/`, `ui/molecules/`, `ui/organisms/`, and `ui/app.slint`:
- [`ui/molecules/receipt_preview.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/molecules/receipt_preview.slint): 48 hardcoded hex values.
- [`ui/organisms/checkout_modal.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/organisms/checkout_modal.slint): 25 hardcoded hex values.
- [`ui/app.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint): 25 hardcoded hex values.
- [`ui/atoms/badge.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/atoms/badge.slint): 15 hardcoded hex values — **and it completely ignores `Palette.sepia-mode`**, only branching on `Palette.dark-mode`!
- [`ui/molecules/alert.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/molecules/alert.slint): 10 hardcoded hex values.
- [`ui/organisms/feed.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/organisms/feed.slint): 8 hardcoded hex values (e.g., `#f59e0b` instead of `Palette.warning`, `#10b981` instead of `Palette.success`).
- [`ui/molecules/chip.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/molecules/chip.slint): 6 hardcoded hex values (also ignores `sepia-mode`).

### 3.2 Hardcoded Typography Sizes & Families (MEDIUM)
- **41 instances** of hardcoded `font-size: <N>px` exist across 12 `.slint` files (including 14 in `checkout_modal.slint`, 5 in `statusbar.slint`, 4 in `pagination.slint`, 3 in `command_palette.slint`, 2 in `app.slint`).
- [`ui/organisms/statusbar.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/organisms/statusbar.slint#L114) hardcodes `font-family: "Consolas, monospace";` instead of defining a `Typography.font-mono` token in [`ui/tokens/typography.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/tokens/typography.slint).
- **Recommendation:** Add `size-2xs: 11px` and `font-mono` to `Typography`, and add semantic tint/badge tokens (`success-bg`, `success-border`, `warning-bg`, `danger-bg`, `info-bg`) to `Palette` so all 3 themes (Light, Dark, Sepia) stay 100% consistent and scalable.

### 3.3 Repeated Logic & Data Duplication (DRY) (MEDIUM)
1. **Command Palette Command List Duplicated:** `palette-commands` is defined statically in [`ui/app.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L128-L139) AND duplicated as `all_commands` in [`src/main.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L1091-L1103). Adding a command in one place without the other causes search/initial state mismatch.
2. **Selected-Row ID Collection Loop Duplicated 3x:** `on_db_batch_delete`, `on_db_batch_set_status`, and `on_db_batch_update` in [`src/main.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L517-L589) repeat the exact same loop to collect selected `i64` IDs from `app.get_db_records()`.
3. **Billing Upgrade Logic Duplicated 2x:** `on_simulate_upi` and `on_simulate_crypto` in [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L252-L280) duplicate the exact same plan/credit activation and ledger update logic.

---

## 4. UI Alignment Audit: Pills & Badges Sticking to the Top

In Slint, when a fixed-height component like `Badge` (`height: 24px`) is placed inside a `HorizontalLayout` alongside taller siblings (like a `Button` at 36px, a 42px header bar, or multi-line/taller text), Slint positions the fixed-height child at `y = 0` (**pinned to the top**) unless the `HorizontalLayout` has `alignment: center` or the `Badge` is wrapped in `VerticalLayout { alignment: center; Badge { ... } }`.

### Confirmed Top-Pinned / Misaligned Instances
1. [`ui/app.slint` (Line 2780)](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L2776-L2793): `Badge { text: "RSS: " + root.hw-app-memory; }` sits next to `Button { text: "Resample"; }` inside `HorizontalLayout { alignment: end; }` — the pill sticks to the top instead of centering vertically with the button.
2. [`ui/app.slint` (Line 1666)](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L1651-L1670): `Badge { text: root.tree-selected-is-folder ? "Folder" : "File"; }` inside the 42px `NODE INSPECTOR` `HorizontalLayout { alignment: space-between; }` sticks to the top. *(Also bug on line 1668: `variant: "secondary"` is invalid in `Badge`, which only accepts `primary`, `success`, `warning`, `danger`, `neutral`.)*
3. [`ui/app.slint` (Lines 2125-2137)](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L2125-L2137): Labels `"USB / Serial:"`, `"Windows Spooler:"`, `"Auto-Guillotine Cutter:"` lack `vertical-alignment: center;` next to 24px `Badge` pills, causing text/pill vertical mismatch.
4. [`ui/app.slint` (Lines 2508-2525 & 2700-2708)](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L2508-L2525): `"Display Mode (Theme Preference)"` and `"Desktop Shortcut Launcher"` `Text` elements lack `vertical-alignment: center;` next to 24px `Badge` pills (`Persistent SQLite`, `Not Created`), making them sit slightly off-center vertically.
5. [`ui/app.slint` (Lines 2813-2827, 2895-2905, 2978-2988, 3040-3050)](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L2813-L2827): Telemetry card headers (`CPU Subsystem`, `Memory (RAM) Engine`, `Graphics & Display`, `Operating System`) place `Text` + `Badge` in `HorizontalLayout { alignment: space-between; }` without `VerticalLayout { alignment: center; }`, pinning the badges/text to the top edge.

---

## 5. Missing Feature: Persistent Window Size, Position & Maximized State

### Current State
- [`ui/app.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/app.slint#L52-L55) sets static `preferred-width: 1080px; preferred-height: 760px;` and [`src/main.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L1134) calls `app.run()` directly without reading or saving window geometry.
- Every time the user resizes, moves, or maximizes the window and closes it, the next launch resets to `1080x760` at the OS default position.

### Recommended Implementation Plan (Using Existing SQLite `preferences` Table)
1. **On Startup (before `app.run()`):**
   - Query `window_state` from `DatabaseManager` (e.g., `"x,y,width,height,maximized"`).
   - Validate bounds before applying so an off-screen/minimized coordinate (like `-32000,-32000` on Windows) is never restored:
     - `width >= 960` and `height >= 680` (respecting `min-width`/`min-height`)
     - `x > -10000 && y > -10000`
   - Apply via Slint's window API:
     - `app.window().set_size(slint::PhysicalSize::new(w, h));`
     - `app.window().set_position(slint::PhysicalPosition::new(x, y));`
     - `if maximized { app.window().set_maximized(true); }`
2. **On Close (`app.window().on_close_requested(...)`):**
   - Read `let pos = app.window().position();`, `let size = app.window().size();`, `let is_max = app.window().is_maximized();`.
   - Note: If `is_max` is true or `app.window().is_minimized()` is true, preserve the last normal (non-maximized/non-minimized) bounds if available, or only overwrite normal bounds when `!is_max && !is_min`.
   - Persist synchronously (or flush via `db_tx` before exiting) to `preferences` under key `"window_state"`, then return `slint::CloseRequestResponse::HideWindow` so the app closes cleanly.

---

## 6. Documentation & Feature Completeness Audit

### 6.1 `README.md` Discrepancies
- **Component Count:** [`README.md` (Line 317)](file:///c:/Users/KAMRAN/Downloads/c/README.md#L317) still states `"36 Components"`. The library in [`ui/index.slint`](file:///c:/Users/KAMRAN/Downloads/c/ui/index.slint) actually exports **41 components** (`13` atoms + `16` molecules + `12` organisms).
- **Missing Tree Entry:** [`README.md` (Lines 65-75)](file:///c:/Users/KAMRAN/Downloads/c/README.md#L65-L75) omits `batch_edit_modal.slint` under `organisms/`.
- **Inconsistent Binary Size:** Line 11 claims `~7.7 MB` while the verified benchmark table on line 294 reports `9.45 MB`.
- **Example Import Snippet:** Lines 97-121 only show a partial subset of older components.

### 6.2 `AGENTS.md` Discrepancies
- **Wrong File Path:** [`AGENTS.md`](file:///c:/Users/KAMRAN/Downloads/c/AGENTS.md) lists `src/db.rs` in the directory tree, whereas the actual file is [`src/db/mod.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/db/mod.rs).
- **Missing Files in Tree:** `src/receipt_printer.rs`, `ui/organisms/batch_edit_modal.slint`, and `examples/benchmark.rs` are missing from the directory tree.
- **Component Count:** Line 202 says `40 production-grade native desktop components`, while `ui/index.slint` exports **41**.
- **Slint Version Note:** `Cargo.toml` specifies `slint = "1.9"` (semver-compatible), which resolves to `1.18.1` in `Cargo.lock`.

### 6.3 Unused / Incomplete Features
- [`examples/billing_hub.rs`](file:///c:/Users/KAMRAN/Downloads/c/examples/billing_hub.rs#L390): `on_toggle_theme` callback is an empty stub.
- [`src/main.rs`](file:///c:/Users/KAMRAN/Downloads/c/src/main.rs#L1027-L1040): Command palette entries `"open-pos"` and `"open-devforge"` only show an informational toast instead of launching or linking, and `"open-billing"` for Demo 4 (`billing_hub`) is missing from the command palette.

---

## 7. Prioritized Action Plan

1. **Fix Security & Leaks First:**
   - Sanitize `order_no` and remove `cmd /c start` in `src/receipt_printer.rs` + fix UTF-8 slicing.
   - Fix the `Rc<slint::Timer>` reference cycle leak in `examples/billing_hub.rs`.
2. **Implement Window State Persistence:**
   - Save and restore `window_state` (`x`, `y`, `width`, `height`, `maximized`) in `src/main.rs` via `app.window().on_close_requested` and SQLite `preferences`.
3. **Fix Remaining Top-Pinned Badges/Pills:**
   - Wrap `Badge` instances in `VerticalLayout { alignment: center; ... }` and add `vertical-alignment: center;` to sibling `Text` labels in `ui/app.slint`, plus fix `variant: "secondary"` -> `"neutral"` on line 1668.
4. **Move Blocking I/O Off UI Thread:**
   - Consolidate startup SQLite reads, and move `SystemDiagnostics::query()` and `FileTreeManager` scans to background worker threads.
5. **Standardize Tokens & Update Docs:**
   - Migrate hardcoded hex colors (starting with `badge.slint`, `chip.slint`, `feed.slint`) into `Palette` with full Sepia support, and update `README.md` and `AGENTS.md` to reflect 41 components and accurate file paths.

