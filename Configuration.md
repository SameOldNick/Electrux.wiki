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

### modules

The configuration options for compiling the code for the main, preload, and renderer side of Electron.

#### main

| Key | Type | Description |
|-|-|-|
| ``webpackPath`` | string | The path to the Webpack configuration file (relative to the root of the project folder) for the main process. Configuration options in the file are merged with the base Webpack configuration for the main process.  |
| ``entry`` | string | The path to the entry TypeScript file (relative to the root of the project folder).  |
| ``outDir`` | string | The directory to store the generated JavaScript file(s). This is relative to the ``outDir`` for the current mode (development or production). |
| ``tsConfigPath`` | string | Path to the ``tsconfig.json`` file to use for the main TypeScript files. This is used as the ``configFile`` for the [Webpack ts-loader Module](https://github.com/TypeStrong/ts-loader) and the [TSConfig Paths Webpack Plugin](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin). |

#### preload

#### renderer

# Webpack Configuration

## Main

Configuration options set in the Webpack file (located at the path set in ``package.json``) are merged with the following configuration:

```javascript
{
  mode: /* Set to 'development' if in development environment, otherwise, it's set to 'production'. */,
  devtool: /* Set to 'eval-source-map' if in development environment, otherwise, it's set to 'source-map'. */,
  entry: {
    main: /* Resolved absolute path to the entry TypeScript file set in the package.json file. */
  },
  output: {
    path: /* The absolute path to the folder that will contain the compiled JavaScript files for the main process.
             This should be set using the 'config.electrux.modules.main.outDir' option in the package.json file. */,
    filename: '[name].js'
  },
  module: {
    rules: [
      {
        test: /\.m?js$/,
        exclude: /(node_modules|bower_components)/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env']
          }
        }
      },
      {
        test: /\.tsx?$/,
        loader: 'ts-loader',
        exclude: /node_modules/,
        options: {
          configFile: /* Path to the tsconfig.json file (as set in the package.json file) */
        }
      }
    ]
  },
  plugins: [
    new webpack.DefinePlugin({
      /* See table below for generated defines. */
    })
  ]
}
```

### Webpack Defines

| Constant | Description |
|-|-|
| ``ELECTRUX_ENV`` | The environment the TypeScript was compiled under (``development`` or ``production``) |
| ``ELECTRUX_DEV_URL`` | Either the Webpack Dev Server URL or the relative path to the renderer development JavaScript file. This URL is intended to be loaded by an Electron ``BrowserWindow`` object when in development mode. |
| ``ELECTRUX_PROD_URL`` | The relative path to the renderer production JavaScript file. This URL is intended to be loaded by an Electron ``BrowserWindow`` object when in production mode. |
| ``ELECTRUX_PRELOAD*`` | The path to the preload JavaScript files (relative to the ``modules.preload.outDir`` value in the package.json file) for each Electron ``BrowserWindow`` object. If a string is set as the ``modules.preload.entry`` option in package.json, only the ``ELECTRUX_PRELOAD`` constant is generated. Otherwise, ELECTRUX_PRELOAD_XYZ (where XYZ is the entry name in upper-case) constant(s) are defined. |

## Preload

## Renderer