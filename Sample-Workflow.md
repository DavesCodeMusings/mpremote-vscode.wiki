** Work in Progress. Use at your own risk. **

# Using VS Code and the MPRemote extension to create an API
This example walks through the steps to create a simple REST API on the ESP32. It concentrates less on how the MPRemote extension works and more on how you would use it along with the VS Code editor to create a project on your microcontroller.

The idea of working this way is to keep the "golden copy" of the code and data files on the development host. Edits are done on the development host using VS Code and uploaded to the microcontroller using the MPRemote extension. Any required modules are pulled down using mip.

Advantages to this approach include:
* The microcontroller can be flashed at anytime without fear of losing files. The "golden copy" is always on the development host.
* The directory on the development host can be a git repository. VS Code integrates well with git, making it easy to share your MicroPython code.

Similar to the MPRemote tutorial, this one uses an ESP32 as the target device.

## Preparing the ESP32
We'll start from a fresh install of MicroPython, so grab an ESP32 you don't mind overwriting and flash it with the latest version of MicroPython.

I have another VS Code extension called [ESPTool](https://marketplace.visualstudio.com/items?itemName=DavesCodeMusings.esptool) that lets you do this from inside VS Code or you can use the traditional command-line method. If you choose to install and use the extension, here's how you do it:

1. Press CTRL + SHIFT + P and start typing _write_flash_ to access
2. Navigate the file selection dialog to find the MiscroPython download
3. Choose Overwrite when prompted and watch the progress in the terminal window

## Connecting to WiFi
Use the MPRemote extension to list files on the ESP32. There is only boot.py on a new install and we already know from the previous tutorial that everything in it is commented out. So, lets create a new one that gets the device connected to WiFi.

### Creating a new boot.py
Open a new file in VS Code and select Python as the language. Copy and paste the code below.

```
from network import WLAN, AUTH_WPA2_PSK, AP_IF, STA_IF
from time import ticks_ms
from config import WIFI_NAME, WIFI_PASS, WIFI_TIMEOUT

wlan = WLAN(STA_IF)
wlan.active(True)
wlan.connect(WIFI_NAME, WIFI_PASS)
start_time = ticks_ms()
while not wlan.isconnected():
    if (ticks_ms() - start_time > WIFI_TIMEOUT * 1000):
        break
if (wlan.isconnected()):
    print(f'{wlan.ifconfig()[0]}')
else:
    print('Timed out.')
```

Save the file locally as boot.py.

### Storing WiFi credentials in config.py
Notice the line in boot.py that reads `from config import WIFI_NAME, WIFI_PASS, WIFI_TIMEOUT`. For the Wifi connection to work, you'll need to supply your access point credentials in a file called config.py. Here's a sample:

```
WIFI_NAME = 'MySSID'
WIFI_PASS = 'P@ssword'
WIFI_TIMEOUT = 30
```

Save this file locally as config.py.

## Testing
Prepare for testing by uploading both boot.py and config.py to the root of the flash filesystem on your ESP32 using the MPRemote extension's `cp` command.

Start a REPL prompt (CTRL + SHIFT + P, _repl_)

Restart the ESP32 board by pressing the RESET button and watch the VS Code terminal window as it boots.

If all goes well, it will connect to WiFi and show the IP address. Exit the REPL prompt (CTRL-X) before moving on to the next step.

## Installing Module Dependencies
The API in this example uses a MicroPython package called Thimble. It's installable with `mip` using the package name _github:DavesCodeMusings/thimble_

Use the MPRemote VS Code extension to install the module. You should see thimble.py in the /lib directory when the installation is complete.

```
PS D:\Users\Dave\src\mpremote-vscode> py.exe -m mpremote connect COM7 fs ls /lib
ls :/lib
       16114 thimble.py
```

## Creating the API
Thimble takes many cues from Python's Flask when it comes to creating apps and routes. The example below creates a route for /api that will respond with Hello API! in plain text.

Open a new file in VS Code and paste the contents from below.

```
from thimble import Thimble

app = Thimble() 

@app.route('/api')
def hello(req):
    return 'Hello API!'

app.run(debug=True)
```

Save the file locally as main.py

## Testing

### Viewing Debug Output in VS Code
1. Start a REPL prompt (CTRL + SHIFT + P, _repl_)
2. Reset the ESP32 board
3. Watch the VS Code terminal window

You should see the ESP's IP address followed by a Listening message

```
PS D:\Users\Dave\src\mpremote-vscode> py.exe -m mpremote connect COM7 repl
Connected to MicroPython at COM7
Use Ctrl-] or Ctrl-x to exit this shell
ESP-ROM:esp32s3-20210327
Build:Mar 27 2021
rst:0x1 (POWERON),boot:0x8 (SPI_FAST_FLASH_BOOT)
SPIWP:0xee
mode:DIO, clock div:1
load:0x3fce3808,len:0xf34
load:0x403c9700,len:0xc44
load:0x403cc700,len:0x2c78
entry 0x403c98f4
192.168.0.42
Listening on 0.0.0.0:80
```

Keep in mind your IP address will be unique to your network.

### Accessing the API
Open a web browser and navigate to the IP address followed by /api. For example: _http://192.168.0.42/api_

>Be sure to use http and not https. Some web browsers may try to use https.

You should see Hello World displayed in your browser in plain text

In the VS Code terminal window...
Press CTRL+C to cancel the running server
Press CTRL+X to exit the REPL

Create some static HTML content
Thimble will serve files out of /static
Use mkdir to create /static on the ESP
Use chdir to enter /static
Create a hello.html file in VS Code and save it locally
Upload to /static

```
<!DOCTYPE html>

<html>
  <head>
    <title>Hello HTML!</title>
  </head>

  <body>
    <p>Hello HTML!</p>
  </body>
</html>
```

Start a REPL prompt (CTRL + SHIFT + P, repl)
Restart the microcontroller board using the RESET button
Watch the VS Code terminal window

Open a web browser
Navigate to http://IP.AD.DR.ESS/hello.html

Review the directory layout on your development host. It should look something like this:

ESP32/
  boot.py
  config.py
  lib/
    thimble.py
  main.py
  static/
    hello.html

The filesystem on the microcontroller should match.
