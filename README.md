# SpaceX Data Tables

React app that shows SpaceX capsules, ships and rockets in tabbed tables with sorting and filtering.

**Demo:** https://clicktabgettable.web.app/

## Features

- Three tabs: Capsules, Ships and Rockets
- Sort and filter by column
- Pagination, with 5 records shown at first

## Tech stack

React (Create React App), Material UI, MUI Data Grid, Axios

## Getting started

You need [Node.js](https://nodejs.org/) with npm or Yarn.

```bash
git clone <repository-url>
cd <repository-folder>
npm install
npm start
```

The app opens at http://localhost:3000.

| Command | What it does |
|---|---|
| `npm start` | Runs the app in development mode |
| `npm test` | Runs the test runner |
| `npm run build` | Creates a production build in `build/` |

## Data source

Data comes from the public SpaceX API, version 3:

- `https://api.spacexdata.com/v3/capsules?id=true`
- `https://api.spacexdata.com/v3/ships?id=true`
- `https://api.spacexdata.com/v3/rockets?id=true`

The tables stay empty if the API is unavailable.

## Project structure

```text
src/Components/
├── ThreeTab.js      # Tab navigation
└── DataTable.js     # Loads and shows the data for each tab
```
