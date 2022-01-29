# Writing Windows

To create a new Electron window: 

  1. Create a file in the ``src\main\windows`` folder called ``XYZWindow.ts`` (where XYZ is the intended name of the window).

  2. In the created file, declare a class that extends the ``BaseWindow`` class (located at ``src\main\windows\BaseWindow.ts``) and:

     a. Set the name of the window by calling the super-constructor.  
     b. Implement the ``browserWindowOptions`` getter method.  
     c. Implement the ``onBrowserWindowCreated`` method.

```typescript
import { BrowserWindow } from "electron";
import buildUrl from "build-url-ts";

import BaseWindow from "./BaseWindow";

/**
 * An example window.
 *
 * @export
 * @class XYZWindow
 * @extends {BaseWindow}
 */
export default class XYZWindow extends BaseWindow {
    /**
     * Creates an instance and sets the name of the window.
     * @memberof XYZWindow
     */
    public constructor() {
        super('xyz');
    }

    /**
     * Returns the options that will be used to create a BrowserWindow object.
     * See https://www.electronjs.org/docs/latest/api/browser-window#new-browserwindowoptions for a list of available options.
     *
     * @readonly
     * @memberof XYZWindow
     */
    public get browserWindowOptions() {
        return {
            height: 600,
            width: 800,
            // Follows the Electron Security Best Practices (https://github.com/little-apps/Electrux/wiki/Security#electron-security-best-practices)
            webPreferences: {
                nodeIntegration: false,
                contextIsolation: true,
                enableRemoteModule: false,
                sandbox: true
            }
        };
    }

    /**
     * Called after the BrowserWindow object is created.
     * Usually used to load the necessary URL (https://www.electronjs.org/docs/latest/api/browser-window#winloadurlurl-options).
     *
     * @param {BrowserWindow} window
     * @memberof XYZWindow
     */
    public onBrowserWindowCreated(window: BrowserWindow) {
        // Opens the ``/xyz`` route in React when displayed.
        const url = buildUrl(this.getBaseUrl(), {
            hash: '/xyz'
        });

        window.loadURL(url);

        if (this.isDev()) {
            // Open the DevTools.
            window.webContents.openDevTools();
        }
    }
}
```

  3. Add the class to the exports in the file located at ``src\main\windows\index.ts``. This is needed in order for the class to be recognized by Electrux.

```typescript
import XYZWindow from '@main/windows/XYZWindow';

export {
    // ...
    XYZWindow
};
```

  4. If this window is intended to opened when Electron is started, set it as the entry in the ``package.json`` configuration file.

```javascript
{
    "config": {
        "electrux": {
            "modules": {
                "main": {
                    "entry": {
                        // ...
                        "window": "xyz"
                    }
                }
            }
        }
    }
}
```

# Preloads

Each window maybe created with one preload script. A preload script is commonly used to indirectly access NodeJS functionality in the main process through IPCs. More information on preload scripts can be found in the [Electron documentation](https://www.electronjs.org/docs/latest/tutorial/quick-start#access-nodejs-from-the-renderer-with-a-preload-script). 

To create a preload script, create new TypeScript file in the ``src/preload`` directory. A preload script will be associated with a window, so the filename will be the same as the window. In this example, the filename will be ``xyz.ts``.

Next, the relative path to the preload script will need to be added to the ``package.json`` configuration file in the ``config.electrux.modules.preload.entry`` key. This is needed in order for the path to the preload script to be defined in the main process.

```javascript
{
    "config": {
        "electrux": {
            "modules": {
                "preload": {
                    "entry": {
                        // ...
                        "xyz": "./src/preload/xyz.ts"
                    }
                }
            }
        }
    }
}
```

The path to the preload script will then be accessible in the main process under the ``ELECTRUX_PRELOADS`` constant variable. The constant is a ``Record<string, string>`` type, where the key is be the same key defined in the ``package.json`` file and value is the relative path to the preload script. This can be used to specify the preload script for a ``BrowserWindow``, as shown below. You will need to use the path module to resolve the absolute path of the preload script.

```typescript
// ...
import path from 'path';

export default class XYZWindow extends BaseWindow {
    // ...
    public get browserWindowOptions() {
        return {
            // ...
            webPreferences: {
                preload: path.resolve(__dirname, ELECTRUX_PRELOADS.xyz)
            }
        };
    }
}
```