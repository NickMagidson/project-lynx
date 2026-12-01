<div align="center">
  <a href="https://github.com/NickMagidson/satellite-server">
    <img src="./brand-kit/lynx-logo-clear.png" alt="Lynx logo" width="80" height="80">
  </a>

  <h1>Lynx</h1>
  <p>Explore satellites in real time on an interactive globe.</p>

  <a href="./docs/README.md">Documentation</a> ·
  <a href="https://github.com/NickMagidson/satellite-server/issues">Issues and ideas</a>
</div>

## About

Lynx combines a searchable satellite catalog with a Cesium globe. Its Express API ingests orbital data in OMM format and calculates positions with SGP4; the React frontend lets you explore and filter satellites.

**Built with:** TanStack Start, React, Cesium, Express, Prisma, and PostgreSQL.

## Getting started

Install Node.js and npm, then run:

```sh
git clone https://github.com/NickMagidson/satellite-server.git
cd satellite-server
npm install
npm run dev
```

Open [localhost:5173](http://localhost:5173). The API runs at [localhost:3000](http://localhost:3000) and loads a sample satellite catalog by default.

For the full Docker development stack, run `make dev`. See the [project documentation](./docs/README.md) for architecture and workflow details.

## Contributing

Found a bug or have an idea? [Open an issue](https://github.com/NickMagidson/satellite-server/issues/new). Pull requests are welcome; check the [repository workflow](./docs/WORKFLOW.md) before contributing.
