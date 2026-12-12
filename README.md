# Factory Sim Cheese Plant

A cheese make room run by one ControlLogix. A whole process behind one Rockwell controller, with alarms to notify on. Bootcamp course 8.

This is the Fuuz package for the **Cheese plant (ControlLogix EtherNet/IP)** simulator (`enip-cheese`) of the [Factory Simulation Suite](https://github.com/Fuuz-Deployment/factory-simulation-suite):
realistic plant machines and business systems that run in Docker on your own computer. It adds to your Fuuz tenant
1 device, 18 device subscriptions, 3 data flows and 1 screen, bound to the device gateway the suite installs and pairs as `sims-gateway`.

## Install

1. Install the simulator with the Factory Simulation Suite installer: on Windows download
   [Install-CheesePlant.cmd](https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/Install-CheesePlant.cmd) and double-click it, or in PowerShell
   `& ([scriptblock]::Create((irm https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.ps1))) -Sim enip-cheese`. On macOS or Linux:
   `curl -fsSL https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.sh | bash -s -- enip-cheese`.
2. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
3. Install this package into the same tenant from the Fuuz Marketplace, or import
   [plant-sim-cheese-plant-1.1.2.fuuz](https://github.com/Fuuz-Deployment/factory-sim-cheese-plant/releases/latest) from the latest release.
4. Give yourself the **Plant Simulators** role, then open **Cheese Plant Dashboard**. The simulator's own page (from the launch panel at
   http://localhost:7990) walks through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsCheeseLogix
- Screens: Plant Sim Cheese Plant Dashboard
- Routes: Cheese Plant Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsCheeseLogixLive
- Roles: Plant Simulators
- Device subscriptions: 18

Version 1.1.2. Built from [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim) and released with
Factory Simulation Suite 0.3.6. For development, demos and training, not for production use.
