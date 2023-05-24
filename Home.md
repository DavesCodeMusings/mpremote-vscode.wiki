# A hands-on guide to using the MPRemote Visual Studio Code extension
This is a tutorial designed to show you how to use the MPRemote VS Code extension. Installation is not covered here. For that, see the [README](https://github.com/DavesCodeMusings/mpremote-vscode#readme)

## Prerequisites
To follow along with the tutorial, you'll need the following:
* A host computer with VS Code installed
* Python and the mpremote module as outlined in the README
* The [mpremote VS Code extension](https://marketplace.visualstudio.com/publishers/DavesCodeMusings)
* A microcontroller flashed with [MicroPython](https://micropython.org/)

This tutorial was written using an ESP32 microcontroller and MicroPython 1.20

## A sample workflow
You've just received a shiny new ESP32, flashed it with the latest MicroPython release, and you're ready to start writing some code. Plug your device in to a USB port and open up VS Code.

### Scan for devices
All of the MPRemote extension's functionality can be accessed from the VS Code command palette. Just press CTRL + SHIFT + P to access the command palette prompt. Then you can start typing _MPRemote_ to see what functions are available to you.

```
>MPRemote
```

