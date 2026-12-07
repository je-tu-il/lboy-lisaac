# lboy — 35,485 FPS Headless GameBoy Emulator in LisaacΩ

**lboy** emulates **100,000 full GameBoy frames** (Sharp LR35902 CPU @ 70,224 T-cycles/frame + 160×144 framebuffer) in **2.82 seconds**, reaching **35,485 FPS** (**594.1x real-time**).

---

## Visual Performance Comparison

```text
Emulation Speed (FPS) — Higher is better
──────────────────────────────────────────────────────────────────────
lboy (LisaacΩ, single-thread)  ████████████████████████████████████  35,485 FPS (594.1x real-time)
Original GameBoy (59.73 FPS)   ▏                                         59.7 FPS (1.0x)
```

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lboy\lboy.li -hyper_boost -cc_option "-march=native" -q
.\projects\lboy\lboy.exe 100000
```
