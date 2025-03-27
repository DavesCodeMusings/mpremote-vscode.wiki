# Workflow Example using VS Code, MPRemote, and ESPTool
This document will take you through flashing a new ESP32 with MicroPython and uploading a simple program.

## Prerequisites
You will need Visual Studio Code installed on your development host, obviously. You will also need the following:
* [Python](https://www.python.org/)
* The Python module [ESPTool](https://pypi.org/project/esptool/)
* The Python module [MPRemote](https://pypi.org/project/mpremote/)
* An new [ESP32 dev board](https://www.espressif.com/en/products/socs/esp32) (or one you don't care about overwriting)
* The latest [MicroPython firmware file for your ESP32](https://micropython.org/download/?mcu=esp32)

As a test, try running ESPTool and MPRemote, each with the --help option, just to ensure everything works.

On Windows:

```
PS C:\> py.exe -m esptool --help
PS C:\> py.exe -m mpremote --help
```

On Linux:

```
$ python3 -m esptool --help
$ python3 -m mpremote --help
```

If you can't run these commands successfully from your host's shell prompt, the VS Code extension will likely fail as well. Troubleshoot any problems before moving on.

## Navigating the Extension
The VS Code extensions for ESPTool and MPRemote both use context menus (right-click) to perform tasks. Operations on the microcontroller are done via the context menu on the microcontroller's serial port.

Access the VS Code Explorer pane by clicking the files icon or using the _Ctrl+Shift+E_ keyboard shortcut. Look toward the bottom for a heading of _SERIAL PORTS_. Expand SERIAL PORTS (if it's not already) and look for your device's port. On Windows it will be COM3 or similar. Linux uses a path like /dev/ttyS0.

Right-click on the serial port to see the available options on the context menu.

![serial-port-context-menu](images/serial-port-context-menu.png)

## Flashing with MicroPython
With the ESPTool VS Code extension installed, one of the options on the serial port context menu is _Write firmware file (write_flash)_ . Choose this option to prepare the ESP32 with a new MicroPython firmware image.

First, you will see a file chooser dialog box asking you to select the firmware image. Once you have chosen the image file, you'll see a prompt to select flash offset address. Choices are either 0x0 or 0x1000 and depends on the microcontroller hardware. Original ESP32s use an offset of 0x1000 and that's what is chosen in this example.

![flash-offset](images/flash-offest.png)

Next, you'll see a confirmation dialog asking you to confirm overwriting the device. Choose _Overwrite_ to start the flash process.

Finally, you will see the command running in the Terminal window along with the progress of the flash erase and write steps.

## Navigating the Microcontroller Device
Once you have MicroPython on your ESP32, you can interact with it using the commands provided by MPRemote. To do this with the VS Code extension, use the serial port context menu, just like you did when flashing the device.

Start with something simple, like _Get MicroPython firmware version_. Select this option from the context menu choices and watch the Terminal. You will see the MPRemote command running along with its output telling you the version of MicroPython.

Next, try the _List files on remote filesystem (ls)_ menu option. Watch the Terminal output and you'll see a directory listing. On a freshly flashed microcontroller, you will probably only see _boot.py_

To see the contents of boot.py, choose the context menu option for _Show contents of a remote file (cat)_. This command requires a filename, so the VS Code extension will prompt you to select one from a list of files in the current directory. Since there's only boot.py, the choice is simple. Just click on boot.py in the dropdown selection. Watch the Terminal window to see the contents displayed.

![cat-file-choice](images/cat-file-choice.png)

Most of the commands work this way. You right-click the serial port to access the context menu and choose what you want to do. If more information is needed, you'll be prompted to select from a list of choices. If an operation is potentially dangerous, you may be asked to say yes to a confirmation dialog.

## Understanding the Workflow
The MPRemote VS Code extension is designed such that it assumes the primary copy of your code will always reside on the development. Files will be uploaded to the microcontroller as needed for testing, but the "golden copy" will always be in a directory on the development host.

This is different than other code editors (particularly Thonny) that allow you to edit files directly stored on the device's flash file system.

With the MPRemote VS Code extension, it works best to create the file on the development host, save it there, and then copy it to the microcontroller when it's ready to test.

## Creating a Project Folder
The first step in development is to create a directory to hold your MicroPython source code and other files that are needed for your project. Later on, the entire contents of this directory will be copied up to the ESP32's flash file system using the _Upload all project files to remote filesystem (sync)_ context menu option. But for now, we need to create the directory and something to upload.

Here are the steps to get started:

1. Use VS Code's menu to select File > Open Folder.
2. Click the New Folder button and name your directory with the project's name.
3. Select the folder to open it in VS Code.

This is where all your MicroPython source files will be stored. When you later use _Upload all project files..._ from the context menu, the entire cntents of this directory will be recursively uploaded.

For now, you can name the project folder _test_ or some other temporary name.

![test-project-folder](images/test-project-folder.png)

## Downloading boot.py
With an empty project folder, there is a mismatch between what's stored on the development host and what's on the microcontroller's flash file system. It's only one file, boot.py. It was created automatically when MicroPython was flashed to the device. For the sake of consistency, we'll start by copying that file to the development host's project directory.

You should already have the project folder open in VS Code from the previous step, but if not, open it now.

Next, we'll copy boot.py. Here's how:

1. Access the serial port context menu by right-clicking the port name.
2. Choose _Download a file from remote filesystem (cp)_ from the  menu selections.
3. When prompted to choose a file from the flash filesystem, click on boot.py.
4. Use the dialog to navigate to the project folder and select it as the destination.

You should now see _boot.py_ in VS Code's Explorer pane under the name of your project folder. If you repeat the _List files on remote filesystem (ls)_ menu choice used earlier, you can compare the flash file system contents with the project folder contents.

Operating on single files like this is very inefficient and error prone. In the next section, we'll learn how to copy everything from the project folder to the flash file system with one click.

![download-boot-py-png](images/download-boot-py.png)

## Syncing Project Files
Most MicroPython projects will have a boot.py, main.py, and possibly other files. As the example project folder stands right now, it already contains boot.py. So let's create a main.py and then we'll use _Upload all project files to remote filesystem (sync)_ from the context menu to copy it up to the microcontroller.

First, create a new Python file in VS Code like the example below.

```
print("Hello World!")
```

Then, save the file in your project folder as main.py.

![save-main-py](images/save-main-py.png)

Finally, use the serial port context menu to select _Upload all project files to remote filesystem (sync)_.

![sync-all-files](images/sync-all-files.png)

Click OK on the confirmation dialog and watch the Terminal window. You'll see a message saying boot.py is up to date and another one showing your main.py being copied.

Now choose _List files on remote filesystem (ls)_ and if you want, _Show contents of a remote file (cat)_, to verify the files are the same.

![sync-and-ls](images/sync-and-ls.png)

## Running and Debugging Your Code
There are two ways to run your MicroPython code.

For simple projects like the Hello World example that only contains main.py, you can right-click on anywhere in the VS Code editor pane and choose _MPRemote > Run file on demote device (run)_ from the context menu. Do this now and watch the Terminal window for output.

![run-on-remote-device](images/run-on-remote-device.png)

For more complex project that make use of multiple files, you can start a REPL prompt and reset the microcontroller. Try it by following the steps below.

1. Choose _Enter REPL prompt (repl)_ from the serial port context menu.
2. Note how the Terminal window indicates you are connected to MicroPython on the serial port.
3. Reset your microcontroller with the reset button.
4. Watch the Terminal window for boot-up messages and the Hello World output.

![repl-hello-world](images/repl-hello-world.png)

After the program runs, control returns to the REPL prompt. Exit the REPL with CTRL+X before selecting any additional commands from the MPRemote extension menus. If you forget, you're going to see syntax errors, because the REPL doesn't understand the operating system commands being sent.

## Using and Enjoying Git Integration
My whole motivation for creating the MPRemote VS Code extension was to use VS Code's built-in Git functionality with my MicroPython projects. To see how this works, we'll clone a MicroPython project from GitHub.

Start by closing the folder for the current Test project. (_File > Close Folder_)

Next, follow these steps to clone a repository.

1. Select the source control navigation icon or use _Ctrl+Shift+G_ to open the source control pane.
2. Click _Clone Repository_.
3. For the repository URL, enter https://github.com/DavesCodeMusings/mpremote-vscode-practice.git
4. Select a directory on your development to hold the cloned files.

Now you have a copy of all file from the GitHub repo in the local project folder. You can see them in the Explorer pane of VS Code.

![practice-repo](images/practice-repo.png)

With these files on your development workstation, you can use _Upload all project files to remote filesystem (sync)_ to copy everything to the microcontroller flash file system.

> There's a lot of extra junk, like a README file, a LICENSE file, and a couple of directories, but bear with me for now.

When the sync is done, enter the REPL prompt with _Enter REPL prompt (repl)_ and reset the microcontroller. You'll be treated to some tongue-in-cheek metric to imperial conversions.

## Using a Source Directory 
Exit the REPL with _Ctrl+X_ and run _List files on remote filesystem (ls)_ from the serial port context menu.

Look at all the files!

![too-many-files](images/too-many-files.png)

We really only need main.py and freedom.py to develop and test the module code on the microcontroller. But instead, we've polluted our flash file system with all sorts of non-Python junk from the repository.

We can remedy this by creating a directory to hold just the Python source files and setting an option in the MPRemote extension to only upload from that directory.

Start by creating a directory named _src_ under your project folder.

Next, move freedom.py and main.py into that directory.

![py-in-src-dir](images/py-in-src-dir.png)

Once that's done, open the VS Code options for the MPRemote extension. (Press Ctrl+Shift+x and type _MPRemote_ in the search box, then click the gear icon to access settings.)

Enter _src_ in the Src Subdirectory field.

![settings-src-subdir](images/settings-src-subdir.png)

Now, run the _Upload all project files to remote filesystem (sync)_ again and watch the Terminal window. Notice how the project subdirectoy _src_ is used and only the two files: freedom.py and main.py are considered for uploading.

![only-src-files](images/only-src-files.png)

> Be aware that once the Src Directory option is set for the extension, it will affect all projects. It's not possible to mix and match some with the src subdirectory and some without.

We're done with the mpremote-vscode-practice project, so you can close the folder in VS Code and delete the underlying directory if you wish. In the next section we'll use a project that already has the src subdirectory, so leave the extension option set.

___
**Under construction from here on down!**
___

## Installing Required Modules
In this section, we'll start with another cloned GitHub project. This is also a good chance to test your understanding of what you've learned so far.

Here's what you need to do:
1. Re-flash your ESP32 with MicroPython firmware to start fresh. 
2. Clone the repository https://github.com/DavesCodeMusings/BTHome-MicroPython.git
3. Sync all Python files to the ESP32.
4. Start a REPL prompt.
5. Reset the ESP32 and watch the output.

Instead of a running program, you'll see a lovely error message that says, "ImportError: no module named 'aioble'." We'll fix that in the next section.

The reason for the error in the previous step is because the project uses Bluetooth and requires the aioble module to be installed. Installation is easy using MicroPython's package manager, mip.

Here's how:
1. Exit the REPL prompt.
2. Choose _Install a package on remote filesystem (mip)_ from the serial prot context menu.
3. Enter _aioble_ when prompted for the package name.
4. Watch the Terminal window for installation progress.

Now, start a REPL prompt and reset the microcontroller. You should see messages about DIY-sensor, Constructing advertising payload, and Packing data. After a minute there will be a message about Going to sleep.

What you're seeing is the debug output from a Bluetooth beacon sending out mocked up data for temperature and humidity readings. This will repeat every few minutes.

Reset the microcontroller and press CTRL+C from the REPL prompt to break out of the program.

## Organizing Source Files
When we used the _Upload all project files to remote filesystem (sync)_ feature to copy files, we got a lot of things we didn't want. In fact, we really only need bthome.py and main.py to run the demo program.

The extension has an option to help with this. See below for details.

1. Open the Extension pane by clicking the navigation icon or press _Ctrl+Shift+X_.
2. Search for _MPRemote_
3. Click on the gear icon and choose _Settings_

In the options for the MPRemote VS Code extension, you will see MPRemote: Src subdirectory. Whatever you enter here will be used as the base directory for any uploads.

Using the BTHome-MicroPython project as an example, you could create a _src_ directory in the project folder and move main.py and bthome.py into the new src directory. Then enter "src" in the text field for _MPRemote: Src subdirectory_.

Next time you use _Upload all project files to remote filesystem (sync)_, watch the Terminal window. You'll see a directory change (cd) to the src subdirectory in your project folder before the files are uploaded. If you organize your project files this way, you can avoid all the extra clutter on your microcontroller's flash file system.

## Next Steps
Rather than cloning and running sample code, you'll probably be writing your own MicroPython and publishing it to your own GitHub repository. Using VS Code's built-in git functionality makes this easy. Using the ESPTool and MPRemote VS Code extensions makes development and debugging a point and click process. Once you're done, commit your changes and push to your repository.

Consider setting the src directory in the extension's options to organize your code and avoid cluttering your flash file system.

Explore the other extension options in VS Code to customize your experience and easy your workflow. Serial port skip is a handy option if you are continuously prompted for non-MicroPython devices plugged into your development host.
