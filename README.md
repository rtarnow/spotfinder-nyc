# SpotFinder NYC

Could traffic cameras help drivers find street parking in New York City? I built this prototype with AI coding tools to explore that question. The interactive map demonstrates how drivers could explore curbside availability. The Python backend uses YOLO to detect vehicles in uploaded photos.

**What works today:** You can test detection on a street photo. The demo map uses simulated availability. A gap between vehicles can still be a driveway, a hydrant clearance area or a restricted zone.

## What I learned

Coming from finance, I taught myself how to connect a map, a web interface and a computer vision model. The hardest product question was whether I could reliably get fresh images with a clear view of the curb and permission to use them commercially. Those are questions I now ask when evaluating early-stage technology investments.

## Original setup notes

# SpotFinder NYC (prototype)

An NYC street-parking map that uses computer vision on street images to estimate which curbside zones
**might** be open. Free hobby prototype that runs entirely on your own computer.

> **Current status: Phase 2.** Upload a street photo and a local AI model (YOLO) finds the cars, trucks, buses and
> motorcycles in it and draws boxes around them. The map's cameras and curb-zone colors are still **simulated demo
> data**, labeled "Demo". Real AI results are labeled "Real AI detection".

The app has two parts that run side by side:

| Part | Folder | Address | What it does |
|------|--------|---------|--------------|
| Website | `frontend/` | http://localhost:3000 | Map, dashboard, uploads (Next.js) |
| AI server | `backend/` | http://localhost:8000 | Vehicle detection (Python, FastAPI, YOLO) |

---

## One-time setup (Mac)

1. **Node.js:** install the LTS version from https://nodejs.org (done in Phase 1).
2. **Website packages** (done in Phase 1):
   ```bash
   cd ~/Desktop/spotfinder-nyc/frontend
   npm install
   ```
3. **AI server:**
   ```bash
   cd ~/Desktop/spotfinder-nyc/backend
   chmod +x setup.sh start.sh
   ./setup.sh
   ```
   This finds a compatible Python (3.9 to 3.14), creates a private environment in `backend/.venv`, installs
   FastAPI and Ultralytics YOLO (a few hundred MB, a few minutes) and downloads the small `yolo11n.pt` model (~5 MB).
   If it says no compatible Python was found, install Python 3.12 from https://www.python.org/downloads/macos/ and run
   `./setup.sh` again.

(Change `~/Desktop/spotfinder-nyc` if you keep the project somewhere else.)

## Every time: start both servers

Use **two Terminal windows** (Cmd+N opens a new one). Leave both open while you use the app.

**Window 1, AI server:**
```bash
cd ~/Desktop/spotfinder-nyc/backend
./start.sh
```
Wait for `Application startup complete`.

**Window 2, website:**
```bash
cd ~/Desktop/spotfinder-nyc/frontend
npm run dev
```
Open **http://localhost:3000**, go to the **Upload** tab and check it says **"AI server connected"**.

To stop either one, click its window and press **Ctrl+C**.

## Check the AI server on its own (optional)

With the AI server running, in a third Terminal window:
```bash
cd ~/Desktop/spotfinder-nyc/backend
.venv/bin/python tests/smoke_test.py
open smoke_test_result.jpg
```
It sends a sample street photo (a bus scene that ships with YOLO), prints what was found, checks that bad uploads get
friendly errors, and saves `smoke_test_result.jpg` with the boxes drawn so you can see they sit on the vehicles.
Use your own photo with `.venv/bin/python tests/smoke_test.py ~/Desktop/my_street.jpg`.

Fast unit tests (no server needed): `.venv/bin/python -m pytest tests`

You can also try the AI server in your browser at http://localhost:8000/docs.

---

## What you can do now

- **Map:** centered on Manhattan; zoom and drag; works on phones.
- **Neighborhood search:** pick a neighborhood; the map flies there and the dashboard shows cameras within 1.5 km.
- **Parking markers (demo):** green = possibly open, red = occupied, gray = unknown / low confidence.
- **Upload + real AI detection:** drop in JPG/PNG/WebP street photos (up to 15 MB). Each is analyzed automatically:
  - colored boxes around each vehicle: **blue** car, **orange** truck, **purple** bus, **pink** motorcycle;
  - total vehicle count, count per type, and the confidence score for every detection;
  - uncertain detections (under 50%) get dashed boxes and a ⚠ warning;
  - boxes stay lined up on the vehicles at any screen size, including sideways phone photos.
- **Camera panel:** link an upload to a camera and its photo appears there with real boxes. The curb-zone list below
  it is still demo data until Phase 3.
