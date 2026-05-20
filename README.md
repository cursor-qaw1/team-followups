# Todo Application

A minimal, single-page to-do list built with [React](https://react.dev/) and bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

Add tasks, check them off when complete, and delete them when you no longer need them. All state is stored in memory, so it resets on page reload.

## Features

- Add new tasks via a simple input form
- Toggle tasks between done and not done
- Delete tasks individually
- Accessible labels and keyboard-friendly controls

## Prerequisites

You'll need the following installed on your machine:

- [Node.js](https://nodejs.org/) **18 or newer** (Node 20 LTS recommended)
- [npm](https://www.npmjs.com/) **9 or newer** (bundled with Node.js)

You can verify your versions with:

```bash
node --version
npm --version
```

## Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

   This installs React, React DOM, the testing libraries, and `react-scripts` as declared in `package.json`.

3. **Start the development server**

   ```bash
   npm start
   ```

   The app will open automatically at [http://localhost:3000](http://localhost:3000). Edits to files under `src/` will hot-reload in the browser.

## Available Scripts

In the project directory you can run:

| Command | Description |
| --- | --- |
| `npm start` | Runs the app in development mode at [http://localhost:3000](http://localhost:3000). |
| `npm test` | Launches the test runner in interactive watch mode. |
| `npm run build` | Builds the app for production to the `build/` folder. |
| `npm run eject` | Copies the build configuration into the project. **One-way operation**, use with care. |

### Running tests once (CI mode)

To run the test suite a single time (useful for CI), set the `CI` environment variable:

```bash
CI=true npm test
```

### Production build

```bash
npm run build
```

The optimized, minified output is emitted to the `build/` directory. You can serve it locally with any static file server, for example:

```bash
npx serve -s build
```

## Project Structure

```
.
├── public/            Static assets and the HTML template
├── src/
│   ├── App.js         Main Todo component
│   ├── App.css        Styling for the todo UI
│   ├── App.test.js    Component tests
│   ├── index.js       React entry point
│   ├── index.css      Global styles
│   └── ...
├── package.json       Project metadata, dependencies, and scripts
└── README.md
```

## Troubleshooting

- **Port 3000 already in use:** Either stop the process using the port or start the app on a different port:

  ```bash
  PORT=3001 npm start
  ```

- **Dependency install errors:** Delete `node_modules/` and `package-lock.json`, then reinstall:

  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

- **Stale build / cache issues:** Clear the build output and restart the dev server:

  ```bash
  rm -rf build
  npm start
  ```

## Learn More

- [Create React App documentation](https://create-react-app.dev/docs/getting-started)
- [React documentation](https://react.dev/)
