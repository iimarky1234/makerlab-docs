# **Home Assistant Tutorial**

> Official Docs: <https://www.home-assistant.io/docs/><br>
I installed some plugins: `File-Shell`, `mushroom`, `Bubble Card`<br>
Currently, Home Assistant is connected to a MQTT broker (EMQX)

There are two ways to configure Home Assistant:

- Configure on `/config/configuration.yaml` by ':material-folder-edit: File Shell'
- Configure on ':fontawesome-solid-gear: Settings' in the Home Assistant Web Interface.

---

!!! note
    Before we begin to configure Home Assistant, we need to know that organizes its concepts into several intersecting hierarchies: **Physical/Spatial Organization**, **Data & Hardware Model**, **Automation & Logic**, **User Interface (Dashboards)**, and **Core Architecture**.

    But for simplicity, we only need to understand two hierarchies concepts: **Physical/Spatial Organization** and **Data & Hardware Model**

## **A. <u>Hierarchy</u>**

### 1. Spatial Organization Hierarchy

```text
Home / Installation
└── Zone 
    └── Floor 
        └── Area 
            ├── Device 
            │   └── Entity 
            └── Entity 

```

---

### 2. Device & Entity Data Hierarchy

```text
Home Assistant Core
└── Integration
    ├── Config Entry 
    │   └── Device 
    │       ├── Device Info 
    │       └── Entity 
    │           ├── Entity ID 
    │           ├── Domain 
    │           ├── State 
    │           └── Attributes 
    └── Standalone / Helper Entities 
        ├── Input Helpers 
        ├── Template Entities 
        └── Group Entities 

```

---

## B. **<u>Configure</u>**

### 1. Add a MQTT Device with Entities

:fontawesome-solid-gear: Settings  >  :material-devices: Devices & services  >  :simple-mqtt: MQTT

When we are inside the MQTT panel, choose `+ Add MQTT device`

Inside the `Configure MQTT device details`, you need to fill in its:<br>
(For "Sensor" entity)

- Name, Model, Manufacture.
- Type of entity, Entity name.
- Entity category, Device class, State class, Unit of measurement.
- State topic (subscribe to a MQTT channel), [Value Template](https://www.home-assistant.io/docs/templating/)

!!! Example "Example: Create a MQTT Device with 2 sensors entities"
    The MQTT client sends its data in json format on channel `home/toilet/data`
    ```json
    {
    "temperature": int,
    "humidity": int
    }
    ```
    So Home Assistant needs to create 2 sensors entities to capture data on channel `home/toilet/data`

    ![type:video](videos/create_device_with_2_entities.mp4)

---

### 2. Show entities on the Dashboard

:fontawesome-solid-gear: Settings  >  :material-view-dashboard: Dashboards > + Add dashboard > New dashboard from scratch

After you have created a new dashboard, go to that dashboard on the side panel.<br>
Click :material-pencil: on the top right. From now on, you can add new cards to the dashboard<br>

!!! Example "Example: Add 2 sensors entities into the Dashboard"
    ![type:video](videos/add_entities_2_dashboard.mp4)
