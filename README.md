# JAKA Coffee - Automated Coffee System

An automated coffee brewing system using a JAKA cobot with Siemens EQ900 coffee machine.

## Table of Contents

- [Setup](#setup)
- [Usage](#usage)
- [Admin Panel](#admin-panel)
- [Troubleshooting](#troubleshooting)

## Setup

1. Turn on the cobot
2. Turn on the mini PC under the desk
3. Remote connect to the PC, login into the jaka account and check if the cmd window with the server is running
4. If not running, start the server with the `server.bat` file on the desktop
5. Turn on screen
6. Do test run with hot water (Remove milk before testing the hot water)

## Usage

### Warnings and Issues

The interface will show certain issues and warnings of the Siemens coffee machine (e.g., the tray has to be inserted/emptied, the water tank not inserted, etc.). However, some issues cannot be caught on the backend, so **keep an eye on the Siemens display as well**.

### Coffee Carousel

Coffee can be selected by swiping through the carousel. Each coffee selection shows options available for the specific coffee, which can also be swiped or clicked.

### Siemens EQ900 Coffee Machine

- Check the Siemens manual for how to clean/fix the coffee machine itself (how to remove water tanks, etc.)
- **Cups have to be filled at least 80% for smooth operation**

## Admin Panel

To access the admin panel, either:
- Open `192.168.0.105:5000/admin` in your browser, or
- Click on the logo 10 times (might load a little longer on the first open)

### Drink Card

Each card shows information about:
- The range of fill amount it can handle
- Current fill amount being used (based on global value set)
- Print art toggle for this coffee
- Cards will gray out when not possible with current fill amount
- Red outline indicates selection for the carousel

### Fill Amount

With the fill amount selector, you can choose how much liquid should be dispensed into the cups. Certain coffees only allow certain steps and fill amounts, but the program will automatically choose the closest amount.

**Recommendation: Use 250ml since it seems to work fine.**

When a drink isn't possible with the currently selected fill amount, the card will be grayed out in the selection.

### Drink Selector

Using the program selection interface, you can freely choose which drinks should be shown in the carousel.

**Recommended drinks:** Caffe Latte, Caffe Grande, and Cappuccino

**Card indicators:**
- **Red outline** - Selected for carousel
- **Grayed out** - Not possible with current fill amount selected
- **No outline** - Possible for selection

### Print Art Toggle

> ⚠️ **DISABLED FUNCTIONALITY**
> 
> This feature has been disabled for a more stable program (we were running into issues with robot pathing). The logo will always be printed.

### Cup Holder Toggle

> ⚠️ **DISABLED FUNCTIONALITY**
> 
> This feature has been disabled for a more stable program (we were running into issues with robot pathing). The cup holder will always be used.

### IP Configuration

In case of connectivity issues or IP conflicts, the IP of the home assistant or robot can be set.

**Default IPs:**
- Home Assistant IP: `192.168.0.110`
- Robot IP: `192.168.0.100`

> ⚠️ **IMPORTANT:** This doesn't change the IP of the robot or home assistant themselves, but changes the IP that the program tries to connect to. It must match the actual IPs of both interfaces.

### System Logs

This is the log output where you can read errors to troubleshoot. Connection issues will be displayed here.

### Control Buttons

- **Refresh** - Refreshes page
- **Restart Services** - Restarts the backend connections
- **Logout** - Logs user out of the admin panel
  - Replaced with **Abort** button when program is running - Stops the current program
- **Close** - Opens the normal interface

## Troubleshooting

### Emergency Stop

In case of emergency stop or collision:

1. Go into the admin page
2. Click on the "Abort" button
3. Click on the "Reset Connections" button
4. Reset the cobot
5. Move it back to the home position

### Aborting Program

To abort a running program:

1. Go into the admin page
2. Click on the "Abort" button
3. Click on the "Reset Connections" button
4. Reset the cobot
5. Move it back to the home position

### Coffee Machine States

The coffee machine states are unreliable on the frontend, so **keep an eye on the coffee machine display as well**. In case anything needs to be replaced during or before the coffee making process, follow instructions on the Siemens machine.

**If resources run out during brewing** (water/beans/milk):
- The machine should continue on its own
- The program finishes as normal

**If issues occur before brewing starts:**
- The program will need to be reset
- Follow the same procedure as aborting a program (above)

### Restarting Backend

Using the admin panel, you can try to restart the backend with the "Reset Connections" button in case it runs into unrecoverable issues.

## System Requirements

- JAKA Cobot
- Siemens EQ900 Coffee Machine
- Mini PC running the server
- Network connectivity (192.168.0.x network)

## Notes

- Always ensure cups are at least 80% full
- Monitor both the interface and Siemens display for issues
- Use 250ml fill amount for best results
- Recommended drinks: Caffe Latte, Caffe Grande, Cappuccino
