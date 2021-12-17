An IPC (short for Inter-Process Communication) allows for communication between processes. In Electron, it is used to send data between the main and renderer processes. The Electron website has further information on the IPC mechanism for the [main](https://www.electronjs.org/docs/latest/api/ipc-main) and [renderer](https://www.electronjs.org/docs/latest/api/ipc-renderer) processes.

# Declaring IPC Handlers

The first step to creating an IPC is declaring it in the ``src\constants\ipcs.ts`` file. IPCs can be grouped based on modules or windows. In this example, the IPC listeners are grouped by windows and the IPC listener called "doSomething" will be part of the "xyz" window.

```typescript
const ipcs: TAvailableIpcs = {
    xyz: {
        doSomething: {
            /**
             * Each IPC handler can be attached using either the "main" (ipcMain) or "renderer" (ipcRenderer) IPC module.
             * No matter which one, the IPC call will always be attached in the main process.
             */
            process: 'main',
            /**
             * You can set how many times the IPC handler will be executed (either "once" or "multiple").
             * If not specified, the default is "multiple".
             */
            times: 'multiple'
        }
    }
};

export default ipcs;
```

# Exposing IPCs

After the IPC handler is declared, it will need to be exposed to the renderer process. Traditionally this more complicated to do, but now with Electrux, it's done by calling the provided ``createExposures`` function in the preload script.

The following exposes all IPC handlers for the "xyz" window to the renderer process. This will allow for the above IPC handler to be called from the renderer with ``window.electron.xyz.doSomething()``.

```typescript
import { createExposures } from '@ipc/preload';
import { contextBridge } from 'electron';
import ipcs from '@constants/ipcs';

// ...

contextBridge.exposeInMainWorld('electron', createExposures(ipcs, 'xyz');
```

Multiple window/module IPC handlers can also be exposed to the renderer process:

```typescript
contextBridge.exposeInMainWorld('electron', createExposures(ipcs, 'xyz', 'main');
```

In the above, the API key is "electron" which means the generated exposures are accessible from ``window.electron`` variable in the renderer process. If you intend to use another API key, make sure the key in the ``Window`` interface is updated as explained in Performing IPC Calls below.

# Attaching to IPC Handlers

Attaching to an IPC call is done using the provided ``attach`` Electrux function. It takes in the IPC handler key (in dot case) and a callback. The callback accepts the same arguments as the ``listener`` parameter for [ipcMain.on](https://www.electronjs.org/docs/latest/api/ipc-main#ipcmainonchannel-listener) and [ipcRenderer.on](https://www.electronjs.org/docs/latest/api/ipc-renderer#ipcrendereronchannel-listener), with the only difference being the ``event`` can be either a [``IpcMainEvent``](https://www.electronjs.org/docs/latest/api/ipc-main#ipcmainevent-object) or [``IpcRendererEvent``](https://www.electronjs.org/docs/latest/api/structures/ipc-renderer-event) (depending on if the handler was attached to the main or renderer process).

The following attaches a method to the ``xyz.doSomething`` IPC listener, which displays a message when called.

```typescript
import { dialog } from "electron";
import { attach } from '@ipc/main';
// ...

export default class XYZWindow extends BaseWindow {
    public constructor() {
        super('xyz');

        attach('xyz.doSomething', this.displayMessage.bind(this));
    }

    // ...

    public displayMessage(event?: IpcMainEvent | IpcRendererEvent, ...args: any[]) {
        const [message] = args;
        dialog.showMessageBox({ message });
    }
}
```

# Performing IPC Calls

Since Electrux is built in TypeScript, the IPC call will need to be defined in the renderer before we can call it in the renderer. To do this, add the exposure to the ``IElectronAPI`` interface in the ``src\renderer\typings\electronapi.d.ts`` file. If the IPC listener is expecting any arguments, those will need to be declared as well.

The following declares the typings for the ``window.electron.xyz.doSomething`` IPC exposure.

```typescript
export interface IElectronAPI {
    // ...
    xyz: {
        // Since a message is expected in main, it is defined as an argument.
        doSomething: (message: string) => void;
    };
}

declare global {
    interface Window {
        // The key will need to be changed if another API key besides "electron" is used by contextBridge.exposeInMainWorld().
        electron: IElectronAPI;
    }
}
```

This will allow the IPC exposure to be fired anywhere in the TypeScript code for the renderer.

A message can be displayed by performing a method call (like the one below) somewhere in your React components:

```typescript
window.electron.xyz.doSomething('Hello 👋');
```