# package.json

```json
{
    "config": {
        "electrux": {
            "modes": {
                "dev": {
                    "entry": "build/dev/main.js",
                    "outDir": "./build/dev"
                },

                "prod": {
                    "entry": "build/prod/main.js",
                    "outDir": "./build/prod"
                },
                "watch": {
                    "webpackConfig": {
                        "host": "127.0.0.1",
                        "https": false,
                        "port": 8888
                    },
                    "baseUrl": "http://127.0.0.1:8888"
                }
            },
            "modules": {
                "main": {
                    "webpackPath": "./webpack.main.config.ts",
                    "entry": "./src/main/index.ts",
                    "outDir": "./",
                    "tsConfigPath": "./src/main/tsconfig.json"
                },
                "preload": {
                    "webpackPath": "./webpack.preload.config.ts",
                    "entry": {
                        "main": "./src/preload/main.ts"
                    },
                    "outDir": "./preloads",
                    "tsConfigPath": "./src/preload/tsconfig.json"
                },
                "renderer": {
                    "webpackPath": "./webpack.renderer.config.ts",
                    "entry": "./src/renderer/index.tsx",
                    "htmlTemplate": "./src/renderer/index.html",
                    "htmlOutput": "index.html",
                    "outDir": "./renderer",
                    "tsConfigPath": "./src/renderer/tsconfig.json"
                }
            }
        }
    }
}
```

## electrux

Contains all the configuration options for Electrux.

### modes

The configuration options for the different modes (``dev``, ``prod``, and ``watch``).

#### dev

The configuration options for the development mode.

| Key | Type | Description |
|-|-|-|
| ``entry`` | string | The path to the entry JavaScript code (relative to the Electrux project folder) for when Electron is started in development mode. This can be overridden with the ``--entry`` command line option.  |
| ``outDir`` | string | The path to the folder (relative to the Electrux project folder) of where to store the generated JavaScript code for development mode. |

#### prod

| Key | Type | Description |
|-|-|-|
| ``entry`` | string | The path to the entry JavaScript code (relative to the Electrux project folder) for when Electron is started in production mode. This can be overridden with the ``--entry`` command line flag.  |
| ``outDir`` | string | The path to the folder (relative to the Electrux project folder) of where to store the generated JavaScript code for production mode. |

#### watch

| Key | Type | Description |
|-|-|-|
| ``webpackConfig`` | object | Configuration options for the Webpack Dev Server. See the [Webpack DevServer documentation](https://webpack.js.org/configuration/dev-server/) for a list of available options. |
| ``baseUrl`` | string | The URL of the Webpack Dev Server. If the ``--watch`` command line flag is set, this URL will be used instead of the ``modules.renderer.outDir`` and ``modules.renderer.htmlOutput`` settings. |