# CRA Compliance Calendar

## Overview
A single-page static HTML application for tracking CRA (Clean Air Act / regulatory) compliance deadlines, permits, and actions for industrial sites. Built as a self-contained HTML file with embedded JavaScript and CSS.

## Project Structure
- `CRA_Compliance_Calendar.html` — Original source HTML file (1719 lines, self-contained app)
- `index.html` — Copy of the above, served as the default page by the web server
- `icp-compliance-calendar.zip` — Archive of original project assets

## Running the App
The app is served by Python's built-in HTTP server on port 5000:
```
python3 -m http.server 5000 --bind 0.0.0.0
```

## Deployment
Configured as a static site deployment with the root directory (`.`) as the public directory.

## Features
- Compliance Calendar with month/lifecycle/list views
- Weather widget for site location (Crane, TX)
- Overdue/upcoming action tracking
- Air, Mining, Radiation, Water, SPCC, DSL, Policy, Lease permit categories
- Site-specific compliance management for Covia Energy LLC
