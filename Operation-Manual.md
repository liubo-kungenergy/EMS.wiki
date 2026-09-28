# EMS Energy Management System Operation Manual

EMS (Energy Management System) is used for real-time monitoring, data acquisition, operation strategy management, device configuration, and system maintenance of industrial and commercial energy storage stations. This manual is intended for operation, maintenance, and system management personnel, and explains the functions and basic operating procedures of the main pages in the browser.

> [!NOTE]
> This manual is compiled based on the current system pages and covers the five top-level menus: "Home," "Operation," "Data," "Configuration," and "System." The actual page names, fields, and functions are subject to the version deployed on site.

## Table of Contents

- [1. System Overview](#1-system-overview)
- [2. Quick Start](#2-quick-start)
- [3. Home](#3-home)
- [4. Operation Management](#4-operation-management)
- [5. Data Management](#5-data-management)
- [6. Configuration Management](#6-configuration-management)
- [7. System Management](#7-system-management)
- [8. Troubleshooting](#8-troubleshooting)
- [9. Operational Safety Requirements](#9-operational-safety-requirements)
- [10. Appendix](#10-appendix)
- [11. Document Maintenance](#11-document-maintenance)

## 1. System Overview

### 1.1 Scope

This manual applies to daily monitoring and configuration operations performed by accessing the EMS host through a browser. Its main contents include:

- Logging in to the system and understanding the overall page layout.
- Viewing the home page overview, real-time power, basic information, and charge/discharge energy.
- Viewing device monitoring, operation strategies, and data acquisition information.
- Checking channel messages, historical data, and communication status.
- Configuring acquisition RTUs, models, strategies, and display pages.
- Viewing system performance, logs, and process status.
- Handling common communication, login, and data exceptions.

### 1.2 Functional Modules

| Top-level Menu | Main Functions |
| ---- | -------------------------- |
| Home | View the system structure, real-time power, project summary, real-time signals, and charge/discharge energy |
| Operation | View device monitoring information; view or configure operation strategies |
| Data | View real-time data, historical data, channel messages, and communication statistics |
| Configuration | Configure acquisition, forwarding, calculated points, models, strategies, and home page display |
| System | View system information, performance, logs, and processes; perform maintenance operations |

### 1.3 Access Method

Access the following address in a browser:

```text
http://<EMS host IP>:38080/
```

Example:

```text
http://198.120.0.11:38080/
```

## 2. Quick Start

### 2.1 Login

1. Open a browser and access `http://<EMS host IP>:38080/`.
2. Enter the user name and password on the login page.
3. Click "Login."
4. After a successful login, you enter the "Home" page.

Example of the page address after login:

```text
http://198.120.0.11:38080/main/dashboard/index
```

The user menu in the upper-right corner allows you to "Log out," and the language menu allows you to switch between Chinese and English.

> [!WARNING]
> When logging in remotely or over a slow network, the first login may take a long time. Do not click the login button repeatedly, or a "user already logged in" message may appear.

### 2.2 Overall Page Layout

The system uses a layout with a left-side menu, a top toolbar, and a right-side content area:

| Area | Description |
| ----- | ---------------------- |
| Left menu | The top-level menus include "Home," "Operation," "Data," "Configuration," and "System" |
| Top toolbar | Displays the current page name, language switch, and user menu |
| Content area | Displays the monitoring, query, or configuration content of the selected page |
| Sidebar button | Collapses or expands the left menu |

## 3. Home

The home page is used to view the overall operation status of the system. The parameters displayed on the home page are all configurable; for details, see [Display Configuration](#65-display-configuration).

<p align="center" style="text-align: center;">
  <img src="image/dashboard-overview.png" alt="EMS home page overall layout">
  <strong>Figure 1: EMS home page overall layout</strong>
</p>

### 3.1 Real-time Overview

| Area | Description |
| ---- | ------------------------------------- |
| Monitoring data | Displays the current system structure and real-time power data; different configurations display different devices |
| Real-time power | Displays real-time data such as energy storage charge/discharge power, PV generation power, and load power, and allows historical data to be viewed by day |
| Basic information | Displays summary information about the current project; the content can be customized |
| Real-time data | Displays custom signals or telemetry in the form of indicator lamps; abnormal state changes, thresholds, and colors can be configured |
| Charge/discharge energy | Displays the charge and discharge energy for a specified date, or other custom statistics |

> [!Note]
> The home page is mainly for viewing; parameters are not modified there.
> If some indicators show `nan` or `--`, the data is undefined or has not been collected.
> If no data is available, check "Data Acquisition," "Channel Messages," and "Log Monitoring" in that order.
> The historical data interval of real-time power is determined by the storage interval selected when configuring the point table.
## 4. Operation Management

### 4.1 Device Monitoring

The following figure shows the device monitoring page. Device monitoring provides a tree-style device view. Users can view the core information of each device. In addition, if control points are configured for a device, the device can be controlled here, which avoids the trouble of searching for measurement points one by one in the data point table.

<p align="center" style="text-align: center;">
  <img src="image/device_monitor.png" alt="Device monitoring">
  <strong>Figure 2: Device monitoring</strong>
</p>

> [!WARNING]
> Ordinary operators should only view the page; it is not recommended to directly execute remote control, remote adjustment, or parameter delivery from the device monitoring page. Operations involving device start/stop, power delivery, or SOC limit modification must be authorized by the person in charge of operations.

### 4.2 Operation Strategy

Operation strategy provides activation and deactivation of strategies and viewing of strategy parameters. It is a supplement to the strategy configuration function and is intended for operators.

> [!IMPORTANT]
> "Activated" or "Not activated" indicates whether a strategy currently participates in operation. Modifying strategy parameters directly affects control results; before modification, the parameter range, on-site conditions, and authorization requirements must be confirmed.

## 5. Data Management

Data management mainly provides viewing of real-time messages, channel status statistics, and background real-time data. It gives users a unified interface to view the current system communication and data status.

### 5.1 Data Acquisition

As shown in the following figure, by selecting the corresponding RTU and Device, you can view the acquired data of the corresponding Device. It should be noted that the currently displayed acquired data values are "processed data" rather than "raw data."
All data has been processed, for example, the K and B values of telemetry, whether telesignalling should be inverted, and so on. Raw data viewing is also provided. Users can compare processed data with raw data to understand the configuration and the current data processing situation.

<p align="center" style="text-align: center;">
  <img src="image/data-collection-overview.png" alt="Data acquisition page">
  <strong>Figure 2: Data acquisition page</strong>
</p>

### 5.2 Channel Messages

The function of channel messages is to view messages, providing convenience for users to debug and troubleshoot problems. It also provides a statistics view of the current channel.

<p align="center" style="text-align: center;">
  <img src="image/channel-message-listener.png" alt="Channel message listening page">
  <strong>Figure 3: Channel message listening page</strong>
</p>

<p align="center" style="text-align: center;">
  <img src="image/channel-message-detail.png" alt="Channel message details">
  <br><strong>Figure 4: Channel statistics page</strong>
</p>

> [!WARNING]
> "Restart channel" should be performed within a maintenance window. Before the operation, confirm that it will not affect ongoing communication and control services.

## 6. Configuration Management

The Configuration menu involves parameter writing and operation strategy changes. Before modification, confirm the "parameter enable" status, maintenance permissions, on-site conditions, and parameter ranges.

> [!WARNING]
> Configuration operations may directly affect device communication, control logic, and operation results. Without authorization, do not modify the acquisition protocol, device address, strategy parameters, SOC limits, or system upgrade-related configurations.

### 6.1 Acquisition Configuration

#### 6.1.1 Data Model

Acquisition devices are organized according to the following hierarchy:

```text
RTU > Device > measurement point
```

- One RTU can contain multiple Devices.
- Each Device can contain six types of measurement points.
- There are several RTU types; the type is used to distinguish purposes such as acquisition, forwarding, calculation, strategy output, and system information.

**The RTU types are described below:**

| Type | Description |
| -------- |:------------------ |
| Acquisition RTU | Collects on-site device data downward |
| Forwarding RTU | Forwards data to external systems |
| Calculated-value RTU | Performs data synthesis on existing data |
| AGC-RTU | Outputs the current strategy parameters |
| System information RTU | Outputs system information such as CPU usage and memory |

The Device under an RTU is mainly used for device container management, and generally requires configuring the device name and address.

**Six data types:**

| Type | Description |
| --- | ------------------------ |
| Telemetry | Analog data |
| Telesignalling | Signal (status) data |
| Telecounting | Pulse data, mainly for cumulative data such as electricity and water consumption |
| Telecontrol | Control operations on telesignalling data |
| Teleadjustment | Control operations on telemetry data |
| Attribute | String-type data, used to represent content that the above types cannot represent |

#### 6.2.2 Acquisition RTU Configuration

Acquisition configuration is used to configure data acquisition, forwarding, and calculated-value computation, and is one of the most important configuration items in the system. It is recommended to configure devices first and then protocols.

**1. Add an RTU**

1. Open "Acquisition Configuration."
2. Click the blue "Add" button.
3. Enter the RTU name.
4. Select "Acquisition" as the type.
5. Save the configuration.

<p align="center" style="text-align: center;">
  <img src="image/acquisition-rtu-add.png" alt="Add acquisition RTU">
  <strong>Figure 5: Add acquisition RTU</strong>
</p>

**2. Add a Device**

1. Click the ellipsis menu on the right side of the current RTU.
2. Enter the device name and device address.
3. Fill in `MqttDeviceID` as needed.
4. Save the device.

[!Tip]
In the Modbus protocol, the device address usually corresponds to the Modbus polling address. `MqttDeviceID` is used to locate the device during forwarding; generally it does not need to be filled in unless necessary.

<p align="center" style="text-align: center;">
  <img src="image/acquisition-device-add.png" alt="Add acquisition device">
  <strong>Figure 6: Add acquisition device</strong>
</p>

**3. Import the Point Table**

After the device is added, the six types of measurement point attributes are displayed on the right, and the point table can be imported.

1. Prepare an Excel point table file that meets the system template requirements.
2. Perform the import in the corresponding device or measurement point area.
3. After the import is complete, check the point table contents and make necessary fine adjustments and edits.

<p align="center" style="text-align: center;">
  <img src="image/acquisition-rtu-points.png" alt="Acquisition point table">
  <br>
  <strong>Figure 7: Acquisition point table</strong>
</p>

> [!NOTE]
> The system does not support adding measurement points one by one on the page, but it does support batch deletion. When the point table changes, modify the Excel point table first, then import it again.

For how to write the point table file and the meaning of its attributes, see [Appendix](#10-appendix).

**4. Configure the Communication Protocol**

1. Click the RTU name to enter the communication protocol configuration.
2. Configure the protocol separately for the link layer and the application layer.
3. Confirm that the device address, channel parameters, and application layer parameters match the site.
4. Click "Save" to write the configuration to the current database.

The system protocol uses layered configuration, similar in principle to TCP/IP layering:

| Protocol Layer | Example |
| ---- | ------------------------------- |
| Link layer | TCP Client/Server, serial port protocol, TCP wireless protocol |
| Application layer | Modbus, IEC 104, etc. |

Some Modbus protocols do not need a separately configured link layer, because the protocol itself already provides the underlying TCP function.

<p align="center" style="text-align: center;">
  <img src="image/acquisition-protocol-config.png" alt="Acquisition protocol configuration">
  <br>
  <strong>Figure 8: Acquisition protocol configuration</strong>
</p>

**5. Save and Verify**

1. Confirm that the RTU, device, point table, and protocol parameters have all been saved.
2. Check the current value, quality bit, and refresh time in "Data Acquisition."
3. Check communication messages and connection status in "Channel Messages."
4. Check the acquisition or communication process logs in "Log Monitoring."

#### 6.2.3 Forwarding RTU Configuration

The forwarding RTU is used to forward data to external systems. The protocols, channels, and forwarding points differ from project to project, and should be configured according to the on-site communication protocol.

**Procedure:**

1. Click the blue "Add" button.

2. Enter the RTU name.

3. Select "Forwarding" as the type.

4. Save the configuration.

The operation of adding a forwarding device is no different from adding a device under an acquisition RTU.

5. Click "Save" after modification.

> [!WARNING]
> Modifying the acquisition protocol, address, or channel parameters may cause communication interruption. Record the original values before saving, and confirm that the device address and protocol parameters match the site.

As shown in the following figure, a forwarding Device has no button for importing a point table; the import button becomes an add button. In other words, a forwarding Device can only take points from elsewhere and cannot create measurement points by itself.

<p align="center" style="text-align: center;">
  <img src="image/forwarding-rtu-01.png" alt="Forwarding RTU configuration example 1">
  <strong>Figure 9: Forwarding Device page</strong>
</p>

After clicking the add button, the dialog shown in the following figure appears. At this point, you can select measurement points according to each RTU and Device. Among the current type of measurement points, only the current type can be selected. For example, on the telemetry page, only the telemetry to be forwarded can be selected. If data of different types needs to be forwarded, for example converting telesignalling to telemetry, a calculation RTU can be used for the conversion. After selecting a measurement point, click the ">" button in the middle; the measurement point to be forwarded is then added to the forwarding Device.

<p align="center" style="text-align: center;">
  <img src="image/forwarding-rtu-05.png" alt="Forwarding RTU configuration example 5">
  <strong>Figure 13: Add measurement points to a forwarding RTU</strong>
</p>

After adding, the other operations are the same as in acquisition.
#### 6.2.4 Calculation RTU Configuration

The addition of a calculation RTU and Device is exactly the same as for a forwarding RTU, except that the type selected is calculation RTU.
In a calculation Device, after importing the point table, a "Formula Editor" button appears in the operation column, as shown in the following figure. Click the formula editor button to enter the formula editing screen for a single measurement point.

<p align="center" style="text-align: center;">
  <img src="image/forwarding-rtu-06.png" alt="Calculation RTU configuration example">
  <strong>Figure 14: Device configuration page under a calculation RTU</strong>
</p>

The calculation formula configuration is shown below; its configuration method is similar to that of a numerical editor. First, there is the calculation method of the calculation point. Calculation methods are divided into periodic calculation and triggered calculation. Periodic calculation means polling the calculation operator at fixed times and calculating at fixed times; the user can specify the calculation period, with a minimum interval of 1 second. The other is triggered calculation, which means calculation starts when a certain signal changes state; the trigger signal here is generally a telesignalling signal.
Variable definition is the addition of specific calculation variables; generally telesignalling, telemetry, telecounting, etc. can be selected. Attribute parameters are very special and cannot be used as calculation variables here. After adding calculation variables, edit the specific formula below according to the corresponding symbols such as x1 and x2 before each calculation variable. Formula editing supports conventional C language notation and conventional conditional judgments such as if, else, and for.
After editing the calculation formula, the calculation formula must be verified. Verification is very important; once an incorrect program is used, it will also cause other calculation formulas to fail. After verification succeeds, submit the calculation formula.

<p align="center" style="text-align: center;">
  <img src="image/forwarding-rtu-08.png" alt="Calculation RTU measurement point editing example">
  <strong>Figure 16: Configuration of a calculation formula</strong>
</p>

#### 6.2.4 AGC RTU Configuration

The configuration of the AGC RTU is basically as described above. The Device in AGC uses a point-adding strategy similar to that of the forwarding RTU, except that the points added are all parameters in the AGC strategy.

<p align="center" style="text-align: center;">
  <img src="image/forwarding-rtu-09.png" alt="AGC RTU configuration example">
  <br>
  <strong>Figure 17: Forwarding RTU configuration example 9</strong>
</p>

Adding points to a Device in AGC is similar to adding forwarding points; select and add, and no further details are given here.

<p align="center" style="text-align: center;">
  <img src="image/forwarding-rtu-10.png" alt="AGC RTU add measurement point example">
  <br>
  <strong>Figure 18: Forwarding RTU configuration example 10</strong>
</p>

### 6.3 Model Configuration

**Principle**

This EMS uses a custom model configuration method to map measurement points to the model, thereby ensuring the smooth implementation of the business.

The model is divided from top to bottom into:

Station -> Incoming line -> Transformer -> Specific device.

Among specific devices, there is a special type of device, the energy storage PCS. In actual operation, the PCS is an independent device, but in the model, due to business needs, the PCS is a special device, and the PCS here can contain BMS devices and water chillers. This is because in daily industrial and commercial energy storage systems, the electrical output of the entire cabinet generally uses the PCS as the output point, so in electrical modeling, the PCS needs to contain the BMS and the water chiller.

Each device has its own static parameters and dynamic parameters. Static parameters are the device's own characteristic data, such as the capacity of the main transformer, the manufacturer, and so on. Dynamic data is the operating data of the device, and generally needs to be bound to measurement points. For example, for the PCS, its power, power control point, operating status point, and so on need to be specified. For the current system, only by binding all its measurement points can the device model operate normally.

<p align="center" style="text-align: center;">
  <img src="image/model-config.png" alt="Model configuration page">
  <strong>Figure 19: Model configuration page</strong>
</p>

**Procedure:**

1. Select a station-level or device node in the left-side device tree.
2. View the node type and name on the right, for example `STATION / station`.
3. View or modify "Static parameters":

| Field | Description |
| ---- | -------- |
| Parameter name | Parameter identifier |
| Description | Description of the parameter's purpose |
| Data type | Parameter data type |
| Maximum value | Maximum allowed input value |
| Minimum value | Minimum allowed input value |
| Value | Current parameter value |

4. View "Dynamic parameters":

| Field | Description |
| ------- | ------- |
| Name | Dynamic parameter name |
| Description | Description of the parameter's purpose |
| Category | Parameter category |
| Bound point ID | Associated real-time point |

5. After modifying a parameter value, click "Submit" to save.

**Notes:**

- Before modification, confirm whether the parameter is a static parameter or a dynamic parameter, and whether it affects the AGC control logic.
- After modification, check the real-time values and logs, then confirm whether the related process needs to be restarted.
- If the edit function is unavailable, check the "parameter enable" status and maintenance permissions.

### 6.4 Strategy Configuration

**Principle**

In this EMS, all strategies exist in the form of plug-ins. Each strategy has the following characteristics:
1. It has configurable strategy parameters.
2. It has a strategy priority.
At the same time, different strategies may be mutually exclusive. For example, real-time dispatch control and the scheduled curve are mutually exclusive: one receives external dispatch, and the other executes at fixed times. In the interface, a warning is given when mutually exclusive strategies are activated or deactivated.
Strategy priority is considered in terms of strategy safety: the higher the safety level, the higher the priority. The result of the current strategy execution is ultimately determined by the strategy with the higher priority. For example, if demand control is 800 kW and the charge given by the current scheduled curve is 900 kW, after comparison, the final charge value taken is 800 kW.

<p align="center" style="text-align: center;">
  <img src="image/strategy-config-01.png" alt="Strategy configuration page 1">
  <strong>Figure 20: Overall strategy configuration page</strong>
</p>

<p align="center" style="text-align: center;">
  <img src="image/strategy-config-02.png" alt="Strategy configuration page 2">
  <strong>Figure 21: Parameter configuration page of a single strategy</strong>
</p>

The meaning of the parameters of each strategy is given in the appendix.

**Procedure:**

1. View the strategy name and current status in the strategy management list.
2. Use the strategy switch to activate or deactivate the corresponding strategy.
3. After modification, confirm the strategy name, status, and operation result.

> [!WARNING]
> The strategy activation switch is an operation control operation; confirm the current operation plan before modifying it. Do not activate conflicting strategies at the same time, such as mutually exclusive anti-backflow, demand control, or scheduled curve strategies.

### 6.5 Display Configuration

**Principle**

<p align="center" style="text-align: center;">
  <img src="image/display-config.png" alt="Display configuration page">
  <
  <strong>Figure 22: Display configuration page</strong>
</p>

The page contains four configuration tabs:

1. Station basic attribute configuration
2. Real-time data configuration
3. Topology diagram configuration
4. Charge/discharge configuration

**Station basic attribute configuration:**

1. Click "+ Add attribute."
2. Fill in the display information according to the table columns.

| Field | Description |
| ---- | -------- |
| Display name | Name displayed on the page |
| Selected point | Associated real-time point |
| Data type | Display data processing type |
| Display value | Value displayed on the page |
| Unit | Data unit |

3. Perform edit, delete, move up, or move down operations on existing attributes.

> [!WARNING]
> "Delete" removes the display item from the page; it must be confirmed before execution. Display configuration mainly affects the display of the home page and monitoring pages, and does not directly change device control parameters.

### 6.1 Parameter Enable

"Parameter enable" is used to make submitted parameters take effect. Because RTUs, strategies, etc. run in real time, a rather crude way to make new or modified parameters take effect is to restart the corresponding process. Parameter enable has now been added, so that modified parameters can take effect through event responses, making system operation more robust.

> [!WARNING]
> For the parameter enable function, the user needs to enter the login password for confirmation, and the user must have modification permission.

## 7. System Management

### 7.1 System Configuration

The page displays the following information:

| Information | Description |
| ---- | ------- |
| Serial number | Unique device serial number |
| Device model | Current device model |
| Host name | System host name |
| Current time | Current system time |
| Time zone | System time zone |
| Software version | Current software version |

**Procedure:**

1. Click "Edit" to modify the device parameters that are allowed to be adjusted.
2. View the version number and upgrade package information in the "Software version" area.
3. Click "Upload upgrade package" to upload the upgrade file.

> [!WARNING]
> Device upgrade is a high-risk maintenance operation and must be performed by personnel with maintenance permissions. Before upgrading, back up the configuration, confirm the upgrade package version, and ensure that the power supply and network are stable.

### 7.2 Performance Monitoring

The page displays:

- Host name, serial number, device model, and software version number.
- System disk usage.
- Network information.
- CPU utilization.
- CPU frequency.
- Memory utilization.
- Memory usage and total amount.

### 7.3 Log Monitoring

**Procedure:**

1. Select the process to view in the "Process name" drop-down box.
2. Click "Start" to start viewing real-time logs.
3. Click "Clear" to clear the current log display.
4. View the "Channel status" at the bottom of the page.

For problems such as communication exceptions, configuration not taking effect, or process exit, check the corresponding process log first. If the page has not been connected for a long time, check the log service or refresh the page.

### 7.4 Process Management

The page displays:

| Field | Description |
| ---- | ----------- |
| Process name | Current process name |
| CPU | Process CPU usage |
| Memory | Process memory usage |
| Status | Process running status |
| Operation | Operations such as restart and log export |

**Procedure:**

1. Use the drop-down box to select a process.
2. View the process CPU, memory, and running status.
3. Click "Restart process" to restart a single process.
4. Click "Export log" to export logs.
5. Use "Restart device" to restart the entire device.

> [!WARNING]
> "Restart process" and "Restart device" will interrupt services and must be performed by authorized personnel within a maintenance window. Record logs and the current configuration before and after the restart.
## 8. Troubleshooting

### 8.1 Unable to Log In

1. Check whether the computer and the device are connected to the network.
2. Check whether the access address and port are correct, for example `198.120.0.11:38080`.
3. Confirm that the account is not disabled and that the password is correct.
4. If the page opens but login fails, contact the system administrator to check the user permissions.

### 8.2 No Real-time Data on the Home Page

1. Check the current value, refresh time, and quality bit on the "Data Acquisition" page.
2. Check the channel status and communication messages in "Channel Messages."
3. Check the acquisition or communication process logs in "Log Monitoring."
4.
5. Confirm that the front-end display configuration is associated with the correct points.

### 8.3 Configuration Does Not Take Effect After Modification

1. Confirm that "Save" or "Submit" has been clicked.
2. Confirm the "parameter enable" status in the Configuration menu.
3. Check whether the correct node was modified in the model configuration, strategy configuration, and acquisition configuration.
4. Restart the corresponding channel or process if necessary.
5. Confirm the actual result through device monitoring, data acquisition, and logs.

### 8.4 Channel Not Connected

1. Open "Data > Channel Messages."
2. Select the correct channel and protocol.
3. Click "Start listening" and check whether there are messages.
4. Use "Channel statistics" to view communication statistics.
5. Check the address, protocol, and channel parameters in the acquisition configuration.
6. If the configuration is confirmed correct but the connection still fails, restart the channel according to the maintenance procedure.

## 9. Operational Safety Requirements

1. Monitoring pages can be viewed, but configuration and operation control pages must follow permission levels.
2. When on-site conditions have not been confirmed, it is forbidden to modify strategy activation, power parameters, SOC limits, communication parameters, and device start/stop parameters.
3. It is forbidden to arbitrarily perform delete, submit, restart channel, restart process, restart device, and upgrade operations.
4. Record the original values before modifying the configuration, and check the page values, model files, and operation logs after modification.
5. For operation strategies such as AGC, anti-backflow, demand control, and scheduled curves, confirmation by the person in charge of operations is required.
6. Page names and fields are subject to the current system version; this document should be updated accordingly after a page upgrade.

## 10. Appendix

### 10.1 Point Table Attribute Description

The specific data attributes of the configured point table and the content displayed in the exported acquisition device are basically as follows.

#### Telemetry Attributes

| Attribute | Required | Description |
| ------- | -------- | ----------------------------- |
| OID | Yes | Globally unique identifier of the measurement point, automatically generated by the system; no need to fill in |
| Point number | Yes | Address of the measurement point in the Device; must be unique within this Device |
| Original name | Yes | Measurement point name; must be unique within this Device |
| Telemetry subtype | Optional | Type of the measurement point, reserved for future use |
| Register address | Required for MODBUS | MODBUS register address |
| Data type | Required for MODBUS | MODBUS register type, such as INT16, FLOAT, etc. |
| Function code | Required for MODBUS | MODBUS function code, generally 03, 04, etc. |
| Bit offset | Required for MODBUS | MODBUS offset |
| Coefficient | Yes | Calculation coefficient of telemetry, K value |
| Offset | Yes | Calculation coefficient of telemetry, B value |
| Unit | Optional | Unit of the telemetry |
| Upper limit | Optional | Alarm upper limit of the telemetry, reserved for future system upgrades |
| Lower limit | Optional | Alarm lower limit of the telemetry, reserved for future system upgrades |
| Calculated point | Optional | Must be true if it is synthesized data |
| Forwarded | Optional | Must be true if it will be forwarded |
| Historical storage period | Optional | Whether to store to InfluxDB, in seconds; the recommended value is 300 seconds |
| MqttKey | Optional | MQTT key value if forwarding is done by MQTT |

### Telesignalling Attributes

| Attribute | Required | Description |
| ------- | -------- | ------------------------------ |
| OID | Yes | Globally unique identifier of the measurement point, automatically generated by the system; no need to fill in |
| Point number | Yes | Address of the measurement point in the Device; must be unique within this Device |
| Original name | Yes | Measurement point name; must be unique within this Device |
| Telesignalling subtype | Optional | Type of telesignalling, reserved for future use |
| Register address | Required for MODBUS | MODBUS register address |
| Data type | Required for MODBUS | MODBUS register type, such as INT8, etc. |
| Function code | Required for MODBUS | MODBUS function code, generally 01, 02, etc. |
| Bit offset | Required for MODBUS | MODBUS offset |
| Inversion | Optional | Whether the current telesignalling value should be inverted; after inversion, the data in the real-time database is opposite to the current acquired value |
| Calculated point | Optional | Must be true if it is synthesized data |
| Forwarded | Optional | Must be true if it will be forwarded |
| Historical storage period | Optional | Whether to store to InfluxDB, in seconds; the recommended value is 300 seconds |
| MqttKey | Optional | MQTT key value if forwarding is done by MQTT |

Telecounting

| Attribute | Required | Description |
| ------- | -------- | ------------------------------ |
| OID | Yes | Globally unique identifier of the measurement point, automatically generated by the system; no need to fill in |
| Point number | Yes | Address of the measurement point in the Device; must be unique within this Device |
| Original name | Yes | Measurement point name; must be unique within this Device |
| Telecounting subtype | Optional | Subtype of the telecounting electrical quantity: forward/reverse active/reactive power, etc. |
| Register address | Required for MODBUS | MODBUS register address |
| Data type | Required for MODBUS | MODBUS register type, such as INT8, etc. |
| Function code | Required for MODBUS | MODBUS function code, generally 03, 04, etc. |
| Bit offset | Required for MODBUS | MODBUS offset |
| Full-scale value | Optional | Full-code value of telecounting, used for processing after the telecounting reaches full scale; if the range is large, it can be left blank |
| Coefficient | Yes | K value of telecounting |
| Calculated point | Optional | Must be true if it is synthesized data |
| Forwarded | Optional | Must be true if it will be forwarded |
| Historical storage period | Optional | Whether to store to InfluxDB, in seconds; the recommended value is 300 seconds |
| MqttKey | Optional | MQTT key value if forwarding is done by MQTT |

Telecontrol

| Attribute | Required | Description |
| ------- | -------- | ------------------------------------------------------------------------------------------------------------------- |
| OID | Yes | Globally unique identifier of the measurement point, automatically generated by the system; no need to fill in |
| Point number | Yes | Address of the measurement point in the Device; must be unique within this Device |
| Original name | Yes | Measurement point name; must be unique within this Device |
| Register address | Required for MODBUS | Register address of the MODBUS control point |
| Data type | Required for MODBUS | Data type delivered by the control command |
| Function code | Required for MODBUS | Function code of the control command |
| Control mode | Yes | An optional value, divided into direct control and select-before-operate. For control execution messages, there are generally direct execution and select-before-operate: direct execution simply delivers the command, and most Modbus devices use direct execution; select-before-operate requires sending a select message first, and after the device replies that the selection is successful, the execute message is sent; conventional protocols such as IEC-104 support this. |
| Related telesignalling | Yes | The telesignalling OID associated with the telecontrol; when configuring the point table, directly enter the telesignalling point number |
| Telecontrol timeout | Optional | If it is synthesized data, must be true |
| Forwarded | Optional | Must be true if it will be forwarded |
| MqttKey | Optional | MQTT key value if forwarding is done by MQTT |

#### Teleadjustment

| Attribute | Required | Description |
| ------- | -------- | ------------------------------------------------------------------------------------------------------------------- |
| OID | Yes | Globally unique identifier of the measurement point, automatically generated by the system; no need to fill in |
| Point number | Yes | Address of the measurement point in the Device; must be unique within this Device |
| Original name | Yes | Measurement point name; must be unique within this Device |
| Register address | Required for MODBUS | Register address of the MODBUS control point |
| Data type | Required for MODBUS | Data type delivered by the control command |
| Function code | Required for MODBUS | Function code of the control command |
| Control mode | Yes | An optional value, divided into direct control and select-before-operate. For control execution messages, there are generally direct execution and select-before-operate: direct execution simply delivers the command, and most Modbus devices use direct execution; select-before-operate requires sending a select message first, and after the device replies that the selection is successful, the execute message is sent; conventional protocols such as IEC-104 support this. |
| Related telemetry | Yes | The telesignalling OID associated with the telecontrol; when configuring the point table, directly enter the telemetry point number |
| Delivery coefficient | Yes | Coefficient between the delivered value and the actual value; for example, if the PCS's 10 kW needs to deliver a value of 10000, a coefficient of 100 must be given, and the delivered value is 10*100 |
| Teleadjustment upper limit | Yes | Upper limit of teleadjustment; if exceeded, it is invalid and not delivered (confirm whether it is the actual value or the delivered value) |
| Teleadjustment lower limit | Yes | Lower limit of teleadjustment; if exceeded, it is invalid and not delivered (confirm whether it is the actual value or the delivered value) |
| Teleadjustment timeout | Optional | If it is synthesized data, must be true |
| Forwarded | Optional | Must be true if it will be forwarded |
| MqttKey | Optional | MQTT key value if forwarding is done by MQTT |

Attribute parameters

| Attribute | Required | Description |
| -------- | ---- | ----------------------------- |
| OID | Yes | Globally unique identifier of the measurement point, automatically generated by the system; no need to fill in |
| Point number | Yes | Address of the measurement point in the Device; must be unique within this Device |
| Original name | Yes | Measurement point name; must be unique within this Device |
| Value type | Yes | Actual value of the string: numeric or pure string |
| Forwarded | Optional | Whether to forward |
| Historical storage period | Optional | Historical storage period |
| MQTT key | Optional | MQTT key value if forwarding is done by MQTT |

### 10.2 Calculation Formula Parameter Description

Calculation formulas support conventional C language calculation methods. When configuring the calculation expression of a calculation formula, it must be configured in the form of calculation variables such as x1 and x2; measurement point names cannot be used directly.

Common expression examples:

1.  (x1 + x2 / x1) * (x2 - x1 / x1)
2.  (x1^2 / sin(2 * pi / x2)) - x 1/ 2
3.  sqrt(1 - (x1^2))
4.  1 - sin(2 * x1) + cos(pi / y2)
5.  a * exp(2 * x1) + 2000

Calculation formulas are based on the open-source project C++ Mathematical Expression Toolkit Library (URL: https://www.partow.net/programming/exprtk/index.html)

### 10.3 Strategy Parameter Description

If the page names, fields, and operation steps in this document change, the actual system version shall prevail.