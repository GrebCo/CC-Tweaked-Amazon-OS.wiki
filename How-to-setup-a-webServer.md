
# CC-Tweaked WebServer Setup Guide

## 📦 Installation

To install the webserver, open your terminal and run:

```lua
wget run https://raw.githubusercontent.com/GrebCo/CC-Tweaked-Amazon-OS/refs/heads/main/WebServer/install.lua install.lua
````

Then run the installer:

```lua
install
```

Upon installation you should see Demo.txt, webServer.lua, and startup.lua

## 🛠 Configuration

After installation:

1. Press `Ctrl+T` to stop the webserver.
2. Run `edit webserver.lua` to open the configuration file.
3. Change the **website name (URL)** on **line 2**.

If you're only serving static pages, you're done after this step. Ensure that the Minimark file for the website is labeled as websitename.txt (ie google.txt, or news.txt)

## 🌐 DNS Registration

To complete setup, contact one of the DNS admins:

* **EfraimG**
* **easease** (Discord or server chat)

Provide the following:

* **Hostname** (case-sensitive, e.g. `BlockHeedMartin`)
* **Computer ID** (type `id` in the terminal to get this)

We’ll create a DNS entry linking your hostname to your computer.

## 🔁 Auto-Start

The webserver is set to auto-start by default and will run on reboot.

