# HYDRO-VISION-3D

**Turning drone video of city roads into a ranked repair list.**

![HYDRO-VISION-3D dashboard](assets/dashboard.png)

> **First Prize**, Smart City Drone-AI Challenge
> ELCIA Next-Gen Innovative Tech Hackathon 2026 · ELCIA Tech Summit 2026, Bengaluru

> **This is a project overview.** The source code, trained models and datasets are private and are not part of this repository.

---

## The problem

Every monsoon, Indian city roads develop potholes, open manholes, flooding and blocked drains. Finding them still depends largely on manual inspection and citizen complaints.

Drone video can cover a road quickly, but it creates a new problem: the same pothole appears in hundreds of frames. A city engineer cannot act on thousands of repeated detections.

## What it does

HYDRO-VISION-3D follows each hazard through the video and turns all of its sightings into **one record**, with one photo and one priority score. Those records are then ranked, so a repair team can see what to look at first.

```
Video  →  Detect  →  Track  →  One record per hazard  →  Score  →  Ranked list
```

## Example run

From one 88-second, 2,648-frame test video:

| | |
|---|---|
| Objects tracked | 82 |
| Hazards kept after filtering | **29** |

This shows how far the system reduces repeated and short-lived detections. It is not a measure of accuracy.

## Current status

The project is in active development and is **not yet ready for operational use**.

| Capability | Status |
|---|---|
| Pothole detection | Working, being improved |
| Open manhole and drainage overflow detection | In the model, more testing needed |
| Waterlogging and damaged footpath detection | Switched off until retrained |
| Tracking and one record per hazard | Working |
| Priority scoring | Working |
| Photo evidence and annotated video | Working |
| Web dashboard | Working prototype |
| Relative depth | Experimental |
| GPS location from flight logs | In development |
| Ground area in square metres | In development |
| City work-order management | Prototype |
| Live drone feed | Planned |

Accuracy figures are being re-measured and will be published once verified.

## Principles

- **Severity is not AI confidence.** Being very sure that something is a small crack does not make it urgent.
- **No invented numbers.** Our goal is that a value that cannot be measured is shown as unknown. Some prototype screens do not meet this yet.
- **Depth is relative.** One camera cannot give true depth, so we do not claim centimetres or volume.
- **People decide.** Safety-critical repairs need human verification.

## Built with

| Area | Technology |
|---|---|
| Detection | YOLOv8 (Ultralytics) |
| Tracking | ByteTrack |
| Depth | Depth Anything V2 |
| Backend | Python, PyTorch, FastAPI, OpenCV |
| Dashboard | React, Leaflet, Chart.js |

## Known limits

- Results change with the city, camera, flight height, light and weather.
- Training data is uneven, so some hazard types are weaker than others.
- The priority score is a reasoned method. It has not been checked against real city repair records.

## Roadmap

1. Make the processing pipeline more reliable
2. Add real GPS from flight logs and measured ground area
3. Retrain the weaker hazard types
4. Run a pilot in one ward of Vadodara
5. Expand to more cities

## Team

**Drone404**, GSFC University, Vadodara

- **Krishay Shah**, B.Tech Computer Science & Engineering
- **Tatva Shah**, B.Tech Computer Science & Engineering

For collaboration, pilots or academic interest, please open an issue.

## Rights and credits

**© 2026 Krishay Shah and Tatva Shah. All rights reserved.**

The text and images in this repository may not be reused, redistributed or presented as your own work without written permission.

Third-party software and datasets remain under their own licences. Ultralytics YOLOv8 is available under AGPL-3.0 or a commercial licence.
