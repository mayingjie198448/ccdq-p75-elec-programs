# P75 Electrical Control Programs

> This repository contains the electrical control programs for each workstation in the P75 project, including robotic arm programs, PLC programs, and scheduling system programs for the B1 AGV, B2 AGV, and the Preparation Workstation.

---

## Directory Structure

```
电气程序/
├── B1小车程序/                      # B1 AGV Programs
│   ├── 20261124B1机械臂程序/         # Dobot robotic arm project files
│   └── 11.24 叉臂PLC程序.xdp        # Fork arm PLC program
├── B2小车程序/                      # B2 AGV Programs
│   └── 20261124-B2PLC程序.xdp       # Fork arm PLC program
└── 准备工站程序/                    # Preparation Workstation Programs
    ├── 20261124准备工站机械臂程序/   # Dobot robotic arm project files
    └── 20261124-M4程序.json          # M4 scheduling system package
```

---

## Module Descriptions

### 🚗 B1 AGV Programs (AMR-B1)

#### Robotic Arm Program
Open with **Dobot DobotStudio 4.6.7**. To import: select "Import Project" → "Import Folder" and choose the `20261124B1机械臂程序` folder.

**Execution Logic:**
1. Set the global arm movement speed to 70%
2. Move to the photo capture position and trigger the PS800 camera
3. Retrieve the tool-frame coordinates of the grasp point via Modbus Service
4. Move the arm to the target position and pick up the cotton sliver head
5. Move to the calibration board position, call PS800 to obtain offset values, and adjust the arm pose
6. Establish a new user coordinate system based on the final position
7. Move and place the cotton sliver at the designated position

#### Fork Arm PLC Program
- M4 calls the fork arm system
- The fork arm system invokes the PLC program, calculates the movement pose, and transmits data to the PLC
- The PLC drives the fork arm movement and returns feedback results to M4

---

### 🚗 B2 AGV Programs (AGV-B2)

#### Fork Arm PLC Program
- M4 writes control values to the PLC's Modbus registers
- Triggers the corresponding PLC routine
- Controls the fork arm to execute the "extend" and "retract" actions sequentially

---

### 🏭 Preparation Workstation Programs (C1)

#### Robotic Arm Program
Open with **Dobot DobotStudio 4.6.7**. Import the `20261124准备工站机械臂程序` folder using the same method as B1.

**Execution Logic:**
1. M4 triggers the robotic arm program
2. The arm writes values to Modbus Service to trigger the Basler camera and determine the quadrant of the cotton sliver
3. The arm retrieves the quadrant value and moves to the corresponding position
4. Triggers the Mech-Mind 3D camera; the vision algorithm outputs the tool-frame coordinates of the cotton sliver
5. The arm retrieves the grasp position and moves to pick up the sliver
6. Moves to the cotton sliver placement position
7. Returns to the home position

#### M4 Scheduling Program
1. Open M4 Service (`http://localhost:6800`), download the license, and start the M4 service
2. Enter the M4 system (`http://localhost:5800`)
3. Navigate to "O&M Center" → "Import Project Package" and select `20261124-M4程序.json`

---

## Software Dependencies

| Software | Version | Purpose |
|----------|---------|---------|
| DobotStudio | 4.6.7 | Dobot robotic arm programming IDE |
| PS800 Camera Software | — | 2D vision capture and processing |
| Mech-Mind Vision Software | — | 3D vision grasp-point calculation |
| M4 Service | — | Multi-device scheduling system (`localhost:6800` / `localhost:5800`) |
| PLC Programming Software | — | Import XDP-format PLC programs |

---

## Communication Protocols

- **Modbus TCP** — Data exchange between the robotic arm, camera systems, and PLCs
- **HTTP REST** — M4 Service external interface (ports 6800 / 5800)

---

## Notes

> [!IMPORTANT]
> When importing robotic arm programs, always use the "Import Folder" method. Importing individual files will cause point data to be lost.

> [!WARNING]
> Ensure M4 Service is running and the license is activated before starting any workstation program, otherwise inter-station triggers will fail.

> [!NOTE]
> The B1 robotic arm's movement speed is set to 70%. You may lower it during commissioning, but do not exceed this value during normal operation.

---

*Last updated: 2026-11-24*
