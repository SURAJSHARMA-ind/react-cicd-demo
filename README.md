# react-cicd-demo

A minimal React app (Vite) for practising CI/CD pipelines. It contains no pipeline config, so add your own.

## Scripts

| Command           | What it does                        |
| ----------------- | ----------------------------------- |
| `npm run dev`     | Start the dev server                |
| `npm test`        | Run unit tests once (Vitest)        |
| `npm run lint`    | Lint with oxlint                    |
| `npm run build`   | Production build into `dist/`       |
| `npm run preview` | Serve the built `dist/` locally     |

Use `npm ci` for clean, reproducible installs (a `package-lock.json` is committed). Node 20.19+ or 22.12+ is required (Vite 8).

## Windows note

Run commands from a path with an uppercase drive letter (`C:\...`). A lowercase `c:\...` working directory can make Vitest fail with "No test suite found".
