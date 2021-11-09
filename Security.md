# Electron Security Best Practices

Electrux follows the ["Security, Native Capabilities, and Your Responsibility" checklist](https://www.electronjs.org/docs/latest/tutorial/security) provided by Electron. Further information on some of the things in the checklist and how it applies to Electrux is included below.

## Context Isolation

Electrux follows the context isolation features for Electron to ensure that security best practices are being followed. What this means is each part of Electron only performs client-side or server-side operations:

| Module | Server-Side | Client-side |
|-|-|-|
| Main | ✔ | ❌ |
| Preload | ✔ | ✔ |
| Renderer | ❌ | ✔ |

It's recommended that developers enable context isolation for browser window's and don't do things such as exposing the ``ipcRenderer.send`` method to the renderer. Please see the [Electron documentation on Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation) for more information.

## Updates

One of Electron's security recommendations is using the latest version. Since Electrux is a boilerplate, the version of Electron used when a new project is started will eventually become outdated. Therefore, it's your responsibility to ensure Electron (and any other packages) are kept up to date.

# Reporting Vulnerabilties

See the [Electrux Security Policy](https://github.com/little-apps/Electrux/security/policy) for information on reporting vulnerabilities.