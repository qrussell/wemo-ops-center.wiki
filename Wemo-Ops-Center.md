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
## Screenshots of the Wemo Ops Center Desktop App

### 1. Device Dashboard
The primary interface for real-time monitoring and toggle control of all discovered Wemo devices.
<table>
  <tr>
    <th width="50%">Light Mode Dashboard</th>
    <th width="50%">Dark Mode Dashboard</th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/f27064bc-6aea-49b5-8c86-c4b3d711cfe3" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/c82bc543-431c-4ab3-aec9-286bbdd85fcb" width="100%"></td>
</tr>
</table>
<p align="center"> <i>Figure 1: The main dashboard showing device status and device controls.</i> </p>

### 2. Connect to the mobile web app to control Wemo devices.

A mobile-optimized web application is hosted on the server running in the background after the wemo-ops-center app is installed.  Connect to the mobile web app using the QR code.

<table>
  <tr>
    <th width="50%">Light Mode Mobile App QR Code</th>
    <th width="50%">Dark Mode Mobile App QR Code</th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/36bc246b-f470-4049-ab14-1b2b1934baf9" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/b938e228-f0b1-462a-b3a5-38f1cb567306" width="100%"></td>
</tr>
</table>
<p align="center"> <i>Figure 2: Connect to mobile web app.</i> </p>

### 3. Network Provisioner
The specialized interface is used for pushing Wi-Fi credentials to new devices via HTTP POST.

<table>
  <tr>
    <th width="50%">Light Mode Provisioner Connected</th>
    <th width="50%">Dark Mode Provisioner Connected</th>
  </tr>
  <tr>    
    <td><img src="https://github.com/user-attachments/assets/c5660483-e082-46c3-8290-3c16320a23a9" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/0b09e4e7-12eb-46bc-b669-085fbbf18225" width="100%"></td>
  </tr>
  <tr>
    <th width="50%">Light Mode Provisioner</th>
    <th width="50%">Dark Mode Provisioner</th>
  </tr>
  <tr>    
    <td><img src="https://github.com/user-attachments/assets/e404b585-71c5-41be-8794-dc484d909e1c" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/03ab35aa-f8e7-4a53-93e5-658d1d689e64" width="100%"></td>
  </tr>
</table>

<p align="center"><i>Figure 3: Configuring SSID and password for a new WeMo device.</i> </p>

### 4. Solar Automation Engine
The configuration screen for setting up schedules based on local Sunrise and Sunset events.
<table>
  <tr>
    <th width="50%">Light Mode Automation</th>
    <th width="50%">Dark Mode Automation</th>
  </tr>
  <tr>    
<td><img src="https://github.com/user-attachments/assets/5181d2fa-2990-472e-9449-d99831c3bc17" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/5d2c3c44-675c-4588-8692-3d4741682779" width="100%"></td>
</tr>
</table>

<p align="center"><i>Figure 4: Setting a 30-minute offset for sunset-triggered lighting.</i> </p>

### 5. Factory-Reset, Setup Wifi, or Clear Personal Data.
Factory-reset, set up WiFi, or clear personal data remotely without physically touching the WeMo device.
<table>
  <tr>
    <th width="50%">Light Mode Maintenance</th>
    <th width="50%">Dark Mode Maintenance</th>
  </tr>
<tr>    
<td><img src="https://github.com/user-attachments/assets/dfbe3950-311b-4791-a306-8fb8d40087ab" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/574d2e02-a732-4ae1-9daf-749493197ea1" width="100%"></td>
</tr>
</table>
<p align="center"><i>Figure 5: Maintenance for Factory-Reset, WiFi Setup, and Clear Personal Data.</i> </p>

### 6. Change Light / Dark mode and Font Scaling
Set your preference for light or dark mode and change font scaling to match your screen size requirements.

<table>
  <tr>
    <th width="50%">Light Mode Settings</th>
    <th width="50%">Dark Mode Settings</th>
  </tr>
  <tr> 
  <tr>    
    <td><img src="https://github.com/user-attachments/assets/aa54231a-037e-43ed-8592-b7b0bc751f99" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/c1c62088-b9e9-4116-afe5-838a8fc420dd" width="100%"></td>
  </tr>
</table>

<p align="center"><i>Figure 6: Settings for light and dark mode and font scaling.</i> </p>

---

## Screenshots of the Wemo Ops Center Mobile Web App

### 1. Device Dashboard
The primary interface for real-time monitoring and toggle control of all discovered Wemo devices.  Change Light / Dark mode.
<table>
  <tr>
    <th width="50%">Light Mode Dashboard</th>
    <th width="50%">Dark Mode Dashboard</th>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/422356df-9600-4917-901f-8fa72a2effeb" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/b5f12bf5-6444-4b36-8577-57d3db4415d2" width="100%"></td>
</tr>
</table>
<p align="center"> <i>Figure 7: The main dashboard showing device status, device controls, and set light/dark mode.</i> </p>

### 2. Solar Automation Engine
The configuration screen for setting up schedules based on local Sunrise and Sunset events.
<table>
  <tr>
    <th width="50%">Light Mode Automation</th>
    <th width="50%">Dark Mode Automation</th>
  </tr>
  <tr>    
    <td><img src="https://github.com/user-attachments/assets/0179ad10-6798-4d60-b8b1-b5305a5566cf" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/929ba89e-7c27-451d-860e-058edaaf3b97" width="100%"></td>
</tr>
</table>

<p align="center"><i>Figure 8: Setting a 30-minute offset for sunset-triggered lighting.</i> </p>

### 3. Settings
Save subnet settings for scanning devices on remote subnets, and scan the IoT VLAN from the LAN.

<table>
  <tr>
    <th width="50%">Light Mode Settings</th>
    <th width="50%">Dark Mode Settings</th>
  </tr>
  <tr> 
  <tr>    
    <td><img src="https://github.com/user-attachments/assets/804e0418-3484-424a-b729-55cf578f76cb" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/ba9a5b40-046a-4be6-8acc-ec4e8d5518fb" width="100%"></td>
  </tr>
</table>

<p align="center"><i>Figure 9: Settings for setting and saving subnet scanning.</i> </p>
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