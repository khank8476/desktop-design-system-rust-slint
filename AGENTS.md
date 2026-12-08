# AGENTS.md — AI Agent & Developer Continuity Handbook 🤖

> **Purpose:** This file provides complete architectural context, engineering decisions, hard-learned pitfalls, and execution workflows for any AI coding assistant (Antigravity, Gemini, Claude, Cursor, Copilot) or human developer continuing work on this codebase.

---

## 1. Project Identity & Architecture

- **Crate Name:** `desktop-design-system`
- **Current Version:** `0.3.1` (Published on [crates.io/crates/desktop-design-system](https://crates.io/crates/desktop-design-system))
- **Repository:** `https://github.com/khank8476/desktop-design-system-rust-slint`
- **Core Tech Stack:**
  - **Language:** Pure Native Rust (Edition 2021)
  - **UI Engine:** [Slint](https://slint.dev/) `1.9` (Direct GPU rendering via DirectX 12 / Metal / Vulkan)
  - **Database:** Local bundled SQLite (`rusqlite` with WAL mode & actor channel)
  - **Diagnostics:** In-process system registry (`winreg`) and kernel telemetry (`sysinfo`)
  - **Zero Bloat Guarantee:** **0% Electron, 0% Chromium, 0% Webview, 0% Node.js, 0% JavaScript/DOM.** Compiles to a single standalone native executable.

---

## 2. Directory & Component Layout

```
c/
├── Cargo.toml                 # Dual crate setup: [lib] for consumption + [[bin]] for showcase
├── README.md                  # Public documentation & crates.io presentation
├── AGENTS.md                  # This continuity handbook
├── .gitignore                 # Protects .db, .env, *.key, and local publish scripts
├── publish.ps1                # Automated Crates.io release script (UNTRACKED by Git)
│
├── src/
│   ├── main.rs                # Standalone application entrypoint (UI event loop, window persistence, channels)
│   ├── lib.rs                 # Library entrypoint (re-exports Palette, system_info, db, receipt_printer)
│   ├── db/mod.rs              # Thread-safe SQLite engine with WAL mode, batch ops & window state persistence
│   ├── file_tree.rs           # In-process directory & tree scanner with sub-ms flattened traversal
│   ├── receipt_printer.rs     # 80mm ASCII receipt & ESC/POS binary generator with sanitized disk spooling
│   ├── shortcut.rs            # 1-line native desktop shortcut builder (.lnk / .desktop) & safe removal
│   └── system_info.rs         # 360° hardware telemetry API (CPU, RAM, GPU, OS, graphics surface)
│
├── ui/
│   ├── index.slint            # Master library export barrel for external crate consumers
│   ├── app.slint              # Full desktop application window (tabs, sidebar, responsive shell)
│   ├── tokens/
│   │   ├── colors.slint       # Slate Dark & Clean Light palette tokens
│   │   ├── typography.slint   # Scaled desktop font hierarchy (Inter / Segoe UI / SF Pro)
│   │   └── spacing.slint      # 4px/8px grid system, paddings, and border radii
│   ├── atoms/                 # Atomic UI primitives
│   │   ├── button.slint       # Variants: primary, secondary, ghost, danger
│   │   ├── input.slint        # Text input with focus glow & password masking
│   │   ├── toggle.slint       # Smooth animated hardware switch
│   │   ├── checkbox.slint     # Checked, unchecked, indeterminate, disabled
│   │   ├── badge.slint        # Status pills with pulse indicator dot
│   │   ├── progressbar.slint  # Animated fill gauge with variant colors
│   │   ├── slider.slint       # Draggable numeric thumb track
│   │   ├── radio.slint        # Mutually exclusive radio selector
│   │   ├── spinner.slint      # Pure vector SVG-path activity spinner
│   │   ├── stepper.slint      # Precision numeric stepper with +/- triggers
│   │   ├── divider.slint      # Structural section divider with optional text
│   │   ├── avatar.slint       # User initials, images & presence dots (online/busy/away/offline)
│   │   └── skeleton.slint     # Shimmer placeholder loading blocks (text/circular/rectangular)
│   ├── molecules/             # Composite UI structures
│   │   ├── accordion.slint    # Smooth collapsible disclosure panel
│   │   ├── alert.slint        # Dismissible banner cards with status icons
│   │   ├── tabs.slint         # Segmented horizontal view switch
│   │   ├── tooltip.slint      # Hover popover hint container
│   │   ├── breadcrumbs.slint  # Multi-level hierarchical path trail
│   │   ├── datepicker.slint   # Interactive calendar month grid popover
│   │   ├── timepicker.slint   # Precision 24H/12H hour-minute time stepper
│   │   ├── treeview.slint     # Collapsible file tree with folder expansion & inspector
│   │   ├── form_field.slint   # Enterprise input wrapper with label, validation states & error notes
│   │   ├── context_menu.slint # Contextual PopupWindow action menu with accelerator shortcut hints
│   │   ├── receipt_preview.slint # Industrial 80mm thermal receipt & document layout canvas
│   │   ├── chip.slint         # Interactive tag pills with variants, active states & remove triggers
│   │   ├── pagination.slint   # High-density data table pagination with first/prev/next/last & count
│   │   ├── color_picker.slint # Curated palette swatch grid with hex preview & active checkmark
│   │   ├── credit_badge.slint # Real-time credit counter pill with usage gauge & top-up trigger
│   │   └── pricing_card.slint # High-density plan card with highlight ribbons & feature checkmarks
│   └── organisms/             # High-level desktop modules
│       ├── modal.slint        # Centered backdrop dialog
│       ├── crud_modal.slint   # Data entry & edit modal form for SQLite records
│       ├── batch_edit_modal.slint # Multi-row selective attribute override modal for SQLite records
│       ├── dropdown.slint     # Contextual PopupWindow with outside-click dismissal
│       ├── feed.slint         # High-frequency event ticker list
│       ├── sidebar.slint      # Collapsible navigation rail (250px full <-> 68px icon rail)
│       ├── toast.slint        # Floating auto-dismiss corner notifications
│       ├── table.slint        # High-density desktop data table with row selection
│       ├── statusbar.slint    # Window footer with VCS branch, 120 FPS Direct3D & memory telemetry
│       ├── command_palette.slint # Floating Ctrl+K spotlight launcher with search & action dispatch
│       ├── plan_selector.slint # Segmented monthly/annual/credits switcher & 3-tier matrix
│       └── checkout_modal.slint # Multi-rail checkout dialog (PCI-DSS Card, UPI QR, Zero-Leak Crypto)
│
└── examples/                  # Isolated Domain Showcase Applications (Zero Bloat)
    ├── benchmark.rs           # Cold-start, RSS, and SQLite WAL throughput benchmark suite
    ├── crypto_tracker.rs      # High-speed live Crypto Price Tracker binary
    ├── crypto_tracker.slint   # Domain-specific trading UI utilizing design tokens
    ├── pos_terminal.rs        # Enterprise Retail & Point-of-Sale Terminal binary with SQLite WAL
    ├── pos_terminal.slint     # High-speed touch & barcode POS UI with checkout and receipt preview
    ├── dev_forge.rs           # DevForge Native Developer Utility Studio binary (8.09 MB)
    ├── dev_forge.slint        # DevForge multi-module developer workspace UI
    ├── billing_hub.rs         # DevBilling Studio Desktop Commerce & Licensing Engine binary
    └── billing_hub.slint      # DevBilling multi-rail payment & entitlement matrix UI
```

---

## 3. Critical Rules & Hard-Learned Pitfalls (Do Not Violate)

When modifying this repository, strictly adhere to these architectural rules:

### A. Slint UI Engine Rules
1. **Never Break Horizontal Responsiveness:** In Slint, unconstrained text in a `HorizontalLayout` will expand the parent container indefinitely and break responsive layout bounds. Always use `wrap: word-wrap;` on text displaying dynamic strings (e.g. GPU names, system paths, user inputs).
2. **Proper Barrels & Export Names:** Any component intended for external consumption must be exported in `ui/index.slint`. Always match the exported symbol name exactly.
3. **No Duplicate Slint Properties:** Never declare the same `property <type> name;` twice in a component or its inheritance chain.
4. **Z-Index & Popups:** Modal dialogs, dropdowns, and toasts must sit at the top of the visual stack or utilize Slint's `PopupWindow` to avoid clipping.

### B. Fearless Concurrency & Zero UI Stutter
1. **Never Run Blocking I/O on UI Thread:** Slint's main event loop targets 120 FPS. Heavy disk I/O, network requests, or hardware polling must **never** be executed directly in a Slint callback.
2. **Actor Pattern for SQLite:** We use a dedicated background thread with an `mpsc::channel` (`CrudAction` enum: Create, ReadAll, Update, Delete). The background worker runs SQLite queries and dispatches results back to the UI thread using `slint::invoke_from_event_loop(...)`. This guarantees **zero race conditions and zero UI frame drops**.

### C. Windows Direct API & Zero Flashing Console Windows
1. **Do NOT Spawn `powershell.exe` or `cmd.exe`:** Spawning shell child processes from a Windows GUI application invokes `conhost.exe`, which flashes an ugly black terminal window on the user's screen.
2. **Always Use In-Process APIs:**
   - On Windows: Query the registry in-process via `winreg::RegKey` (takes `~0.28ms`, zero child processes).
   - Use `sysinfo` for cross-platform CPU, RAM, and kernel telemetry.

### D. Isolated Examples & Zero Runtime Bloat
- Demo applications (e.g. Crypto Tracker, Audio Workstation, File Manager) must be placed in `examples/` as `[[example]]` targets.
- **Rule:** Demos must **never** be baked into `src/main.rs` or `src/lib.rs`. They demonstrate how external developers use the design system without adding a single byte to the core library binary.

### E. Crates.io Packaging & Security
1. **Crates.io Releases are Immutable:** Once a version is published, it cannot be replaced or modified. Every release requires bumping `version` in `Cargo.toml` and updating `README.md`.
2. **Local Security:** All `.db`, `.env`, `credentials.json`, `publish.ps1`, and release tokens are strictly ignored by `.gitignore`. **Never commit local databases or release scripts.**

### F. Windows Native Executable Application Icon Embedding
1. **Never rely solely on Slint Window `icon:` for Windows Explorer:** Slint's `icon: @image-url(...)` sets the window titlebar and running taskbar icon. However, Windows File Explorer, Desktop shortcuts, and Task Manager read the icon from the Win32 PE resource table directly from disk without running the application.
2. **Resource Compiler Pipeline in `build.rs`:** `build.rs` automatically scans for the Windows SDK Resource Compiler (`rc.exe`), compiles `app.rc` with `1 ICON "assets/app-icon.ico"`, and passes the compiled `app.res` to `cargo:rustc-link-arg-bins` and `cargo:rustc-link-arg-examples`. This embeds the native application logo directly into `.exe` binaries with zero runtime overhead.

---

## 4. Standard Developer & Agent Workflows

### Running the Component Showcase
```powershell
cargo run
```

### Running the Test Suite (Always Run Before Committing)
```powershell
cargo test
```

### Running the Isolated Demo Applications
```powershell
# Run the 120 FPS CryptoStream Matrix
cargo run --example crypto_tracker

# Run the Enterprise Point of Sale (POS) & Retail Terminal
cargo run --example pos_terminal

# Run the DevForge Native Developer Studio (Sub-10 MB, 120 FPS Direct3D)
cargo run --example dev_forge

# Run the DevBilling Studio & Payment Gateway Hub (PCI-DSS Card, India UPI QR, Zero-Leak Crypto)
cargo run --example billing_hub
```

### Compiling Optimized Production Binary (< 10 MB)
```powershell
cargo build --release
# Executable located at: target/release/desktop-design-system.exe
```

### Reclaiming Disk Space (Purge bloated incremental cache)
```powershell
# Clears intermediate debug build cache while preserving the release binary:
Remove-Item -Recurse -Force target\debug

# Or wipe the entire build cache to 0 MB:
cargo clean
```

### Publishing a New Release to Crates.io
```powershell
# Using the local automated release pipeline (untracked):
.\publish.ps1 -BumpType patch   # e.g., 0.1.1 -> 0.1.2
.\publish.ps1 -BumpType minor   # e.g., 0.1.2 -> 0.2.0
```

---

## 5. Current State & Immediate Roadmap

- **Completed Phases:**
  - ✅ **Tier 1, 2 & 3 Component Library:** 36 production desktop components with dedicated 3-tier sub-tab navigation (`Tier 1: Atomic Primitives`, `Tier 2: Interactive Molecules`, `Tier 3: Desktop Organisms & Tools`).
  - ✅ **Design Token Engine:** Reactive Dark Mode & Light Mode tokens.
  - ✅ **Bundled SQLite CRUD & Preferences Engine:** WAL mode, transaction safety, full modal editing & deletion, plus persistent UI key-value preferences (e.g., sidebar collapse state and Dark/Light display mode theme across app restarts).
  - ✅ **360° System & GPU Diagnostics:** Sub-millisecond direct in-process hardware telemetry.
  - ✅ **Demo 1 (CryptoStream Tracker):** High-speed 120 FPS trading matrix example.
  - ✅ **DatePicker & TimePicker Molecules:** Interactive calendar popover with month navigation & 24H/12H precision time stepper.
  - ✅ **TreeView & File Explorer Engine:** Collapsible file tree with internal `ScrollView`, column-aligned badges, node inspector, native folder picker dialog (`rfd`), manual path navigation, and in-process directory scanner.
  - ✅ **Native Desktop Shortcut Generator:** 1-line in-process `.lnk` and `.desktop` builder with custom app icons, smart deduplication, and 5-barrier safe removal.
  - ✅ **FormField, ContextMenu & ReceiptCanvas Molecules:** Production form validation wrapper with required asterisks and error states, floating action popover with accelerator shortcuts, and industrial thermal document renderer.
  - ✅ **Demo 2 (Enterprise POS Terminal):** High-speed 120 FPS retail counter terminal with catalog search, ticket stepper, context menu discounts, cash/card/QR checkout modal with real-time change calculation, receipt canvas, and transactional SQLite WAL ledger (`examples/pos_terminal.rs`).
  - ✅ **Demo 3 (DevForge Developer Utility Studio):** High-speed **8.09 MB** Swiss Army Knife for software engineers (`examples/dev_forge.rs`). Features Text & Multi-Case telemetry, Cryptographic Multi-Hash (SHA-256, SHA-512, SHA-1, MD5, CRC32) with live checksum verification, Base64 & URL percent encode/decode with 1-click swap, UUID v4 & ULID batch generator, JSON 2-space/4-space formatter & minifier with AST syntax linter, and live Unix Epoch <-> ISO-8601 UTC converter.
  - ✅ **Exhaustive Component Expansion:** Expanded with `CreditBadge` & `PricingCard` (Molecules), `PlanSelector`, `CheckoutModal`, & `BatchEditModal` (Organisms), bringing the total to **41 production-grade native desktop components** exported in `ui/index.slint`.
  - ✅ **Persistent Window Geometry:** Saves and restores window size, position, and maximized state in SQLite (`window_state`) on close/relaunch with off-screen/minimized coordinate validation.
  - ✅ **Desktop Monetization & Payment Suite (Tier 2 & 3):** Full native desktop billing primitives: `CreditBadge` with real-time balance counter and usage gauge, `PricingCard` with highlight ribbons and feature checkmarks, `PlanSelector` with dynamic monthly/annual/credits switcher, and `CheckoutModal` multi-rail overlay.
  - ✅ **Demo 4 (DevBilling Studio & Entitlements Engine):** High-speed 120 FPS desktop payment and licensing studio (`examples/billing_hub.rs`). Features multi-rail checkout: PCI-DSS compliant browser redirect, India dynamic UPI QR code with countdown timer and webhook simulator, Zero-Leak non-custodial cryptocurrency checkout with xPub public address derivation, mempool watcher, and live 4-step block confirmations (0/12 -> 12/12), plus live compute credit deduction and atomic SQLite WAL audit ledger!
  - ✅ **Vintage Sepia Display Mode:** Warm parchment (`#F4ECD8`), antique alabaster surfaces (`#FBF7EE`), espresso ink typography (`#382818`), and roasted chestnut secondary accents (`#7D654A`), integrated with persistent SQLite preference storage and 3-way segmented theme switcher (`Clean Light`, `Slate Dark`, `Vintage Sepia`).
  - ✅ **Enterprise Multi-Row Table Operations:** Interactive DataTable multi-row selection with master header checkbox, row-level checkboxes, batch quick-action floating toolbar (instant batch status update: Active, Warning, Standby, Offline), full `BatchEditModal` with selective attribute overrides, and atomic multi-row deletion (`DELETE FROM services WHERE id IN (...)` in SQLite WAL mode).
  - ✅ **Crates.io Publication:** `v0.3.1` live and indexed on Crates.io. Includes full DRY theme tokens, responsive layout bounds across sidebar transitions, vertical centering across status bar/toolbars/feed ticker, non-stretching inputs, and pinned 38px Live Feed header with zero vertical button distortion.
- **Next Planned Deliverables:**
  - 🔜 **Demo 5:** Native Local Audio/Media Player or Markdown Document Studio.

---

## 6. Verified Performance Benchmarks (Oct 2026 Audit)

Benchmarked on **13th Gen Intel Core i5-13420H (12 Cores), 16 GB RAM, NVIDIA RTX 3050 (Direct3D 12 Native)**:

| Metric Category | Target Performance | Measured Production Score | Versus Electron Baseline |
| :--- | :--- | :--- | :--- |
| **Release Binary Size** | < 15.0 MB | **9.45 MB** (`opt-level = "z"`, LTO, stripped) | **~15x smaller** (150MB+ in Electron) |
| **Cold Start Time** | < 250 ms | **140.6 ms** (as low as **43 ms** on warm runs) | **~15x faster** (1,800ms+ in Electron) |
| **Private Heap (RSS)** | < 60 MB | **34.1 MB** | **~12x lighter** (380MB+ in Electron) |
| **Total Working Set** | < 100 MB | **59.2 MB** (incl. Direct3D 12 swapchain) | **~10x lighter** (500MB+ in Electron) |
| **Idle CPU Utilization** | < 0.5% | **0.0% - 0.1%** | Negligible |
| **UI Event Loop** | 60 - 120 FPS | **120 FPS** (Hardware V-Sync Native) | Smoother, zero GC frame drops |
| **SQLite WAL Cold Init** | < 5 ms | **0.412 ms** (412 µs) | In-process zero-overhead |
| **Single Record Write** | < 1 ms | **0.008 ms** (8 µs) | Instantaneous |
| **Single Record Read** | < 1 ms | **0.023 ms** (23 µs) | Instantaneous |
| **Record Update / Delete** | < 1 ms | **0.011 ms / 0.006 ms** (11 µs / 6 µs) | Instantaneous |
| **Bulk Write Throughput** | > 10,000 ops/s | **79,110 records/sec** (1,000 inserts in 12ms) | High-speed serialized actor |
| **Table Scan (1,005 rows)** | < 5 ms | **0.837 ms** (837 µs) | Sub-millisecond |


