# The Environment Setup Gauntlet: Solving Node, Java, and Path Conflicts

This chapter of **The Forge** documents the critical setup hurdles and unwritten rules needed to build a **durable,
cross-platform** WebdriverIO automation system.

## 1. The Node.js Version Nightmare

Using the wrong Node.js version is the most common setup failure. Since WebdriverIO versions (and their dependency
packages) have specific Node requirements, maintaining consistency is critical.

### The Solution: Standardizing with NVM

We strongly recommend using a Node Version Manager: **`nvm`** (Mac/Linux) or **`nvm-windows`**.

1. **Install NVM:** Follow the instructions for your operating system.
2. **Standardize the Project:** Add a simple file named **`.nvmrc`** to the root of your project repository (
   `WebdriverIO: The Forge/`).

**Example `.nvmrc` content:**

```text
18.17.1
```

**Usage**: When any team member clones the repo, they run one command to guarantee the correct environment:

```bash
nvm use
```

This ensures all developers and CI/CD environments are running the same engine.

## 2. The Dreaded `JAVA_HOME` Variable

If you plan to run Android native or hybrid mobile tests using Appium, Java is mandatory. Incorrectly setting the
`JAVA_HOME` environment variable leads to frustrating `Appium` startup errors.

### The Solution: Setting the Absolute Path
The `JAVA_HOME` variable must point to the root installation directory of your Java Development Kit (JDK), not the `bin`
folder.

- **Find the JDK Path**:

    - **Windows Example**: `C:\Program Files\Java\jdk-17`

    - **Mac/Linux Example**: `/Library/Java/JavaVirtualMachines/jdk-17.jdk/Contents/Home`

    - **Set the Variable**: Set the `JAVA_HOME` system environment variable to this absolute path.

- **Verification**: You should be able to run this command successfully:

```bash
echo $JAVA_HOME  # Mac/Linux
echo %JAVA_HOME% # Windows Command Prompt
```

## 3. Path Resilience: The `path.resolve` Savior

A project that works on a Mac but fails on Windows (or vice-versa) due to file `path` errors is brittle. This is solved
by using Node's built-in `path` module.

### The Problem: Inconsistent Separators

Windows uses backslashes (`\`); Mac/Linux use forward slashes (`/`). If you define paths statically, they will break.

### The Solution: Standardizing Paths in `wdio.conf.js`

Always use `path.resolve()` to define paths for `specs`, `exclude`, and `reporters`.

#### Import the Module:

```javascript
const path = require('path');
exports.config = {
    // ...
}
```

#### Use `path.resolve()`:

```javascript
{   
    // BAD (Brittle): specs: ['./test/specs/**/*.js']

    // GOOD (Resilient):
    "specs" : [path.resolve(__dirname, './test/specs/**/*.js')],
    // For reporters, ensure the output directory is also resilient
    "reporterOptions" : {
        html: {
            outputDir: path.resolve(__dirname, 'reports/html-report')
        }
    }
}
```
