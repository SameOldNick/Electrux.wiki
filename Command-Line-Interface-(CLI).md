# Commands

```bash
# Compile all modules for development mode.
npm run compile:dev

# Compile all modules for production mode.
npm run compile:prod

# Start Electron using last compilation for development mode.
npm run start:dev

# Start Electron using last compilation for production mode.
npm run start:prod

# Start Electron and automatically reload the page when the renderer code is modified.
npm run watch

# Build Electrux for distribution.
npm run build
```

## Compile to JavaScript code

```bash
npm run compile [module]
```

``[module]``: The module to compile.

| Choice   | Description                         |
| -------- | ----------------------------------- |
| main     | The code for the main process.      |
| preload  | The code for the preload scripts.   |
| renderer | The code for the renderer process.  |
| all      | All of the above modules. (Default) |

### Options

| Option      | Description                                                                             | Type        | Default Value |
|-------------|-----------------------------------------------------------------------------------------|-------------|---------------|
| ``--watch`` | Spins up a Web Dev Server (using the package.json configuration) for the renderer code. | ``boolean`` | ``false``     |

## Start Electron

```bash
npm run start
```
### Options

| Option      | Description | Type | Default Value |
|-------------|-----------------------------------------------------------------|-------------|-----------|
| ``--watch`` | Connects to the Webpack Dev Server to get the renderer content. | ``boolean`` | ``false`` |
| ``--entry`` | Specifies the path to entry JavaScript file for Electron.       | ``string``  | ``config.electrux.modes.*.entry`` value (depending on environment) in ``package.json`` |