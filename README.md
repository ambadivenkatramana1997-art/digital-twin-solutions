# Digital Twin Solutions

**See your facility. Simulate your operations. Improve your business.**

A mobile-first CNC workshop digital-twin showcase and business website. It includes a 2D layout demo and a separate interactive 3D workshop experience, both using illustrative sample data.

## Run locally
Open `index.html` in a modern browser. No build step, API key, backend, or paid service is required.

## Demo capabilities
- Responsive industrial business landing page
- Interactive illustrative CNC workshop floor plan (2D)
- Interactive 3D workshop scene with orbit, zoom, top/isometric views and selectable equipment
- 3D machine/workstation models, sample material-flow path and animated job token
- Selectable machine/workstation details
- Simulated job workflow: load, setup, cutting, inspection, unload
- Play, pause, reset and step controls
- Sample layout observations and indicative KPIs
- Service tiers and founding-customer pricing
- Demo request form with local validation (does not send or store submissions)

## Important limitations
- All workshop geometry, machine data, timings and operational observations are fictional demo data.
- Both 2D and 3D layouts are illustrative stand-ins, not a measured digital twin.
- The 3D page loads Three.js and OrbitControls from jsDelivr; an internet connection is required for the 3D view.
- The job workflow is a deterministic browser simulation, not a live CNC connection.
- No machine control, G-code execution, telemetry, production scheduling, or guaranteed savings.
- Contact form validates input in the browser only; no email is sent and no customer data is transmitted.
- Pricing is indicative and scope-dependent.

## Roadmap
1. Replace sample layout with customer-approved measurements and equipment inventory.
2. Replace the illustrative 3D scene with a scaled, customer-validated model and add downloadable reports.
3. Add validated workflow simulation and scenario comparison.
4. Add secure customer workspace only after requirements and hosting are approved.
5. Consider machine telemetry integrations only with customer authorization and safety review.

## Deployment
This repository contains static files. Hosting is intentionally not configured or published by this project. Review repository visibility and approve a hosting provider before deployment.

## License
All rights reserved unless a license is added by the project owner.
