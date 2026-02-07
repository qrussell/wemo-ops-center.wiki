# Wemo Ops Server
Wemo Ops Server is a lightweight, headless automation service designed to manage Belkin Wemo smart devices on your local network. Unlike the desktop version, this server is built to run 24/7 on background infrastructure—such as a Raspberry Pi, a virtual machine, or a dedicated server—providing a Web UI for control and a robust backend for automated schedules.

<table>
  <tr>
    <th width="50%">Dashboard</th>
  </tr>
  <tr>
    <td><img width="981" height="1137" alt="dashboard-dark" src="https://github.com/user-attachments/assets/e946d2c9-af92-4304-b8dd-d9f3108d7497" /></td>
  </tr>
  <tr>
    <th width="50%">Settings</th>
  </tr>
  <tr>
    <td><img width="975" height="1135" alt="settings-dark" src="https://github.com/user-attachments/assets/73c6ac96-6ffb-46f8-b0b3-f97b843223e5" /></td>
  </tr>
  <tr>
    <th width="50%">Automation Time</th>
  </tr>
  <tr>
    <td><img width="977" height="1137" alt="automation-dark" src="https://github.com/user-attachments/assets/5b5a59fc-6272-43fd-81f6-d601dec3efd2" /></td>
</tr>
  <tr>
    <th width="50%">Automation Sunrise/Sunset</th>
  </tr>
  <tr>
    <td><img width="1005" height="1136" alt="automation2-dark" src="https://github.com/user-attachments/assets/5eb25162-c369-456c-a7ff-eb303857fde4" /></td>
</tr>
</table>

## Key Features

* **Web-Based Dashboard:** Control all your Wemo devices from any browser on your network.

* **Headless Operation:** Runs as a systemd background service; no monitor required.

* **Automated Scheduling:** Create complex on/off schedules that run reliably even if your computer is off.

* **Auto-Discovery:** Automatically scans and registers Wemo devices on your local subnet.

* **Resource Efficient:** Optimized Python backend with minimal CPU/RAM footprint.

# Installation (RedHat / Rocky / Fedora)
This guide covers installation using the RPM package manager (dnf or yum).

### 1. Add the Repository
First, add the official QRussell Repo to your system so you can receive updates automatically.

```bash
sudo dnf config-manager --add-repo https://qrussell.github.io/qrussell-repo/qrussell.repo
```
### 2. Install the Server
Install the package. This will automatically pull in any required Python dependencies.

```bash
sudo dnf install wemo-ops-server
```
### 3. Enable and Start the Service
By default, services on RedHat/Rocky Linux are not enabled automatically. You must start the service and set it to launch on boot.

```bash
sudo systemctl enable --now wemo-web
```
### 4. Configure the Firewall
The web interface runs on port 5000. You must allow traffic through the firewall to access the dashboard from other computers.

```bash
# Allow traffic on port 5000
sudo firewall-cmd --add-port=5000/tcp --permanent
```
```bash
# Reload firewall rules to apply changes
sudo firewall-cmd --reload
```
## Accessing the Dashboard
Once the service is running, open a web browser on any device connected to the same network and navigate to:
```bash
http://<server-ip-address>:5000
```
(Example: http://192.168.1.50:5000)

## User Guide
### 1. Dashboard Overview

* The main page ("Dashboard") provides a live view of your environment.

* Device Cards: Each discovered Wemo device appears as a card.

* Toggle Switch: Click the toggle to turn a device On or Off instantly.

* Refresh Status: The server polls devices periodically, but you can refresh the page to see the latest states.

### 2. Device Discovery
* If you add a new Wemo device to your home:

* Ensure the device is connected to your WiFi.

* The server automatically scans for new devices in the background every few minutes.

* To force a scan, restart the service:

```bash
sudo systemctl restart wemo-web
```
### 3. Configuring Automation Schedules
* The server allows you to define automated actions (e.g., "Turn on Living Room Light at Sunset").

* Click the Schedules tab in the top navigation bar.

* Create a New Schedule:

* Device: Select the target Wemo device from the dropdown.

* Action: Choose ON or OFF.

* Time: Enter the time in 24-hour format (e.g., 18:30 for 6:30 PM).

* Days: Select which days of the week the schedule should run.

* Save: Click "Add Schedule". The server will now execute this action automatically as long as the service is running.

## Technical Details
### File Locations

* Executable: /usr/bin/wemo-ops-server (The startup script)

* Application Code: /opt/WemoOpsServer/

* Data & Config: /var/lib/wemo-ops/ (Database and logs)

* Service File: /usr/lib/systemd/system/wemo-web.service

## Logs & Troubleshooting
* If the server isn't behaving as expected, check the service logs:

```bash
# View the last 50 log entries
sudo journalctl -u wemo-web -n 50 --no-pager
```
## Common Issues:

* "Connection Refused": Ensure the service is running (systemctl status wemo-web) and the firewall port 5000 is open.

* Devices Not Found: Ensure the server is on the same subnet as your Wemo devices. Wemo discovery (UPnP) does not work across different VLANs or subnets.
