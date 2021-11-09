# package.json

```javascript
{
  "config": {
    "electrux": {
      /*
       * Contains all the configuration options for Electrux.
       */
      "modes": {
        /*
         * The configuration options for the different modes (``dev``, ``prod``, and ``watch``).
         */
        "dev": {
          /*
           * The path to the entry JavaScript code (relative to the Electrux project folder)
           * for when Electron is started in development mode.
           * This can be overridden with the ``--entry`` command line option.
           */
          "entry": "build/dev/main.js",
          /*
           * The path to the folder (relative to the Electrux project folder) of where to store
           * the generated JavaScript code for development mode.
           */
          "outDir": "./build/dev"
        },

        "prod": {
          /*
           * The path to the entry JavaScript code (relative to the Electrux project folder)
           * for when Electron is started in production mode.
           * This can be overridden with the ``--entry`` command line flag.
           */
          "entry": "build/prod/main.js",
          /*
           * The path to the folder (relative to the Electrux project folder) of where to store
           * the generated JavaScript code for production mode.
           */
          "outDir": "./build/prod"
        },
        "watch": {
          /*
           * Configuration options for the Webpack Dev Server.
           * See https://webpack.js.org/configuration/dev-server/ for a list of available options.
           */
          "webpackConfig": {
            "host": "127.0.0.1",
            "https": false,
            "port": 8888
          },
          /*
           * The URL of the Webpack Dev Server.
           * If the ``--watch`` command line flag is set, this URL will be used instead of the
           * ``modules.renderer.outDir`` and ``modules.renderer.htmlOutput`` settings.
           */
          "baseUrl": "http://127.0.0.1:8888"
        }
      },
      "modules": {
        "main": {
          /*
           * The path to the Webpack configuration file (relative to the root of the project folder) for the main process.
           * Configuration options in the file are merged with the base Webpack configuration for the main process.
           */
          "webpackPath": "./webpack.main.config.ts",
          /* 
           * The path to the entry TypeScript file (relative to the root of the project folder).
           * There can only be one entry point for the main process.
           */
          "entry": "./src/main/index.ts",
          /*
           * The directory to store the generated JavaScript file(s) for the main process.
           * This is relative to the ``outDir`` for the current mode (either development or production).
           */
          "outDir": "./",
          /*
           * Path to the ``tsconfig.json`` file to use for the main TypeScript files.
           * This is used as the ``configFile`` for the [Webpack ts-loader Module](https://github.com/TypeStrong/ts-loader) and the [TSConfig Paths Webpack Plugin](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin).
           */
          "tsConfigPath": "./src/main/tsconfig.json"
        },
        "preload": {
          /*
           * The path to the Webpack configuration file (relative to the root of the project folder) for the preload scripts.
           * Configuration options in the file are merged with the base Webpack configuration for the preload module.
           */
          "webpackPath": "./webpack.preload.config.ts",
          /*
           * Path to the entry point(s) (relative to the root of the project folder) for the preload script(s).
           * This can be a single string or an object for multiple preload scripts.
           */
          "entry": {
            "main": "./src/preload/main.ts"
          },
          /*
           * The directory to store the generated JavaScript file(s) for the preload scripts.
           * This is relative to the ``outDir`` for the current mode (either development or production).
           */
          "outDir": "./preloads",
          /*
           * Path to the ``tsconfig.json`` file (relative to the root of the project folder) to use for the preload TypeScript files.
           * This is used as the ``configFile`` for the [Webpack ts-loader Module](https://github.com/TypeStrong/ts-loader) and the [TSConfig Paths Webpack Plugin](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin).
           */
          "tsConfigPath": "./src/preload/tsconfig.json"
        },
        "renderer": {
          /*
           * The path to the Webpack configuration file (relative to the root of the project folder) for the renderer process.
           * Configuration options in the file are merged with the base Webpack configuration for the renderer process.
           */
          "webpackPath": "./webpack.renderer.config.ts",
          /* 
           * The path to the entry TypeScript file (relative to the root of the project folder).
           * There can only be one entry point for the main process.
           */
          "entry": "./src/renderer/index.tsx",
          /*
           * The directory to store the generated JavaScript file(s) for the renderer process.
           * This is relative to the ``outDir`` for the current mode (either development or production).
           */
          "outDir": "./renderer",
          /*
           * Path to the ``tsconfig.json`` file (relative to the root of the project folder) to use for the renderer TypeScript files.
           * This is used as the ``configFile`` for the [Webpack ts-loader Module](https://github.com/TypeStrong/ts-loader) and the [TSConfig Paths Webpack Plugin](https://www.npmjs.com/package/tsconfig-paths-webpack-plugin).
           */
          "tsConfigPath": "./src/renderer/tsconfig.json",
          /*
           * Configuration options for generating the HTML file to use with the ``BrowserWindow`` object.
           */
          "html": {
            /*
             * Path (relative to the project folder) of the HTML template file.
             * This template is used by the Html Webpack Plugin to generate the HTML file (specified by the output key).
             */
            "template": "./src/renderer/index.html",
            /*
             * The path of the file (relative to the renderer 'outDir' option) that will contain the generated HTML file.
             */
            "output": "index.html",
            /*
             * Any additional configuration options to use with the HTML Webpack Plugin (in development mode).
             * See https://github.com/jantimon/html-webpack-plugin#options for a list of available options.
             */
            "dev": {

            },
            /*
             * Any additional configuration options to use with the HTML Webpack Plugin (in production mode).
             * See https://github.com/jantimon/html-webpack-plugin#options for a list of available options.
             */
            "prod": {

            }
          }
        }
      }
    }
  }
}
```

