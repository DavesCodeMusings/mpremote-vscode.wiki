# Using the MPRemote Visual Studio Code extension
This is a hands-on tutorial designed to show you how to use the MPRemote VS Code extension. Installation is not covered here. For that, see the [README](https://github.com/DavesCodeMusings/mpremote-vscode#readme)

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
All of the MPRemote extension's functionality can be accessed from the VS Code command palette. Just press CTRL + SHIFT + P to access the command palette prompt. You can start typing _MPRemote_ to see all the functions available to you, or you can type a specific shortcut.

Here are two ways you can access the MPRemote `devs` command to scan for the microcontroller's serial port:

Press CTRL + SHIFT + P and type _MPRemote_ to select from the list of choices...
 
```
>MPRemote: Scan for Devices
```

Or type the shortcut at the command palette prompt...

```
>devs
```

Try it now and watch the VS Code terminal window to find out which port your microcotroller is using. You'll see the output from the MPRemote VS Code extension telling you about the command it ran and the microcontroller it found.

```
PS C:\Users\Dave> py.exe -m mpremote devs
COM7 ABCD1234DEF056789ABCD1234DEF0567 10c4:ea60 Silicon Labs None
```

## List files on the microcontroller
A fresh installation of MicroPython will come with a boot.py file in the root directory. Try using the MPRemote extension's `ls` command to verify this.

```
>MPRemote: List Files (ls)
```

Run the command and watch the terminal window.

```
PS C:\Users\Dave> py.exe -m mpremote connect COM7 fs ls /
ls :/
         149 boot.py
```

There's boot.py, but what's in it? To find out, we need to download it from the microcontroller to the host system.

## Downloading files from the microcontroller
By now, you probably know we're going to access the command palette, so go ahead and press CTRL + SHIFT + P and start typing _download_ at the prompt.
