# Dorpn Editor Setup Guide

This guide explains how to set up Dorpn Editor and prepare the required tools for compiling and running Dorpn programs on Android.

## 1. Install Dorpn Editor

Download the latest Dorpn Editor APK from the repository's **Releases** section and install it on your Android device.

After installation, open Dorpn Editor.

## 2. Open the Integrated Terminal

Dorpn Editor includes an integrated Alpine Linux environment.

Open the built-in terminal from the editor. This terminal is used to install and manage additional packages required by your development workflow.

The Dorpn compiler and runtime files are already included with the editor, so they do not need to be installed separately.

## 3. Set Up the Default C Backend

The **C backend is the default backend for Dorpn**.

Dorpn generates C code, which must then be compiled using Clang.

Install Clang from the integrated terminal:

```bash
apk add clang
```

After the installation completes, the C backend is ready to compile Dorpn programs.

### Verify Clang

You can optionally check that Clang was installed correctly:

```bash
clang --version
```

If the command prints the installed Clang version, the toolchain is available.

## 4. Set Up the JavaScript Backend

If you want to use Dorpn's JavaScript backend, Node.js and npm are required.

Install both packages from the integrated terminal:

```bash
apk add nodejs npm
```

You can optionally verify the installation:

```bash
node --version
npm --version
```

If both commands return version information, the JavaScript environment is ready.

## 5. Create or Open a Dorpn File

Create a new file with the `.dpn` extension or open an existing Dorpn source file.

For example:

```text
hello.dpn
```

Write your Dorpn program and save the file.

## 6. Compile and Run

Once the required backend tools are installed:

1. Open your `.dpn` source file.
2. Select or configure the required backend if necessary.
3. Configure compiler flags from the editor settings if required.
4. Use the **Run** action.
5. Dorpn Editor will compile the program using the selected backend and display the output in the integrated console.

## 7. Using the Terminal

The integrated terminal is not only for installing backend dependencies.

You can also use it to work with the Alpine environment and its installed tools.

For example:

```bash
apk update
```

can be used to update Alpine's package indexes before installing packages.

You can then install additional tools using Alpine's package manager:

```bash
apk add <package>
```

Replace `<package>` with the package you need.

## Backend Requirements

| Backend | Required packages | Installation |
| --- | --- | --- |
| C (default) | Clang | `apk add clang` |
| JavaScript | Node.js + npm | `apk add nodejs npm` |

The Dorpn compiler and runtime files are bundled with Dorpn Editor. Only external dependencies required by the selected backend need to be installed separately.

## Troubleshooting

### `clang: not found`

If you are using the C backend and receive an error indicating that Clang cannot be found, install it with:

```bash
apk add clang
```

Then verify:

```bash
clang --version
```

### `node: not found`

If you are using the JavaScript backend and Node.js cannot be found, install:

```bash
apk add nodejs npm
```

Then verify:

```bash
node --version
npm --version
```

### Package installation fails

Make sure the Alpine environment is available and try updating the package indexes:

```bash
apk update
```

Then retry the required package installation.

### Program still does not run

If the required toolchain is installed but the program still fails:

1. Check the compiler or runtime error shown in the console.
2. Confirm that the correct backend is selected.
3. Check the configured compiler flags.
4. Verify that all required packages are installed.
5. If the problem appears to be an editor bug, report it through the repository's **Issues** section with the relevant logs or Join the official [Discord community Server](https://discord.gg/9J2qabs3gu) of **Dorpn programming language**.

## Notes

Dorpn Editor only provides the editor, integrated Alpine environment, Dorpn compiler, and Dorpn runtime files.

Backend-specific external tools such as Clang, Node.js, and npm are installed separately so users can manage the tools required for their own workflow.
