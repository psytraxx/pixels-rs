# pixels-rs

`no_std` ESP32-S3 demo: a rotating 3D wireframe cube with particles on the 536×240 RM67162 AMOLED (CST816S touch rotates it). 50–60 FPS comes from tile-based dirty tracking + PSRAM double buffering in `src/display.rs`.

## Build
`rust-toolchain.toml` pins `esp-1.100` (`espup install --name esp-1.100 --toolchain-version 1.100.0.0`). CI installs the same, so bump both together. `cargo run --release` flashes and monitors (runner in `.cargo/config.toml`). `export-esp.sh` is bash: from fish, use `bash -c '. ~/export-esp.sh; cargo check'`.

## Invariants: read before touching display.rs or main.rs
- **Three tile generations** (`current`, `prev`, `prev2`) are required, not two. After the swap, the back buffer holds the frame from two frames ago: clear `prev | prev2`, push `current | prev`. Removing one causes ghosting.
- Clear cost scales with dirty tiles. Particles are never deactivated, so the pool saturates. Keep the emission velocity normalized to exactly `PARTICLE_SPEED`: randomizing its magnitude makes particles hit the walls sooner and tanks FPS.
- Particle RNG is xorshift seeded **once** at boot. Never derive it from the frame timestamp: it's constant within a frame, so every particle emitted that frame would get the same direction.
- New drawing must mark its tiles dirty (`current_tiles.mark_rect`). See `draw_colored_point()`.
- The DRAM heap sits in bootloader-reclaimed RAM, which is capped at 65,552 bytes on the S3 (esp-bootloader-esp-idf 0.7). For more, add a second `heap_allocator!` region. `psram_allocator!` must run after heap init: `Vec`s allocated after it land in PSRAM (that's how the framebuffers get there).
- The display staging buffer must equal the DMA TX buffer (32,000 bytes), so each flush is one transaction. RX needs ≥1 descriptor even though the display is write-only.
- GPIO38 (PMICEN) high before display init. `Rotation::Deg270`, not mirrored.
- `mem::forget` is denied: it's unsound with esp-hal DMA buffers mid-transfer.
- Logging goes over USB-Serial-JTAG via `esp_log::init_usb!` (esp-println is deprecated).
- The FPS text path does no heap allocation. Keep it that way.