- **Errors:** wrong file types, damaged images, iPhone HEIC files, oversized files and a stopped AI server all show a
  plain-English message. "Retry" appears when trying again can help.

### Things the app deliberately does NOT claim

- A vehicle box is **not** a parking space. Vehicle colors are kept different from the green/red/gray parking colors
  for that reason. Working out which curb zones are empty is Phase 3.
- "No vehicles found" doesn't mean the curb is free: vehicles can be hidden, too small or cut off.
- Green never means legal to park. Parking rules (hydrants, driveways, bus stops, alternate-side) are Phase 4.
- Demo cameras are made-up positions, **not** NYC DOT cameras.

---

## Project layout

```
spotfinder-nyc/
├── README.md
├── backend/                       ← AI server (Python)
│   ├── setup.sh / start.sh        ← one-time setup / start the server
│   ├── requirements.txt           ← Python packages
│   ├── app/
│   │   ├── main.py                ← web API: GET /health, POST /detect
│   │   ├── detector.py            ← image checks + YOLO vehicle detection
│   │   └── config.py              ← settings (model, confidence, image size)
│   └── tests/
│       ├── test_detector.py       ← unit tests
│       └── smoke_test.py          ← end-to-end check against the running server
└── frontend/                      ← website (Next.js + TypeScript + Tailwind + Leaflet)
    └── src/
        ├── components/
        │   ├── SpotFinderApp.tsx   ← main screen and app state
        │   ├── MapView.tsx         ← Leaflet map, markers, legend
        │   ├── NeighborhoodSearch.tsx
        │   ├── Dashboard.tsx       ← counts + camera list
        │   ├── CameraPanel.tsx     ← one camera's image and zones
        │   ├── UploadPanel.tsx     ← upload, analysis status, preview
        │   └── DetectionViewer.tsx ← draws AI boxes on an image + summary
        ├── data/                   ← demo cameras, neighborhood list
        └── lib/
            ├── api.ts              ← talks to the AI server
            ├── types.ts, utils.ts, demoImage.ts
```

### Settings you might want to change

In `backend/app/config.py` (or as environment variables before `./start.sh`):

| Setting | Default | Meaning |
|---------|---------|---------|
| `SPOTFINDER_MODEL` | `yolo11n.pt` | Model file. `yolo11s.pt` is more accurate but slower. |
| `SPOTFINDER_MIN_CONFIDENCE` | `0.25` | Ignore detections below this |
| `SPOTFINDER_IMAGE_SIZE` | `960` | Larger finds smaller/distant cars but is slower |
| `SPOTFINDER_DEVICE` | `cpu` | `mps` uses the Apple Silicon GPU |

Example: `SPOTFINDER_MODEL=yolo11s.pt ./start.sh`

If the AI server must run somewhere other than `localhost:8000`, create `frontend/.env.local` with
`NEXT_PUBLIC_BACKEND_URL=http://your-address:port` and restart the website.

**Licensing note:** Ultralytics YOLO is free under the AGPL-3.0 license, which is fine for this hobby project. If you
ever launch or sell the app publicly, revisit this (Ultralytics sells a commercial license, and there are
alternatives).

## Roadmap

| Phase | What | Status |
|------|------|--------|
| 1 | Map, demo cameras, neighborhood search, dashboard, image upload | ✅ Done |
| 2 | Local Python AI server (FastAPI + YOLO): vehicle boxes, counts, confidence | ✅ Built |
| 3 | Draw curbside zones on an image; estimate which are occupied | Next |
| 4 | Authorized NYC DOT camera access + NYC Open Data parking rules | |
| 5 | Connect everything into one usable prototype | |

## Troubleshooting

| Problem | Fix |
|------|------|
| Upload tab says **"AI server not running"** | Start it: `cd ~/Desktop/spotfinder-nyc/backend` then `./start.sh`. Keep that window open. |
| `./setup.sh: Permission denied` | Run `chmod +x setup.sh start.sh` in the backend folder first. |
| `The backend isn't set up yet` | Run `./setup.sh` before `./start.sh`. |
| `address already in use` when starting the AI server | It's already running in another window. Use that one, or close it with Ctrl+C. |
| "Model didn't load" | Look at the AI server window for the error; run `./setup.sh` again (needs internet the first time). |
| First detection is slow | Normal: the model warms up. Later ones take well under a second on most Macs. |
| iPhone photo rejected as HEIC | Open it in Preview → File › Export → Format: JPEG, then upload the JPG. |
| `npm: command not found` | Install Node.js, then close and reopen Terminal. |
| Map area is blank | Map tiles load from OpenStreetMap, so check your internet connection. |
| Anything else | Copy the full error text from the Terminal window or browser and paste it to Claude. |
