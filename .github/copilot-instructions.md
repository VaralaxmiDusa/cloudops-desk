# CloudOps Desk

## Project shape

This repository is split into two independent npm packages:

- `client/`: Vite application in vanilla JavaScript.
- `server/`: Express/Mongoose dependency scaffold with no application source files yet.

There is no root `package.json`, workspace configuration, shared build script, or Docker setup. Run and install commands separately from each package directory.

## Build and run commands

The client uses npm and has an npm lockfile. Run commands from `client/`:

```powershell
cd client
npm install
npm run dev
npm run build
npm run preview
```

- `npm run dev` starts the Vite development server with hot module replacement.
- `npm run build` produces `dist/` and is the current client verification command.
- `npm run preview` serves the production build locally.
- `npm run preview -- --port 4173` selects a specific preview port.
- There is no client test runner or lint script in `package.json`.

The server package is installed from `server/`:

```powershell
cd server
npm install
```

Do not assume a server start command: `server/package.json` has no `start` or `dev` script, and `server/` contains no `index.js` or application source despite the package's dependencies. The placeholder `npm test` is not a usable test command; it intentionally exits with an error.

There is currently no single-test command or lint command. Add and configure a test runner or lint tool before documenting package-level test/lint commands.

## Architecture

### Client entry point

`client/index.html` provides the `#app` mount element and loads `/src/main.js` as an ES module.

`client/src/main.js` is the application entry point:

- Imports global CSS and static assets.
- Writes the initial UI directly into `#app`.
- Imports `setupCounter` from `counter.js`.
- Uses browser DOM APIs rather than a component framework.

`client/src/counter.js` is a small DOM controller that owns the counter state and attaches the click listener.

The project is currently a Vite starter-shaped implementation, not React application code. React itself is not declared in `client/package.json`; only the DOM-based code in `src/main.js` and `src/counter.js` should be treated as authoritative.

`client/src/style.css` defines both custom properties and component/page styles. It uses modern nested CSS syntax supported by Vite. `client/public/` contains static files referenced by absolute paths.

### Server dependency scaffold

`server/package.json` declares Express 5, Mongoose 9, CORS, Morgan, dotenv, JWT, bcrypt, and express-validator, but none of those libraries are wired into source code because the server implementation is absent.

When server code is added, preserve separate package management and package-lock files; the client and server are not in a single npm workspace.

## Repository conventions

- Use ES modules (`import`/`export`) in client source; `client/package.json` declares `"type": "module"`.
- Keep browser entry logic in `client/src/main.js` and focused DOM behavior in modules such as `client/src/counter.js`.
- Reference client static assets imported from JavaScript via ES module imports. Files in `client/public/` are served from the site root, not through `src/assets/`.
- Use `npm install` in the relevant package directory, rather than installing dependencies at the repository root.
- Do not add a root package script or attempt to run server/client code from the wrong package directory until a workspace or orchestration file exists.
