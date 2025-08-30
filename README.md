# Session Conflict Detection Timeline (Three.js)

Interactive timeline to visualize satellite sessions, detect resource/service conflicts, and automatically de‑conflict by shifting future sessions within their tolerance windows. Built with plain HTML + Three.js—no build tools required.

---

## ✨ Features

- **Orthographic timeline** with hour grid & “now” line (Three.js)
- **Interactive sessions**: drag to shift start times (for draggable states)
- **Property panel**: edit state, start/end, duration, tolerance, priority, `DNMService`, `unaryResource`
- **Dynamic labels** update when you change **DNMService**/**unaryResource**
- **Conflict detection** across:
    - same `satelliteIdentifier`
    - overlapping time windows
    - shared `DNMService` (array-aware)
    - shared `unaryResource` **when** `unaryResourceCompatibility === true`
- **Automatic de‑confliction**: shifts future sessions forward (keeping duration) within `toleranceMinutes`; caps to latest allowed when unresolved
- **Session generation**: configurable counts (CMD/RNG/INFO); ~90% of generated sessions are in “future” states (`NOT_AUTHORIZED`, `NEED_ACKNOWLEDGEMENT`, `ACKNOWLEDGED`)
- **JSON panes**: inspect sessions **before/after** conflict resolution
- **State safety**: active sessions (`RUNNING`, `PAUSED`, `ACTIVATED`) never end in the past

---

## 📦 Tech Stack

- **Three.js** (via CDN)
- **Plain HTML/CSS/JS** (no frameworks)

---

## 🚀 Quick Start

1. Clone or download this repository.
2. Confirm the CSS path:
   ```text
   css/timeline_conflict_resolver.css
   ```
3. Open `index.html` in your browser **or** serve locally:
   ```bash
   # Python 3
   python -m http.server 8080
   # or Node
   npx serve .
   ```
4. Use the right‑side control panel:
    - Adjust counts and click **Generate New Set of Sessions**
    - Click a session bar to select; edit properties in the panel
    - Toggle **Resolve automatically conflicts** to apply de‑confliction

---

## 📁 Project Structure

```text
.
├─ index.html                     # App (single file) – loads Three.js via CDN
└─ css/
   └─ timeline_conflict_resolver.css
```

---

## 🧠 Session Model

```ts
type Session = {
  satelliteIdentifier: string;         // e.g., "SAT-001"
  type: "CMD" | "RNG" | "INFO";
  startTime: string;                   // ISO datetime
  endTime: string;                     // ISO datetime
  durationMinutes: number;
  toleranceMinutes: number;            // how far we can shift forward
  earliestStartTimeBound: string;      // ISO (not changed by de-confliction)
  latestStartTimeBound: string;        // ISO
  latestEndTimeBound: string;          // ISO
  state:
    | "NOT_AUTHORIZED" | "NEED_ACKNOWLEDGEMENT" | "ACKNOWLEDGED"
    | "ACTIVATED" | "RUNNING" | "PAUSED" | "FINISHED" | "ABORTED"
    | "CONFLICT" | "CONFLICT_FROM_DNM";
  DNMService: string | string[];       // service(s)/antenna(s)
  unaryResource: string | string[];    // e.g., receiverA/B
  unaryResourceCompatibility: boolean; // if true, shared unaryResource conflicts
  priorityLevel: number;
  dsmTemplateName: string;
  conflicts: string[];
  _originalState?: string;             // internal: restore when conflict clears
};
```

**Important behavior**
- Active sessions (`RUNNING`/`PAUSED`/`ACTIVATED`) are clamped so `endTime ≥ now`.
- When a session flips to `CONFLICT`, we keep `_originalState` for proper revert.

---

## 🔍 Conflict Rules

Two sessions **conflict** if **all** are true:

1. Same satellite: `session.satelliteIdentifier === other.satelliteIdentifier`
2. Overlapping times: `startA < endB && startB < endA`
3. Shared `DNMService` (array‑aware comparison)
4. Shared `unaryResource` **iff** both `unaryResourceCompatibility === true`

If `unaryResourceCompatibility === false`, sessions can **coexist** even when sharing the same unary resource.

---

## 🔧 Auto De‑confliction (high level)

- Applies to future sessions in **`ACKNOWLEDGED`** or **`NEED_ACKNOWLEDGEMENT`** (and those flagged **`CONFLICT`**).
- Shifts a conflicted session **forward** (never earlier) while:
    - Keeping **duration** constant
    - **Not** modifying `earliestStartTimeBound`
    - Never exceeding **tolerance**; if exceeded, leaves it as `CONFLICT` and clamps `endTime`

**Pseudocode**

```text
originalStart = session.startTime
toleranceEnd  = originalStart + toleranceMinutes

while startTime < toleranceEnd:
  if noOverlap(session):
    restoreOriginalState(session); return true
  nextStart = minEndTimeOfOverlaps(session) + 1ms
  startTime = nextStart
  endTime   = startTime + duration
  if endTime > toleranceEnd: break

session.startTime = originalStart
session.endTime   = toleranceEnd
session.state     = "CONFLICT"
return false
```

---

## 🕹️ UI Tips

- **Drag** certain states (`ACKNOWLEDGED`, `NEED_ACKNOWLEDGEMENT`, `NOT_AUTHORIZED`, `CONFLICT`) along the timeline
- **Labels** clip to the session width; increase duration to reveal more text
- **Tolerance arrows** reflect available slack for shifting

---

## ⚙️ Implementation Notes

- Session bars are `THREE.PlaneGeometry`; labels are canvas sprites
- Sub‑rows per satellite avoid bar overlap vertically
- Use minimal full re‑draws; update meshes and text sprites only when needed

---

## 🛣️ Roadmap

- Zoom/pan timeline
- Keyboard nudging & snapping
- JSON import/export
- Tests for conflict/de‑confliction logic
- Advanced resource policies (multi‑lock, weights)

---

## 🤝 Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feat/my-improvement`
3. Commit: `git commit -m "feat: add XYZ"`
4. Push and open a PR

---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- [Three.js](https://threejs.org/)
- Classic interval scheduling / resource locking ideas
