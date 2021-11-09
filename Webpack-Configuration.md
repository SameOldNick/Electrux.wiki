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