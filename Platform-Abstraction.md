# Platform Abstraction

The agent uses platform traits defined in `mesh-agent-core` to abstract OS-specific operations. Each trait has a factory function that detects the runtime environment and returns the appropriate implementation.

## Traits

| Trait | Purpose | Dispatch | Null Fallback |
|-------|---------|----------|---------------|
| `ScreenCapture` | Frame grabbing | `async_trait` + `Box<dyn ScreenCapture>` | `NullCapture` |
| `InputInjector` | Keyboard/mouse injection | Sync, object-safe | `NullInput` |
| `ServiceLifecycle` | Service manager notifications | Sync, object-safe | `NullServiceLifecycle` |

`ScreenCapture` requires `async_trait` because frame capture is inherently async. The other two traits are synchronous and natively object-safe.

## Platform Implementations

| Trait | Linux | Windows |
|-------|-------|---------|
| `ScreenCapture` | X11 via `x11rb` pure Rust (feature-gated: `x11`) | DXGI Desktop Duplication |
| `InputInjector` | Planned (evdev) | Win32 `SendInput` |
| `ServiceLifecycle` | systemd `sd_notify` | Windows SCM |

## Factory Functions

```rust
// Returns the best available implementation for the current platform.
// Falls back to null implementations in headless/container environments.
create_screen_capture()      -> Box<dyn ScreenCapture>
create_input_injector()      -> Box<dyn InputInjector>
create_service_lifecycle()   -> Box<dyn ServiceLifecycle>
```

## Runtime Detection (Linux)

`platform-linux` provides `detect_runtime()` which distinguishes between:

```
detect_runtime()
    │
    ├── Container (Docker/Podman)    → checks /.dockerenv, /proc/1/cgroup
    ├── Systemd bare metal           → checks NOTIFY_SOCKET env
    └── Other                        → fallback
```

Null implementations are returned when running in containers or environments where the real backend is unavailable (e.g., no X11 display).

## X11 Screen Capture

The `x11` feature enables real screen capture via `x11rb` (pure Rust, no `libxcb` system dependency):

1. **Connection**: `X11Capture::new()` connects to the X server via `$DISPLAY`, queries the root window geometry
2. **Frame grab**: `next_frame()` calls `GetImage` with `ZPixmap` format on the root window
3. **Pixel conversion**: X11 returns BGRX — the capture converts in-place to RGBA by swapping B↔R and setting alpha to 255
4. **JPEG encoding**: The relay's `capture_loop` compresses RGBA frames to JPEG (quality 70) via the `image` crate, falling back to raw if encoding fails
5. **Frame rate**: ~10 FPS (100ms interval between captures)

## Capability Detection

`platform-linux` provides `has_display()` to detect whether a graphical display server is available:

```rust
pub fn has_display() -> bool
```

Detection uses socket probing (`UnixStream::connect`) rather than checking file existence — this correctly handles WSLg stubs on WSL2 (X11 socket exists but isn't functional) and numbered Wayland sockets (`wayland-0`, `wayland-1`, etc.).

The agent uses this at startup to conditionally register capabilities:

- **Terminal** and **FileManager** are always advertised (available on all platforms)
- **RemoteDesktop** is only advertised when `has_display()` returns true (Linux) or unconditionally on Windows

Capabilities are sent in the `AgentRegister` control message, persisted to the `devices.capabilities` JSON column in the database, and exposed via the Device REST API. The web client uses them to hide unsupported session tabs (e.g., Desktop and Chat tabs are hidden for headless agents).

## Compilation

- Linux implementations live in `platform-linux` and compile unconditionally (X11 is feature-gated)
- Windows implementations live in `platform-windows` and are behind `#[cfg(windows)]` — they compile on Linux as stubs
- Null implementations live in `mesh-agent-core` and are always available

## Input Wire Types

Keyboard and mouse events use shared wire types defined in `mesh-protocol`:

```rust
struct KeyEvent {
    key: KeyCode,      // USB HID-inspired key codes
    pressed: bool,
}

enum MouseButton { Left, Right, Middle, X1, X2 }
```

`KeyCode` covers the full standard keyboard layout (letters, digits, modifiers, arrows, function keys, numpad, media keys) and is serialized via MessagePack for cross-language compatibility.
