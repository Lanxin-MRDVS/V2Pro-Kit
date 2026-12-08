# V2 Pro First-Time Setup & Mapping Guide


> Reviewed against [White Paper V2.1 (2026-12-08)](https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/main/downloads/knowledge-community/v2pro-whitepaper-v2.1/White%20Paper_Infrastructure-Free%20RTLS%20for%20AGVs%2C%20AMRs%20%26%20Beyond%20by%20MRDVS_v2.1_20261208%281%29.pdf) and [V1.3.0 packages](https://github.com/Lanxin-MRDVS/V2Pro-Kit/releases/tag/V2-Pro-V1.3.0) on 2026-12-08. Existing screenshots illustrate an earlier frontend.

## Document Overview

This guide provides step-by-step instructions for the complete deployment and operational workflow of the V2 Pro device. It walks you through hardware setup, network configuration, map creation, and localization tasks.

## Firmware Upgrade Preparation

For optimal performance, ensure your product is running the latest firmware.  
For firmware upgrade procedures, please refer to:

https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/main/Document/Firmware%20Upgrade%20%26%20Device%20IP%20Modification.md

## Equipment Preparation and Setup

To complete the procedures in this guide, ensure you have the following items:

1. **V2 Pro Device:** Pre-installed on the vehicle roof.
2. **Power Supply for the V2 Pro:** Direct to vehicle 24V DC or external portable supply.
3. **Computer:** A laptop with an Ethernet port and a web browser (e.g., Chrome, Edge, Firefox). No specific operating system is required. This computer is used to establish a temporary direct Ethernet connection with the V2 Pro for initial setup and mapping via the web interface. After setup, the V2 Pro operates continuously when integrated with the vehicle or fleet management system.
4. **Ethernet Cable:** for temporary connection between the V2 Pro device and the computer.

## 1. Initial Power-up and Connection

### 1.1 Power Connection and Status Verification

1. Connect the provided power supply to the V2 Pro device, following the specific wiring identification detailed in the Hardware Datasheet of Appendix A.

2. Observe the device status indicator:

   - **Blue power indicator flashes slowly** → Device powered on normally
   - **No illumination** → Check wiring, and power specifications

<p align="center">
  
<img length=50% width=50% src="https://pub-7b25325ec91643989210e56dc1a181a4.r2.dev/v2pro_wp/c-1-1.png" />
<br><em>Figure 1: Power connection and status indicator</em></p>

### 1.2 Network Connection and PC Configuration

1. Physical Connection:

    Directly connect the V2 Pro to your computer via an Ethernet cable.

2. Computer Network Configuration:

    **Note:** The V2 Pro's default IP is 192.168.100.201. Ensure that your computer's firewall is temporarily disabled.

    **Set a Static IP on Your Computer:**

   - IP Address: 192.168.100.XXX (XXX is any number from 2-254, except 201)
   - Subnet Mask: 255.255.255.0
   - Default Gateway: 192.168.100.1

<p align="center">
<img length=50% width=50% src="https://pub-7b25325ec91643989210e56dc1a181a4.r2.dev/v2pro_wp/c-2-1.jpeg" />
<br><em>Figure 2: Computer network configuration</em></p>


3. Modify Device IP Address (if needed)  
    If the device IP address needs to be modified, this can be done using the GUI tool. For detailed steps, refer to:
    https://github.com/Lanxin-MRDVS/V2Pro-Kit/blob/main/Document/Firmware%20Upgrade%20%26%20Device%20IP%20Modification.md


## 2. Web Portal Interface Overview

To access the Web Portal, open your web browser and enter http://192.168.100.201:9998.

**Interface Function Description:**

<p align="center">
<img src="https://github.com/user-attachments/assets/1424aa2c-e208-471b-be2e-92c76b509507" />
<br><em>Figure 3: Interface Overview</em></p>


<div align="center">

| Panel | UI Element / Feature | Description |
| :--- | :--- | :--- |
| **Menu Bar**<br>*(red box)* | Start Mapping | Launch mapping function |
| | Relocate | Perform relocalization operation |
| | Map Management | Map management interface |
| | Parameter Config | Configure system parameters |
| | Log Export | Export system logs |
| | Extrinsic Calibration | Perform extrinsic calibration |
| | Firmware Update | Update camera firmware |
| | Choose the PROG | Select the running device |
| | Restart the PROG | Restart the current device |
| | Version Info | Display software version information |
| **Central Panel**<br>*(blue box)* | 2D Contour Map | Displays the loaded 2D contour map |
| | Positioning Indicator | Shows the real-time positioning indicator of the localization module |
| | Infrared Video Feed | Displays the real-time infrared video feed from the ceiling |
| **Status Panel**<br>*(yellow box)* | Vehicle Coordinates | Displays real-time vehicle position coordinates (X, Y) |
| | Mouse Coordinates | Displays mouse coordinates on the map |
| **Right Panel**<br>*(green box)* | Ceiling-forward Camera | Displays the ceiling-forward camera image |
</div>

## 3. Creating a Map

A new mapping session covers 20,000 m² and 2,000 m of travel. V2.1 specifies single-map capacity above 100,000 m² and total stored-map area above 1,000,000 m², limited by storage space; these capacities are distinct from one mapping session. Before issuing an incremental-mapping command, complete relocalization on the existing map. Extend coverage with overlapping runs that reconnect with it. The web interface supports cancelling new-map and incremental-mapping tasks. Export a map backup before starting. Once capture begins, communication may be disconnected while the module remains powered; reconnect to end capture.

After manually applying a new map, restart the program, wait about 30 seconds, relocalize, and verify position and heading. A mapped QR tag automatically selects its associated map and relocalizes without a manual restart.


### 3.1 Start Mapping

Click the **[Start Mapping]** button in the red menu bar as shown in Figure 4, the system will enter mapping preparation state.

<p align="center">
<img alt="Screenshot from 2026-07-02 18-46-30" src="https://github.com/user-attachments/assets/11f95a79-0507-4049-8942-6e2ec25ba8cc" />
<br><em>Figure 4: Map creation </em></p>


### 3.2 Enter a Map Name

**Naming Rules:**

- Allowed: Letters (a-z, A-Z), numbers (0-9), underscore (_)
- **Prohibited:** Starting with numbers, special characters, spaces
- Examples: Warehouse_Aisle_01, Production_Line_B

### 3.3 Mapping Interface

Once you enter the mapping interface, you will see:

- Real-time laser contour display
- A mapping progress indicator

### 3.4 Mapping Best Practices

1. **Pre-planning:**

   - Plan a driving path covering the entire operational area before starting
   - Ensure the path covers all areas where the vehicle will actually operate
   
   **Note:** For warehouses larger than 5,000 m², we strongly recommend first driving along the perimeter of the facility, then systematically covering the internal aisles in sequence.

2. **Driving Best Practices:**

   - Low Constant Speed: Maintain steady speed of approximately 0.5 m/s
   - Straight-line Driving: Move in straight lines as much as possible
   - Right-angle Turns: Maintain 90-degree angles during turns
   - Turning in Narrow Aisles (about 2 m wide): Avoid driving to the very end of a narrow aisle before turning. Leave a distance of at least 1.5 meters from the end point and turn at a slow speed to ensure stable localization.

<div align="center">

| Parameter | Limit | Description |
| --- | --- | --- |
| Maximum Linear Speed | ≤ 0.5 m/s | Straight motion speed limit |
| Maximum Angular Speed | ≤ 20 °/s | Rotation speed limit |
| Recommended Mapping Speed | ≈ 0.2 m/s | For optimal map quality |

</div>


3. **Coverage Strategy:**

   - Overlap Requirement: Maintain approximately **1/3 image overlap area between parallel paths**
   - Spacing Requirement: Maintain approximately a **2-meter distance** between parallel paths
   - Complete Coverage: Ensure all operational areas are scanned

4. **Behaviors to Avoid:**

   - Random jitter or sudden direction changes
   - Repeated scanning of same area
   - High-speed driving or sharp turns
   - Omitting critical areas


### 3.5 End Mapping

To complete the mapping process, Click the [End Mapping] button after the vehicle has scanned the entire operational area. The system will then automatically process the data; the processing time is proportional to the size of the mapped area (large areas may take several minutes). Do not power off or operate the device during this period.

<p align="center">
<img alt="Screenshot from 2026-07-02 18-47-53" src="https://github.com/user-attachments/assets/16e5f316-e029-47fd-b506-ec6eb92e296c" />
<br><em>Figure 5: End mapping </em></p>

The mapping process indicator will be displayed at the top of the screen, showing the progress of map generation using camera data during the [Start Mapping] phase.


<p align="center">
<img alt="Screenshot from 2026-07-02 18-47-53" src="https://github.com/user-attachments/assets/05478c8c-4727-4a65-94a3-1245e7061f10 " />
<br><em>Figure 6: Mapping indicators </em></p>


## 4. Map Management

### 4.1 Local Map

1. **Apply Map:**

    In the local map interface, click **[Apply]** to activate the selected map.

<p align="center">
<img alt="Screenshot from 2026-07-02 18-47-53" src="https://github.com/user-attachments/assets/d1fe1563-dd00-4dad-88fd-247c31e733e8" />
<br><em>Figure 7: Map management </em></p>

2. **Reboot Required:**

- **Critical Step:** After clicking "Apply", you must reboot the V2 Pro device for the new map to take effect. Reboot can be performed via power cycle or software reboot by clicking [Restart the PROG].

    Failure to reboot will result in: re-localization failure, positioning errors, and unstable behavior.

3. **Other Operations:**

   - Export: Export the currently active map for backup.
   - Delete: Remove map files from the device.

## 5. Relocalization Operation



### 5.1 Start Relocalization

Click the **[Relocate]** button in the menu bar, the system enters relocalization mode.

<p align="center">
<img alt="Screenshot from 2026-07-02 18-48-55" src="https://github.com/user-attachments/assets/42f48723-6556-42e4-8560-245609c19a3a" />
<br><em>Figure 8: Relocalization </em></p>

### 5.2 Perform Relocalization

1. Automatic Relocalization:

Once started, the module automatically registers real-time LiDAR point clouds with map contours.

Note: This function only works if the position of the device remains the same as before the power was shut down.

2. Manual Relocalization:

If the position of the device changed while the system was powered off, or automatic matching fails, drag on the map to specify an approximate position and orientation. The system uses this as the initial estimate for precise positioning.

3. Status Indicators:

   - The positioning status returns to normal, and the vehicle icon is displayed correctly on the map, as shown in Figure 10.
   - If relocalization fails, a "Positioning timeout" error appears, as shown in Figure 9. 

<p align="center">
<img alt="Screenshot from 2026-07-02 18-48-55" src="https://github.com/user-attachments/assets/8c6a4ada-b45a-4dfc-9bfe-5112dd03424e " />
<br><em>Figure 9: Positioning timeout example </em></p>

<p align="center">
<img alt="Screenshot from 2026-07-02 18-48-55" src="https://github.com/user-attachments/assets/8a699736-8a27-4905-acf7-cd91dddf4a59 " />
<br><em>Figure 10: Relocalization successful </em></p>


   
### 5.3 Relocalization Tips

- Choose Feature-Rich Areas: Higher success rate in areas with distinct features like racks, corners.
- Avoid Open Areas: Relocalization is difficult in feature-sparse, open environments.
- Multiple Attempts: If unsuccessful, try relocalization at different positions.


## 6. Advanced Configuration & Feature Deployment

### 6.1 Network Configuration




1. **Wi-Fi Setup:** By configuring the device's network settings, usually during the first-time setup, the device will be able to connect to the local Wi-Fi. After that, you can access the device control platform via our Web Portal and control the device remotely, if your PC is in the same subnet.

    Access: Click “Parameter Config” → “On-Site Config” → “Wi-Fi”

    Note: After configuration, click [save] and [Restart PROG] to restart the device system.


    **For Dynamic IP (DHCP):**

   - Set [WIFI_Name] and [WIFI_Password].
   - Set [Subnet Mask] to 24.


   <p align="center">
   <img alt="Screenshot from 2026-07-02 18-48-55" src="https://github.com/user-attachments/assets/04f5349b-c8c0-45d3-87f6-2ed58e8055f9 " />
   <br><em>Figure 11: Dynamic IP configuration </em></p>


    **For Static IP:**

   - [IP address]: Enter the fixed IP address.
   - [Gateway]: Enter the network gateway.
   - [Static]: Must be set to “yes”.


   <p align="center">
   <img alt="Screenshot from 2026-07-02 18-48-55" src="https://github.com/user-attachments/assets/69ebf422-93b7-4b9c-b3ff-f0d237276238 " />
   <br><em>Figure 12: Static IP configuration </em></p>


2. **Wired Ethernet Setup:** To access the Web Portal and control the V2 Pro via Ethernet, simply connect the device to your computer using an Ethernet cable. Next, change your computer's IP address so it is on the same subnet, and then open the Web Portal.

   - Default IP: 192.168.100.201
   - Computer IP must be in the same subnet (e.g., 192.168.100.10).


### 6.2 Communication Protocol Configuration

#### UDP Output Configuration

This function is used to establish a UDP connection between the V2 Pro and the data receiving device. The [portName] refers to the IP address of the receiving device, while [portCode] represents the UDP port number used to receive packets. The [initParam] and [odomType] parameters can be left as default. The UDP packet contains data such as the device's X and Y coordinates, speed, and heading.


Access: Click “Parameter Config” → “Robot Config” → “Driver”

- portName: IP address of the system receiving pose data.
- portCode: UDP port number for communication.

<p align="center">
   <img alt="Screenshot from 2026-07-02 18-48-55" src="https://github.com/user-attachments/assets/4f4a0a26-973a-43b2-b5d8-81427f49112a " />
   <br><em>Figure 13: UDP connection configuration </em></p>



## 7 Relocalization QR Code Deployment

For detailed relocalization QR Code deployment Instructions, please refer to: https://github.com/Lanxin-MRDVS/V2Pro-Kit/wiki/Relocalization-QR-Code-Deployment

**Note:** It is suggested to complete QR code deployment before mapping, ensuring tags are within the camera's FOV and meet size requirements. For the AprilTag system, tag family 36H11 is recommended.



## 8. Operational FAQs & Troubleshooting

### Q: What if the vehicle is moved during power-off (e.g., towed to a different location)? How does the system recover positioning in that case?

**A:** If the vehicle is moved while powered down, the system no longer has a valid last known position. However, the preferred approach is to avoid losing position in the first place.

Therefore, it is strongly recommended to provide a continuous power supply from the forklift. In this case, even if the vehicle is turned off (ignition off), the localization device remains powered, reducing interruptions caused by power loss; localization validity must still be monitored. If a continuous power supply from the forklift is not available, consider integrating a battery bank to provide continuous power to the device.
If continuous power is truly not feasible, the following re-localization solutions are available:

Option 1: Visual QR-Code Re-localization
This is the fastest and most reliable method for recovering position after power loss. AprilTag QR codes can be deployed on ceilings, walls, or columns. If the vehicle is moved while off (e.g., towed to a new bay), simply drive it to any pre-deployed QR code in the facility. The onboard camera will scan the code, and the system will re-establish its exact position in approximately 0.2 seconds after QR-code detection under suitable detection conditions. This is separate from the approximately 40-second power-on-to-first-localization time.
Additionally, QR codes can be placed at the vehicle charging station or parking area. In this case, the system will automatically re-localize each time the device is powered on.

Option 2: Manual Map-Based Re-localization
Drive the vehicle to a position with distinct features on the map (e.g., rack corners, pillars, or fixed equipment). Then, drag and drop the displayed vehicle position onto this feature location (position accuracy within 50 cm is acceptable). Use the right mouse button to rotate the direction to the correct orientation (within 30 degrees is acceptable). Manually select the corresponding feature location on the map via the operation interface, and the system will restore its position.

### Q: What are the environmental limitations regarding lighting, vibration, and occlusion? 

**A:** For Lighting: The ceiling-facing IR camera, equipped with 8 built-in IR emitters, ensures stable operation in total darkness, normal indoor lighting, or complex conditions (including intense indoor illumination and large-area window glare);
For Vibration & Occlusion: Industrial-grade mechanical design withstands typical forklift/AGV vibrations. For extreme vibration environments, mounting via shock-absorbing brackets is recommended.

### Q: Does the system suffer from positioning drift over time or distance?

**A:** Localization is estimated relative to a stored map, but drift or invalid localization can still occur. Wheel slip can make vehicle odometry and LiDAR odometry disagree; feature-poor environments, structural changes, sensor obstruction and prolonged direct sunlight also require assessment. Check localization status and pose timestamps, not coordinates alone.

### Q: Will layout changes require re-mapping? 

**A:** We suggest mapping before placing bulk storage (e.g., ground stacks) and goods in fast-changing storage areas - especially bulk storage zones. Our Fusion-SLAM™ RTLS solution primarily uses fixed environmental features (e.g., pillars, ceiling lights, pipes, or wall ribs) for localization. Once mapping is complete, subsequent changes to bulk storage goods (e.g., additions/removals) do not require re-mapping.

### Q: Do I need to re-map if the vehicle model (especially with different height) is changed?

**A:** Re-mapping is recommended when changing vehicle models: roof height, mounting geometry and structural occlusion can change the camera view and LiDAR-visible features. Before reusing a map, confirm mounting height (Z), orientation and surrounding LiDAR-visible features with MRDVS. Separate mapping may be required when mounting or environmental differences are significant.

### Q: Is separate mapping required for different floors? 

**A:** We recommend creating a dedicated map for each floor. While layouts may appear similar, differences in ceiling structures, pillar placements, and other fixed features exist. Given that floor-specific mapping ensures optimal positioning accuracy and the process is straightforward, we recommend it for each floor.
Additionally, by placing distinct QR codes at floor transition points, vehicles can automatically load the correct map upon entry, enabling seamless multi-floor operation.

### Q: We are testing the V2 Pro in a narrow aisle (about 2 m wide) with very few ceiling features. The vehicle is driven roughly in the center, but we notice that rotation is not smooth even at a slow angular speed. What could be the cause and how can we improve performance?

**A:** For narrow aisles (less than 2 m wide) with sparse overhead features such as in office demonstration environments, we recommend using a special firmware version for optimal performance. Here’s why:

To reduce noise and prevent self-detection of the vehicle body, the standard V2 Pro firmware filters out LiDAR points within 1.5 m by default. In narrow aisles, especially during turns near corners, the sidewalls may fall partially or entirely inside this filtered zone. This can significantly reduce the number of usable features for localization, leading to tracking instability.

To address this, we offer a customized firmware version that reduces or disables the 1.5 m filtering range. This retains more wall data in confined spaces, thereby improving stability during rotations and cornering.

### Q: Does the system require a network to function?
**A:** Localization runs onboard. A communication outage alone does not mean localization has failed. A working communication link is needed to deliver live positioning data to the vehicle controller or fleet system. The system supports multiple connection methods to suit different deployment environments:

Ethernet (wired): The primary and recommended interface for maximum reliability and bandwidth.

Wi-Fi (wireless): Integrated Wi-Fi support provides flexibility where cabling is impractical. The device includes a standard antenna port for external Wi-Fi antenna connectivity. For Wi-Fi configuration steps, refer to our GitHub documentation.
5G integration may be considered in future releases, depending on the actual operational needs and the necessity of wide-area mobility or Wi-Fi-absent environments. One key factor is that 5G/LTE frequency bands and channel configurations vary significantly across different regions. 

### Q: What should I do if I cannot connect to the V2 Pro via WLAN?

**A:** This issue is typically caused by a network routing conflict, especially in environments with multiple subnets.

![Image placeholder: WLAN connection issue](https://pub-7b25325ec91643989210e56dc1a181a4.r2.dev/v2pro_wp/c-13-1.png)

Root Cause:  
The following troubleshooting example assumes a device configured on the 192.168.0.X subnet; it is not a second factory-default IP specification. If a client device (e.g., a PC) is on a different subnet (e.g., 192.168.2.X), the connection may fail due to incorrect routing table configuration.

Important Note:

- Devices within the same subnet (e.g., 192.168.0.X) can connect to the V2 Pro without any issues.
- The problem only occurs when crossing different subnets without proper routing.

Solution:  
Modify the Ethernet interface (eth0) IP configuration on the client side by removing the default gateway or adjusting the routing table to ensure proper communication across subnets.

Example:  
If your PC is on 192.168.2.X and you need to connect to a V2 Pro on 192.168.0.201:

- Either temporarily change your PC's IP to the same subnet (e.g., 192.168.0.X)
- Or add a static route to route traffic to 192.168.0.X via the appropriate gateway

### Q: How to reconfigure the date/time if the camera display shows an incorrect timestamp (e.g., from the previous month)?

**A:** The HTTP API is available for time synchronization.

![Image placeholder: HTTP API time synchronization](https://pub-7b25325ec91643989210e56dc1a181a4.r2.dev/v2pro_wp/c-14-1.png)

For ROS, a clock synchronization program is currently under development and will be made available in a future release.


### Q: Can we use LTE during the V2 PRO testing period?

**A:** Regarding LTE network support: Due to the complex and costly certification requirements, the V2 Pro is confirmed not to include an internal LTE module for now.

For your immediate testing and demonstration needs, we recommend the following reliable workaround:

Recommended Setup: Use a Mobile Hotspot

1. Enable the personal hotspot (Wi-Fi tethering) function on your mobile phone.
2. Connect both the V2 Pro unit and your host computer to this phone hotspot.
3. This setup provides instant internet access, enabling full functionality for testing and demos without needing to access or modify the customer's existing enterprise Wi-Fi infrastructure.

---

<p align="center">
  <sub><em>Content reviewed: 2026-12-08; original interface screenshots retained</em></sub><br>
  <sub><em>Hangzhou Lanxin Technology Co., Ltd. & MRDVS Co., Ltd.</em></sub><br>
  <sub><em>All Rights Reserved.</em></sub>
</p>