# Webpack Configuration

Configuration options set in the Webpack file (located at the ``webpackPath`` for the module in the ``package.json``) are merged with each of the following configurations.

## Main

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
| ``ELECTRUX_ENV`` | The environment the TypeScript files were compiled under (either ``development`` or ``production``). |
| ``ELECTRUX_DEV_URL`` | Either the Webpack Dev Server URL or the relative path to the renderer development JavaScript file. This URL is intended to be loaded by an Electron ``BrowserWindow`` object when in development mode. |
| ``ELECTRUX_PROD_URL`` | The relative path to the renderer production JavaScript file. This URL is intended to be loaded by an Electron ``BrowserWindow`` object when in production mode. |
| ``ELECTRUX_PRELOAD*`` | The path to the preload JavaScript files (relative to the ``modules.preload.outDir`` value in the package.json file) for each Electron ``BrowserWindow`` object. If a string is set as the ``modules.preload.entry`` option in package.json, only the ``ELECTRUX_PRELOAD`` constant is generated. Otherwise, ELECTRUX_PRELOAD_XYZ (where XYZ is the entry name in upper-case) constant(s) are defined. |

## Preload

```javascript
{
  mode: /* Set to 'development' if in development environment, otherwise, it's set to 'production'. */,
  devtool: /* Set to 'eval-source-map' if in development environment, otherwise, it's set to 'source-map'. */,
  entry: /* Resolved absolute path to the entry TypeScript file(s) set in the package.json file. */,
  output: {
    path: /* The absolute path to the folder that will contain the compiled preload JavaScript files.
             This should be set using the 'config.electrux.modules.preload.outDir' option in the package.json file. */,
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
| ``ELECTRUX_ENV`` | The environment the TypeScript files were compiled under (either ``development`` or ``production``) |

## Renderer

```javascript
{
  mode: /* Set to 'development' if in development environment, otherwise, it's set to 'production'. */,
  devtool: /* Set to 'eval-source-map' if in development environment, otherwise, it's set to 'source-map'. */,
  entry: {
    renderer: /* Resolved absolute path to the entry TypeScript file set in the package.json file. */,
  },
  output: {
    path: /* The absolute path to the folder that will contain the compiled renderer JavaScript files.
             This should be set using the 'config.electrux.modules.renderer.outDir' option in the package.json file. */,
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
    new HtmlWebpackPlugin({
      filename: /* Absolute path to the generated HTML file.
                   Set using the 'config.electrux.modules.renderer.htmlOutput' option in the package.json file. */,
      template: /* Absolute path to the HTML template file.
                   Set using the 'config.electrux.modules.renderer.htmlTemplate' option in the package.json file. */
    })
  ]
}
```