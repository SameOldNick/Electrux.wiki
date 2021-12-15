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
          
          "entry": {
            /* 
             * The path to the entry TypeScript file (relative to the root of the project folder) that will run in the Electron main process.
             * There can only be one entry point for the main process.
             */
            "electron": "./src/main/index.ts",

             /*
              * The name of the window to show when Electron is started.
              * Can be left out if there's no window to show automatically.
              */
            "window": "main"
          },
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

