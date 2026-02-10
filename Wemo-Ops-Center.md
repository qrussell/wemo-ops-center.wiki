# Wemo Ops Center

**Wemo Ops Center** is a comprehensive desktop and server-based management suite designed to give you total control over your Belkin Wemo smart ecosystem. Bypassing the limitations of standard mobile apps, Wemo Ops Center provides a robust dashboard for provisioning, automating, and maintaining your devices from Windows, macOS, and Linux environments.

Whether you are managing a few smart plugs or a complex home automation network, Wemo Ops Center offers the granular control systems engineers and power users demand.

# 🌟 Key Features & Benefits 

## 🎛️ Command Dashboard 

The heart of the application is the **Dashboard**, offering a centralized view of your entire network.

* **Instant Control:** Toggle devices on/off with zero latency.


* **Device Renaming:** Easily update device names to reflect their current location or function.


* **HomeKit Integration:** Retrieve and manage **HomeKit setup codes** directly from the interface, making integration with Apple Home a breeze.



## 🔌 Advanced Provisioner 

Forget the frustration of failed pairing attempts. The **Provisioner** module streamlines the onboarding process for new or reset devices.

* **Wi-Fi Setup:** Directly connect to a Wemo device's broadcast network and push your Wi-Fi credentials instantly.


* **Credential Storage:** Save your SSID and Password securely within the app to provision multiple devices in rapid succession.


* **Custom Naming:** Assign a name to the device during the provisioning process, so it joins your network ready to go.



## ⚡ Automation Engine 

Take your smart home to the next level with a logic-based automation engine that runs locally on your machine or server.

* **Time-Based Schedules:** Create fixed schedules for turning devices on or off at specific times.


* **Solar Events:** Utilize **Sunrise and Sunset** triggers with customizable offsets (e.g., "Turn on Porch Light 30 minutes before Sunset").



## 🛠️ Maintenance & Recovery 

Wemo Ops Center includes essential tools for maintaining network health.

* **Network Migration:** Easily re-provision devices when changing routers or Wi-Fi passwords.


* **Factory Reset:** Send reset commands to clear device configurations and prepare them for a fresh setup.



## 🎨 UI Customization 

Tailor the application to fit your workspace preferences.

* **Themes:** Switch between **Light Mode** for visibility and **Dark Mode** for low-light environments.


* **Accessibility:** Adjust **Font Scaling** settings to make the interface comfortable on high-resolution monitors.



---

## 📱 Mobile Web App 

Wemo Ops Center includes a responsive **Mobile Web App**, allowing you to control your devices from any smartphone or tablet browser without needing a native app installation.

How to Install as a Native App (PWA) 

For quick access, you can add the web interface to your phone's home screen, where it will function just like a native application.

## **For iPhone (iOS)** 

1. Open the Wemo Ops Center web URL in **Safari**.


2. Tap the **Share** icon (box with an arrow pointing up) at the bottom of the screen.


3. Scroll down and tap **Add to Home Screen**.


4. Name the app "Wemo Ops" and tap **Add**.



## **For Android** 

1. Open the Wemo Ops Center web URL in **Chrome**.


2. Tap the **Menu** icon (three dots) in the top-right corner.


3. Tap **Add to Home screen** or **Install App**.


4. Follow the prompt to add the icon to your launcher.



---

## 💻 Supported Platforms 

Wemo Ops Center is built to run where you need it.

<table>
<thead>
<tr>
<th>Platform</th>
<th>Support</th>
</tr>
</thead>
<tbody>
<tr>
<td>Windows</td>
<td>Native Desktop App</td>
</tr>
<tr>
<td>macOS</td>
<td>Native Desktop App</td>
</tr>
<tr>
<td>Linux</td>
<td>Native Desktop App & Server </td>
</tr>
<tr>
<td>Docker</td>
<td>Web App Server Container</td>
</tr>
</tbody>
</table>

---

## 📥 Installation Instructions 

### Option 1: Desktop App (Windows, macOS, Linux) 

For the easiest setup, download the pre-compiled installer for your operating system.

1. Navigate to the **[[Latest Releases Page](https://www.google.com/search?q=https://github.com/qrussell/wemo-ops-center/releases/latest)](https://www.google.com/search?q=https://github.com/qrussell/wemo-ops-center/releases/latest)**.


2. Download the installer matching your OS (`.exe`, `.dmg`, or `.deb/.rpm`).


3. Run the installer and follow the on-screen prompts.



### Option 2: Linux Repository (Debian/Ubuntu) (RedHat/Rocky/Fedora)

You can install and update Wemo Ops Center directly via the command line using the `qrussell` repository.


**Debian/Ubuntu** 
```bash

echo "deb [trusted=yes] https://qrussell.github.io/qrussell-repo/deb ./" | sudo tee /etc/apt/sources.list.d/qrussell.list
```
```bash

sudo apt update
sudo apt install wemo-ops

```


**RedHat/Rocky/Fedora** 
```bash
sudo dnf config-manager --add-repo https://qrussell.github.io/qrussell-repo/qrussell.repo
```
```bash
sudo dnf install wemo-ops

```

### Option 3: Docker (Web App Server) 

For users who prefer a containerized solution—perfect for running on a NAS, Raspberry Pi, or home server—use the Docker setup.

You can build the container using the files located in the `universal-app` directory.

**Quick Start with Docker Compose:** 

```yaml
version: '3'
services:
  wemo-ops:
    build: https://github.com/qrussell/wemo-ops-center.git#main:universal-app
    network_mode: "host" # Required for device discovery
    ports:
      - "5050:5050"
    restart: unless-stopped

```



*Note: `network_mode: "host"` is recommended to allow the application to discover Wemo devices on your local network.* 

For manual build instructions, visit the [[Universal App Directory](https://github.com/qrussell/wemo-ops-center/tree/main/universal-app)](https://github.com/qrussell/wemo-ops-center/tree/main/universal-app).