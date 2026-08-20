### Configure a development environment for the first time

1. Install pnpm

   pnpm is used as the package manager. It is a drop-in replacement for 'npm'.

   [pnpm website](https://pnpm.io/installation)

   ```bash
   # For Windows from the powershell
   iwr https://get.pnpm.io/install.ps1 -useb | iex
   ```

1. Install winget (windows only)

   winget is the Microsoft CLI installer

   [winget website](https://learn.microsoft.com/en-us/windows/package-manager/winget/)

   ```bash
   # For Windows from the powershell
   Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe
   ```

1. Install nodejs

   ```bash
   winget install OpenJS.NodeJS
   ```

1. Install git

   This is a third party product, not from the Github website

   [git app website](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

   ```bash
   # For Windows from the powershell
   winget install --id Git.Git -e --source winget
   ```

   ```bash
   # For Linux Ubuntu cli
   sudo apt install git
   ```

4. Clone repository

   ```bash
   # For Windows, Linux or MacOS
   git clone https://github.com/barcradio/ultra-tracker
   ```

5. Change dir to the new folder (ultra-tracker) that was created in the previous
   step

   ```bash
   # For Windows, Linux or MacOS
   cd ultra-tracker
   ```

6. Install any missing project dependencies

   ```bash
   # For Windows, Linux or MacOS
   pnpm install
   ```

7. Rebuild imported packages

   ```bash
   # For Windows, Linux or MacOS
   pnpm rebuild
   ```

8. To run a development version of the ultra-tracker app. (This is also called
   compiling, this is not a build, see Build below)

   ```bash
   # For Windows, Linux or MacOS
   pnpm dev
   ```

9. To retrieve the latest changes to your ultra-tracker repository's cloned
   (remote) version. (Your database and config files will not be changed)

   ```bash
   # For Windows, Linux or MacOS
   # git pull
   # Repeat steps 6 through 7 before running before continuing or performing builds (below)
   ```

10. To assist in editing code, logic, or UI, the repository folder can easily be
    opened with VSCode and the recommended extensions will be installed.

    The VSCode launch settings are configured in the repository to run the app.
    It runs with a debugger attached by default, but can also be run without,
    using the launch controls.

    [VSCode website](https://code.visualstudio.com/)

### Updating the development environment after long break (Hydration)
Let's be real, if you're working on this project then you're doing it in your spare time.  Since we typically spool up a new round of development on an annual basis, your local development environment can get stale.  A stale environment can become a problem with npm and package dependency chains and Electron brings with it some deep dependency chains.  "Hydrating" the project is the act of bringing it back in sync with currently available packages.

#### New complications in 2026
One complication for the 2026 year is the Shai Hulud supply chain attacks on npm.  Securely and carefully updating the development environment is crucial  as any infected package will immediately and deeply compromise the environment upon the install script running.  In theory, every affected package no longer exists on npm.  That's the idea.  However, there are techniques to securely working through the update process.


#### This is a condensed sequence of commands to securely hydrate the project for the 2026 development cycle.

1. Reconcile Configuration and Security Overrides
Manually update your package.json to include the verified, alphabetized overrides block (locking down vite to ^7.3.6 and @babel/core to ^7.26.2), then pull down the production dependencies securely:
   ```bash
   # Hydrate and map the production dependency tree using the updated overrides
   pnpm install
   ```

2. Remediate the Outdated Browser Database
Update the target browser definitions snapshot natively to ensure your CSS/JS compiler polyfills match modern standards:
   ```bash
   # Re-align and update the caniuse-lite database definitions
   npx update-browserslist-db@latest
   ```

3. Manually Extract the Local Platform Binary
Because global installation hooks were bypassed to isolate supply-chain risks, trigger the native extraction script to silently unpack electron.exe into your workspace folder:


   ```bash
   # Unpack the verified local Electron application binary
   node .\node_modules\electron\install.js
   ```

4. Recompile the Native SQLite Driver
Target your specific database module and re-compile it to ensure its internal C++ bindings match Electron v43's custom internal V8 engine (ABI 148):
   ```bash
      # Recompile better-sqlite3 for the internal Electron runtime environment
      pnpm dlx @electron/rebuild --only better-sqlite3
   ```

5. Validate and Launch the Application Frame
With your build frameworks aligned, your security gate verified, and your native modules successfully compiled, launch the production preview server: [1] 
   ```bash
       # Start your ultra-tracker application workspace
       pnpm start
    ````



[1] [[https://www.linkedin.com](https://www.linkedin.com/pulse/owasp-top-10-its-implementation-aws-complete-security-manish-kumar-z31hf)](https://www.linkedin.com/pulse/owasp-top-10-its-implementation-aws-complete-security-manish-kumar-z31hf)

### Recommended VSCode IDE Setup

[VSCode](https://code.visualstudio.com/) +
[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) +
[Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) +
[Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

### Project structure

In Electron, the app structure is emulated in the src directory. Content in
`/main` is the backend, content in `/preload` is a small amount of middleware,
and content in `/renderer` is the client frontend.

Consider carefully where the implementation should be located. The
implementation on the frontend client that should be at the backend server and
can cause synchronization issues and refactoring in the future.

The `/shared` directory holds common types and global data. This is not an
alternative for passing data via IPC.

```text
├───api                             // future server-api
├───main            // backend
│   ├───database                    // only db access
│   ├───ipc                         // ipc to frontend
│   └───lib
├───preload         // middleware
├───renderer        // frontend
│   └───src
│       ├───assets
│       ├───components
│       ├───features
│       │   ├───Footer
│       │   ├───Header
│       │   ├───SettingsHub
│       │   └───Toasts
│       ├───hooks
│       ├───lib
│       └───routes
└───shared                           // common data/types
```

### Build

To build a complete installer for a given environment, use these commands.

```bash
  # For windows
  pnpm build:win

  # For macOS
  pnpm build:mac

  # For Linux
  pnpm build:linux
```

### Install

Run the single file executable to install.

```bash
# For Windows UI
Double-click the new file created in the previous step
```

### Releasing

To create a new release on GitHub:

1. Update the version in the `package.json` file
2. Commit the version bump with message e.g.
   `chore(release): bump version to 1.0.0`
3. Create a new Git tag with the format `vx.x.x` This will be applied to the
   last commit.

    ```bash
    git tag v1.0.0
    ```

4. Push the commit and tag to GitHub

    ```bash
    git push v1.0.0
    ```

5. The release workflow will fire automatically and create a new release draft
   on GitHub.
6. After the workflow successfully finishes, edit the release draft, add release
   notes, and publish the release.

### Linting

Linting is the process of running a program that will analyze code for potential
errors. The term was derived from the name of the undesirable bits of fiber and
fluff.

```bash
# View lint errors
pnpm lint
```

```bash
# View lint errors and automatically fix when possible
pnpm lint:fix
```

## Troubleshooting

### Issues with better-sqlite-3 functions after the restructure of folders

If the folder structure changes, better-sqlite3 likes to have things rebuilt.

1. Ensure that all code compilation errors are resolved.
2. Run `pnpm rebuild` before compiling or building

### pnpm commands results in `RequestError: getaddrinfo ENOENT cdn.npmmirror.com`

Ensure that your network allows the listed domain.

### Python Errors when running pnpm commands

`gyp ERR! find Python Python is not set from command line or npm configuration
│ gyp ERR! find Python Python is not set from environment variable PYTHON`

Ensure that the latest version of Python is installed and the python command can run from the command line.

### gyp error about Visual Studio
  ```bash
  │ gyp ERR! find VS **************************************************************
  │ gyp ERR! find VS You need to install the latest version of Visual Studio
│ gyp ERR! find VS including the "Desktop development with C++" workload.
│ gyp ERR! find VS For more information consult the documentation at:
│ gyp ERR! find VS https://github.com/nodejs/node-gyp#on-windows
│ gyp ERR! find VS **************************************************************
```

The fix is is to as the message states.  Install Visual Studio Community 2022 or later and the workload specified.  Workloads are the different development tools focused around a specific type of development.  These are selectable in the Visual Studio Installer after main install.  Alternatively, installing this via package managers like Winget is also easy, two examples below.

Winget command for installing the components listed in the error above.
```bash
winget install Microsoft.VisualStudio.2022.Community --silent --override "--wait --quiet --add ProductLang En-us --add Microsoft.VisualStudio.Workload.NativeDesktop --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```
[Chocolatey](https://chocolatey.org/) is my preference as it is a bit more streamlined, but same idea.
The following commands will install everything needed for C#/.NET and C++ development.  All free tools.
``` bash
choco install visualstudio2022community -y
choco install visualstudio2022-workload-manageddesktop --params "--includeOptional" -y
choco install visualstudio2022-workload-manageddesktopbuildtools --params "--includeOptional" -y
choco install visualstudio2022-workload-nativedesktop --params "--includeOptional" -y
choco install visualstudio2022-workload-vctools--params "--includeOptional" -y
```