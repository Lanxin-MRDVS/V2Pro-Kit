<p align="center"><img src="img/mrdvs-logo-en.webp" alt="MRDVS Mobile Robot Vision Expert" width="240"></p>

<a id="mrdvs-v2-pro---infrastructure-free-fusion-slam-localization-module"></a>
<h1 align="center">MRDVS V2 Pro Localization Module</h1>

<p align="center"><strong>Onboard LiDAR, vision and IMU fusion for vehicle position, heading and localization status.</strong></p>

> **Before you update:** Check the installed Body, Frontend and embedded firmware versions. Use the matching packages and upgrade instructions. White paper versions are document revisions, not firmware versions.

<details>
<summary><strong>Software history</strong> · V1.3.0 / V1.2.1 / V1.2.0 / V1.1.1</summary>

<a id="software-update-history"></a>

| Release | GitHub publication date | Notes / packages |
| --- | --- | --- |
| V1.3.0 | 2026-12-08 | [Release Notes](releases/README.md#v1-3-0) · [Release](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/tag/V2-Pro-V1.3.0) |
| V1.2.1 | 2026-10-22 | [Release Notes](releases/README.md#v1-2-1) · [Original Release](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/tag/V2-Pro-V1.2.1) |
| V1.2.0 | 2026-06-12 | [Release Notes](releases/README.md#v1-2-0) · [Original Release](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/tag/V2-Pro-V1.2.0) |
| V1.1.1 | 2026-03-10 | [Release Notes](releases/README.md#v1-1-1) · [Original Release](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/tag/Firmware) |

The release version does not replace the individual component versions. Existing asset names and historical dates are retained. All detailed software changes are collected in one [Release Notes](releases/README.md) file.

</details>

<details>
<summary><strong>Document history</strong> · White Paper V1.1 / V0.1 / deployment guides</summary>

<a id="document-update-history"></a>

| Document | Version | Document date | Read |
| --- | --- | --- | --- |
| Localization and Navigation Module Product White Paper | V1.1 | 2026-10-22 | [English PDF](downloads/knowledge-community/v2pro-whitepaper-v1.1/MRDVS_V2Pro_White_Paper_v1_1.pdf) |
| Localization Module Product White Paper (archived) | V0.1 | 2026-10-09 | [English PDF](Document/V2Pro_Localization_Module_Product_White_Paper_V0.1.pdf) |
| First-Time Setup & Mapping Guide | Unversioned | Not specified | [Guide](Document/First-Time%20Setup%20%26%20Mapping%20Guide.md) |
| Firmware Upgrade & Device IP Modification | Unversioned | June 2026 | [Guide](Document/Firmware%20Upgrade%20%26%20Device%20IP%20Modification.md) |

The existing guides retain their original paths and interface instructions. Check the installed software before using those instructions. The white paper describes the product and its operating limits; it does not certify every capability against every historical firmware package.

</details>

<a id="1-overview"></a>
<table>
<tr>
<td width="66%" valign="top">
<strong>Localization for mobile equipment</strong><br><br>
V2 Pro combines an upward-looking camera, 2D LiDAR, IMU and onboard computing in one factory-calibrated module. It builds maps and supplies planar position (X, Y), heading and localization status to vehicle controllers and management systems.<br><br>
<img src="img/v2pro-localization-overview.jpeg" alt="V2 Pro module, vehicle position on a map, heading and localization status" width="650"><br><br>
The module provides localization. Vehicle motion control, goods identification and fleet applications remain responsibilities of the integrating system.
</td>
<td width="34%" valign="top">
<strong>Release status</strong><br><br>
<a id="latest-software"></a><a id="4-resources"></a>
<strong>Latest software · V1.3.0</strong><br>
2026-12-08 · <a href="releases/README.md#v1-3-0">Release Notes</a><br><br>
<strong>Device update packages</strong><br>
<a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.3.0/rob_0723.zip">Web Frontend</a> + <a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.3.0/hontai_1.3.0_99aaa_261014A1014_144242_md56e735.zip">Algorithm (Body)</a><br>
Update as a matching pair.<br><br>
<strong>Latest white paper</strong><br>
<code>V1.1</code> · 2026-10-22<br>
<a href="downloads/knowledge-community/v2pro-whitepaper-v1.1/MRDVS_V2Pro_White_Paper_v1_1.pdf">English White Paper</a><br><br>
<a href="#user-content-software-update-history"><strong>View software history ↑</strong></a><br>
<a href="#user-content-document-update-history">View document history ↑</a>
</td>
</tr>
</table>

## Start here

**New setup:** follow steps 1–5. **Existing installation:** check Release status and the version histories above before updating.

<p align="center"><img src="img/v2pro-deployment-workflow.jpeg" alt="Core deployment workflow: mount and power, configure, build the map, then localize" width="640"></p>

<table>
<thead><tr><th width="210" align="left">Step</th><th width="490" align="left">What to do</th><th width="220" align="left">Guide</th></tr></thead>
<tbody>
<tr>
<td><a id="1-check-product-fit"></a><strong>1. Check product fit</strong></td>
<td>Confirm the indoor route, mounting space, sensor views, power and positioning requirements.</td>
<td><a href="downloads/knowledge-community/v2pro-whitepaper-v1.1/MRDVS_V2Pro_White_Paper_v1_1.pdf">White Paper</a></td>
</tr>
<tr>
<td><a id="2-mount-power-and-connect"></a><strong>2. Mount &amp; connect</strong></td>
<td>Mount level, connect power and Ethernet, set the network, then open the device's web interface.</td>
<td><a href="Document/First-Time%20Setup%20%26%20Mapping%20Guide.md">Setup &amp; Mapping</a></td>
</tr>
<tr>
<td><a id="check-versions-and-update-if-needed"></a><a id="3-check-versions-and-update-if-needed"></a><strong>3. Check versions</strong></td>
<td>Check Body, Frontend and embedded firmware. Use the matching Frontend + Body pair in Release status if an update is needed.<br><br>
<strong>Other firmware — only when required:</strong><br>
<a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.2.0/V2Pro-update-V1.1.2_260609.bin">Historical Hardware Patch</a> — retained from V1.2.0; not part of the V1.3.0 delivery. Apply only when directed for the installed device.<br>
<a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.3.0/V2_firmware_update_261027_V1.1.2.bin">Integrated Firmware</a> — follow the release instructions if the Web Front-End upgrade option is missing.</td>
<td><a href="Document/Firmware%20Upgrade%20%26%20Device%20IP%20Modification.md">Upgrade Guide</a></td>
</tr>
<tr>
<td><a id="4-map-and-validate-localization"></a><strong>4. Map &amp; validate</strong></td>
<td>Create and save a map, initialize position and heading, then validate the route. Check localization status and timestamps.</td>
<td><a href="Document/First-Time%20Setup%20%26%20Mapping%20Guide.md">Setup &amp; Mapping</a></td>
</tr>
<tr>
<td><a id="5-integrate-with-your-system"></a><strong>5. Integrate</strong></td>
<td>Choose a protocol or SDK and verify pose, heading, localization status and timestamps in your application.</td>
<td><a href="#user-content-integration">Interfaces &amp; SDKs ↓</a></td>
</tr>
</tbody>
</table>

> **Upgrade rule:** These are device updates, not PC installers or four mandatory installation steps. Use a matching Frontend + Body pair and verify both versions after upgrading.

<a id="6-documentation"></a><a id="integration"></a><a id="tools-and-integration-downloads"></a>
## Tools and integration

Use only the resources required for your task. Normal setup and mapping use the device's web interface.

<table>
<thead><tr><th width="210" align="left">Task</th><th width="490" align="left">Resource</th><th width="220" align="left">When to use</th></tr></thead>
<tbody>
<tr>
<td><strong>Firmware / device IP</strong></td>
<td>LxCameraViewer · <a href="https://github.com/Lanxin-MRDVS/CameraSDK/releases/download/SDK-V2.4.60/MRDVS-2.4.60.260126-windows-installer.exe">Windows</a> · <a href="https://github.com/Lanxin-MRDVS/CameraSDK/releases/download/SDK-V2.4.60/LxCameraViewer-ubuntu20-viewer.tar.gz">Ubuntu</a></td>
<td>As directed in step 3 or for device-IP configuration</td>
</tr>
<tr>
<td><strong>QR relocalization</strong></td>
<td><a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.2.0/V2Pro_QRcode_tags.zip">QR Templates</a> · <a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/Relocalization-QR-Code-Deployment">Deployment Guide</a></td>
<td>Optional in step 4; register codes in the current map</td>
</tr>
<tr>
<td><strong>Protocol integration</strong></td>
<td><a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/V2-Pro-HTTP-Communication-Protocol">HTTP</a> · <a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/V2-Pro-MQTT-communication-protocal">MQTT</a> · <a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/V2-Pro-UDP-Communication-Protocol">UDP</a></td>
<td>Step 5 · choose your interface</td>
</tr>
<tr>
<td><strong>ROS 1 integration</strong></td>
<td><a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/V2-Pro-ROS1-Interface">Interface Guide</a> · <a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.3.0/ros1.zip">SDK Package</a></td>
<td>Step 5 · ROS 1 systems</td>
</tr>
<tr>
<td><strong>ROS 2 integration</strong></td>
<td><a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/V2-Pro-ROS2-Interface">Interface Guide</a> · <a href="https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/download/V2-Pro-V1.3.0/ros2.zip">SDK Package</a></td>
<td>Step 5 · ROS 2 systems</td>
</tr>
</tbody>
</table>

<details>
<summary><strong>Product reference</strong> · capabilities, applications and operating limits</summary>

<a id="product-reference"></a>

<a id="5-system-highlights"></a>
### Capabilities

| Capability | Application |
| --- | --- |
| Sensor fusion | Combines LiDAR, upward-looking vision and IMU to estimate position and heading onboard. |
| Mapping and extensions | Creates maps, extends existing coverage with overlapping mapping runs, and manages saved maps. |
| Relocalization | Initializes pose by registered QR code, vehicle-marker placement or position and heading entry. |
| Map reuse | Distributes an existing map to other vehicles, subject to mounting height and environmental requirements. |
| Optional external odometry | Accepts vehicle motion data when available; physical odometry is not mandatory for standalone localization. |
| System integration | Supplies pose, timestamps, localization status, map/device information and task feedback. |

<a id="2-key-applications"></a>
### Applications

V2 Pro supplies localization for AGVs, AMRs and material-handling vehicles in warehouses, production facilities and intralogistics. Customer systems can use the output for vehicle tracking, route analysis and digital-twin applications. Goods tracking additionally requires item identity and loading or unloading records.

<p align="center"><img src="img/v2pro-applications.jpeg" alt="Warehouse handling, production supply and intralogistics application scenes from the V2 Pro white paper" width="800"></p>

<a id="3-technical-specifications"></a>
### Key specifications and operating limits

The following values come from **White Paper V1.1 (2026-10-22)**, and apply when its installation, environmental and map requirements are met. Validate the delivered firmware and actual operating routes for the project.

| Parameter | Specification / condition |
| --- | --- |
| Localization output | Planar X, Y position, heading and localization status |
| Localization accuracy | 1–3 cm position error; ±1° heading error |
| Valid pose output | 20 Hz; output latency <20 ms. Update interval and latency are different measures. |
| Vehicle speed | Up to 15 km/h for localization; up to 3 km/h for mapping |
| Map creation | Up to 20,000 m² and 2,000 m cumulative travel per new mapping session; up to 5,000 m² per extension |
| Web map display | Up to 250,000 m² including extensions in the supplied web interface; this is not a limit on a user-developed map display frontend |
| Startup and relocalization | 40 s from power-on to localization; 4 s relocalization; 99% relocalization success rate |
| Localization availability | >99.9%; availability and relocalization success rate are distinct measures |
| Motion and QR limits | Approx. 30°/s maximum yaw rate; travel below 8 km/h through the QR detection area; QR detection range 10 m |
| Operating environment | Primarily indoor; brief outdoor sections require route-specific assessment |
| Camera | Upward-looking; 1–15 m to overhead features; 108° × 57° field of view (±3°) |
| LiDAR | 270° scan; 15 m range at 10% reflectivity / 40 m at 90% reflectivity |
| Connectivity | 100 Mbit/s Ethernet; 2.4 GHz Wi-Fi; CANopen; 2 digital inputs and 2 digital outputs |
| Power and enclosure | 24 V DC / 3 A supply; 19.2–28.8 V input; IP54; −20 to 60 °C operation |
| Size and weight | 146.5 × 66.3 × 89.4 mm; approximately 543 g |

Keep the camera and LiDAR views clear and mount the module level on a rigid structure. Avoid long, feature-poor routes and prolonged direct sunlight on the camera. Reusing a map after a small mounting-height change requires a difference of no more than 50 cm and unchanged surrounding LiDAR features. Use a separate map for each floor.

Start and finish each map extension in the existing mapped area and re-enter it as often as practical. Export a map backup before mapping. After manually applying a new map, restart the program, wait about 30 seconds and relocalize. A recognized mapped QR tag automatically selects its associated map and restores localization without a manual restart. QR tags must be registered, fully visible and printed at original size with a toner-based laser printer; no two tags may appear in the camera view at the same time.

Coordinates alone do not establish valid localization: check localization status and timestamps. The module continues computing onboard, so communication loss and localization failure are different conditions. Full performance definitions and limits are in the [White Paper](downloads/knowledge-community/v2pro-whitepaper-v1.1/MRDVS_V2Pro_White_Paper_v1_1.pdf).

</details>

## Repository layout

```text
Document/   Archived English white paper, existing guides and documentation index
downloads/knowledge-community/   Current product white paper and reference PDFs
img/        Existing images and shared page visuals
releases/   One consolidated Release Notes file; binaries stay in GitHub Releases
README.md   Product overview, current downloads and collapsed version histories
```

[Documentation index](Document/README.md) · [Maintenance guide](Document/maintenance.md) · [All software Releases](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases)

<sub>Zhejiang MRDVS Technology Co., Ltd. · <a href="https://mrdvs.com/v2-pro-rtls-slam-solution">Product website</a></sub>
