# Assignment: UI Design & Implementation for Unitree Go2 Robot Dog Simulation (ROS 2 + Gazebo)

## 0) Context (what you’re building on)
You are given a working simulation package structure (ament_cmake) that launches Gazebo Sim, spawns the Go2 model, bridges topics, and loads ros2_control controllers.

The robot has 4 legs (LF/RF/LH/RH), each with 4 joints listed in the joints map.  
Links are similarly mapped per leg + base link.  
Gait parameters (max velocities, nominal height, swing height, stance timing, etc.) exist as ROS parameters.  
Controllers include a JointStateBroadcaster and a JointGroupPositionController (and an effort controller config present too).

---

## 1) Goal
Design and implement a **desktop UI** to operate and observe the **robot dog simulation** with:
- **Teleop control** (cmd_vel)
- **Joint control** (position commands for the 12 main leg joints)
- **State monitoring** (joint states + odom + IMU)
- **Visualization hooks** (camera image and/or RViz launch button)
- **Safety & usability** (E-Stop, command limiting, clear status indicators)

---

## 2) UI Requirements (must-have features)

### A) Connection & System Status Panel
**UI elements**
- “Connect” / “Disconnect” (ROS node lifecycle in your app)
- Status badges (green/yellow/red):
  - `/clock` alive (sim running)
  - `/joint_states` alive
  - controller status (list controllers)
- Display:
  - Current sim time
  - Current controller mode: `position` (and optionally `effort` if you support it later)

**Acceptance criteria**
- When Gazebo + launch is running, the UI shows **live updates** for clock + joint states.
- A “Diagnostics” area shows meaningful errors (e.g., “No /joint_states received”).

---

### B) Teleoperation Panel (cmd_vel)
**UI elements**
- 2D joystick (or WASD + sliders) producing `geometry_msgs/Twist`:
  - Linear X
  - Linear Y
  - Angular Z
- Speed scaling slider (0–100%)
- “Send while pressed” option + adjustable publish rate (e.g., 10–50 Hz)

**Rules**
- Respect gait max limits from parameters:
  - `max_linear_velocity_x`
  - `max_linear_velocity_y`
  - `max_angular_velocity_z`
- Clamp outgoing commands to those limits × scaling.

**Acceptance criteria**
- Robot responds to cmd_vel in sim.
- UI never publishes values above configured gait limits.

---

### C) Joint Control Panel (position controller)
**UI elements**
- A leg selector: `left_front`, `right_front`, `left_hind`, `right_hind`
- For selected leg: 4 joint sliders in correct order:
  - hip, upper_leg, lower_leg, foot
- “Mirror left/right” toggle (optional but recommended)
- “Send” button + “Stream” mode (periodic publish)

**Joint mapping**
Use the provided joint names exactly:
- `lf_hip_joint`, `lf_upper_leg_joint`, `lf_lower_leg_joint`, `lf_foot_joint`, … for RF/LH/RH

**Controller target**
- Primary: `joint_group_position_controller` (position interface)
- Your UI must publish joint commands to the topic you define in your node.  
  *Implementation note:* if you use `std_msgs/Float64MultiArray`, document the joint ordering. If you use `trajectory_msgs/JointTrajectory`, document names + positions.

**Acceptance criteria**
- Sliders move the correct joints (verify by observing `/joint_states` and robot motion).
- Joint ordering matches the map for every leg.

---

### D) Monitoring Panel (read-only)
**UI elements**
- Joint states table:
  - joint name, position, velocity (if available)
- Odometry:
  - x, y, yaw (compute yaw from quaternion)
  - linear vel, angular vel
- IMU:
  - orientation (roll/pitch/yaw), angular velocity, linear acceleration

**Acceptance criteria**
- Values update at least 10 Hz (or show last update timestamp).
- If topics drop, UI indicates stale data.

---

### E) Safety
**UI elements**
- Big **E-STOP** button:
  - immediately publish zero `cmd_vel`
  - stop streaming joint commands
- “Deadman switch” option for teleop (only publish while held)

**Acceptance criteria**
- E-STOP stops movement immediately (within one publish cycle).

---

## 3) Nice-to-have (bonus)
Pick at least **two**:
1. Camera widget showing `/rgb_image` (if available)
2. Button: “Open RViz” using the provided RViz config
3. Gait tuning UI:
   - expose `swing_height`, `stance_duration`, `nominal_height` with live parameter updates
4. Leg link visualization list (based on links map), showing TF availability for key links
5. Controller switch UI (position ↔ effort) if you fully support both safely

---

## 4) Implementation constraints
- Must run on **ROS 2** (same environment as the sim).
- Choose one UI stack and stick to it:
  - **rqt / PyQt** (recommended)
  - standalone **PyQt** + `rclpy`
  - web UI (e.g., Foxglove/rosbridge) *only if you document setup clearly*
- Code quality:
  - clean structure, type hints (Python) or clear interfaces (C++)
  - no hard-coded joint names: load from the YAML maps where possible

---

## 5) Deliverables
1. **UI source code** in a new ROS 2 package (example name: `go2_ui`)
2. `README.md` including:
   - how to run sim launch
   - how to run UI
   - topics published/subscribed
   - controller assumptions and joint ordering
3. Short demo evidence (choose one):
   - 1–2 minute screen recording
   - or a structured test log with screenshots (teleop + joint control + monitoring)

---

## 6) Test Plan (what you must show working)
### Test 1 — Teleop
- Start sim launch
- Use UI joystick to move forward/back, strafe, rotate
- Show that max limits are respected (clamped)

### Test 2 — Joint control
- Select `left_front`
- Move hip slider only → verify only LF hip joint changes
- Repeat for one joint in each leg

### Test 3 — Monitoring
- Show live updating:
  - `/joint_states` table
  - odom pose
  - IMU roll/pitch/yaw

### Test 4 — E-STOP
- While moving, press E-STOP → robot halts

---

## 7) Grading rubric (100 pts)
- Teleop (cmd_vel) correctness + limits: **25**
- Joint control correctness (naming + ordering): **25**
- Monitoring clarity + robustness (stale detection): **20**
- Safety features (E-STOP + deadman): **15**
- Code quality + README + reproducibility: **15**

---

## 8) Reference: Names you must support
- Base frame: `base_link`
- Leg joint naming patterns:
  - `lf_*`, `rf_*`, `lh_*`, `rh_*`
- Controllers configured:
  - `joint_states_controller`
  - `joint_group_position_controller`
- Key bridged topics include:
  - `/cmd_vel`, `/joint_states`, `/imu/data`, `/odom`, `/rgb_image`
