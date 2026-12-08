# Fleet Management System

![Fleet Management System](Demo%20Image/feet-manager.png)

An Angular fleet management dashboard for monitoring vehicles, drivers, routes, fuel levels, and fleet status. The current application uses Leaflet and OpenStreetMap to display vehicle locations and RxJS services to manage in-memory fleet data.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Data Model](#data-model)
- [Getting Started](#getting-started)
- [Available Commands](#available-commands)
- [Application Routes](#application-routes)
- [Current Limitations](#current-limitations)
- [License](#license)

## Features

- Fleet overview with vehicle, active, idle, maintenance, and alert metrics
- Interactive OpenStreetMap view with Leaflet vehicle markers
- Vehicle popups showing plate number, driver, speed, and fuel level
- Fleet status cards for drivers, status, speed, and fuel level
- Low-fuel warnings for vehicles below 20% fuel
- Responsive dashboard layout
- Sidebar navigation and an admin-oriented header with search and notifications

## Technology Stack

| Category | Technology |
| --- | --- |
| Framework | Angular 18 standalone components |
| Language | TypeScript 5.5 |
| State and Data Flow | RxJS `BehaviorSubject` and observables |
| Maps | Leaflet 1.9.4 |
| Map Tiles | OpenStreetMap |
| Styling | CSS |
| Package Manager | npm |

## Project Structure

```text
Fleet-Management-System/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── dashboard/
│   │   │   ├── header/
│   │   │   ├── map/
│   │   │   ├── navigation/
│   │   │   └── vehicle-list/
│   │   ├── models/
│   │   │   └── vehicle.model.ts
│   │   └── services/
│   │       └── fleet.service.ts
│   ├── global_styles.css
│   ├── index.html
│   └── main.ts
├── Demo Image/
│   └── feet-manager.png
├── angular.json
├── package.json
└── README.md
```

## Data Model

The application uses a `Vehicle` model containing:

| Field | Type | Description |
| --- | --- | --- |
| `id` | `string` | Unique vehicle identifier |
| `plateNumber` | `string` | Vehicle registration number |
| `driverName` | `string` | Assigned driver |
| `location` | `{ lat, lng }` | Current GPS coordinates |
| `speed` | `number` | Vehicle speed in km/h |
| `fuelLevel` | `number` | Fuel level percentage |
| `status` | `active \| inactive \| maintenance` | Current vehicle status |
| `lastMaintenance` | `Date` | Last maintenance date |

Fleet data is currently provided by `FleetService` and stored in a RxJS `BehaviorSubject`. Use `getVehicles()` to subscribe to vehicle updates and `updateVehicleLocation()` to update a vehicle location in memory.

## Getting Started

### Prerequisites

- Node.js
- npm
- Angular CLI

### Installation

```bash
npm install
```

### Run Locally

```bash
npm start
```

Open `http://localhost:4200/` in a browser.

### Production Build

```bash
npm run build
```

The generated application is written to `dist/demo/`.

## Available Commands

| Command | Description |
| --- | --- |
| `npm start` | Starts the Angular development server |
| `npm run build` | Builds the application for production |
| `npm run ng -- <command>` | Runs an Angular CLI command |

## Application Routes

The current version boots the dashboard component directly and does not define Angular router routes. Sidebar items are currently presented as dashboard navigation, but additional views have not been implemented.

## Current Limitations

- Vehicle data is mocked and stored only in memory
- Fleet metrics contain static values
- Search, notifications, and profile controls are visual placeholders
- Sidebar links do not navigate to separate pages
- Location updates require application-level calls and no backend or IoT data source is connected
- Data resets whenever the application reloads

## License

This project is released under the license provided in [LICENSE](LICENSE).
