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
import MainWindow from '@main/windows/MainWindow';
import SettingsWindow from '@main/windows/SettingsWindow';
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