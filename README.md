# DFIR Timeline Reconstructor

An interactive, browser-based training sandbox for Digital Forensics and Incident
Response (DFIR) students. Reconstruct the timeline of a simulated cyberattack by
dragging scattered forensic evidence onto a chronological timeline, tagging each
event with the correct MITRE ATT&CK technique, and drawing attack-flow connections
between related events.

## Features

- Drag-and-drop evidence placement (via `@dnd-kit`)
- Zoomable, scrollable horizontal timeline with animated nodes
- MITRE ATT&CK technique tagging per event
- Click-to-link connection drawing with typed relationships (Cause, Dependency,
  Attack Flow, Evidence Correlation)
- Weighted scoring engine (order, tagging, connections, time accuracy)
- Three built-in scenarios: phishing-to-RAT, domain-wide ransomware, insider theft
- Fully local: all data ships as static JSON, no backend or vendor API required
- Dark-mode cybersecurity dashboard UI, responsive down to mobile
- Keyboard-navigable drag-and-drop, ARIA labels, visible focus states

## Getting Started

```bash
npm install
npm run dev
```

Then open the printed local URL (typically `http://localhost:5173`).

To build for production:

```bash
npm run build
npm run preview
```

## Project Structure

```
src/
  components/   Reusable UI building blocks (cards, timeline, modals, panels)
  pages/        Route-level views (Home, Dashboard, IncidentLab, Results, Help, About)
  context/      TimelineContext — global state via Context API
  services/     Fetch-based data loading for scenario JSON
  utils/        Scoring engine, MITRE data, timeline/drag helpers
  styles/       Hand-written CSS, one file per concern
public/scenarios/  Scenario definitions (evidence, correct order, correct tags/connections)
```

## Adding a New Scenario

1. Create a new JSON file in `public/scenarios/` following the shape of
   `phishing.json` (incidentName, difficulty, evidence[], correctConnections[]).
2. Register it in `SCENARIO_MANIFEST` inside `src/services/scenarioService.js`.

## Notes

- No proprietary vendor APIs are used — everything runs from local JSON.
- Recent activity and leaderboard data persist in the browser via `localStorage`.
- This is a training tool only; all scenario data is fictional.
