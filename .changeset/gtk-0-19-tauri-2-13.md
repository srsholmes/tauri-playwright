---
'@srsholmes/tauri-playwright': minor
---

Move the `tauri-plugin-playwright` crate to the GTK stack Tauri 2.13 uses (`gtk` 0.19, `webkit2gtk` 3, `glib`/`gio`/`cairo-rs` 0.22), so it builds on Linux next to Tauri 2.13. Both `gtk` 0.18 and 0.19 link the native `gtk-3` library, so Cargo refuses to have both in one tree. The crate now requires `tauri` 2.13 or newer.
