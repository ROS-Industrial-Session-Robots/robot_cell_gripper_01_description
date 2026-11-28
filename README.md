# robot_cell_gripper_01_description

A ROS 2 description of the E-lab workcell containing:

- the cell structure: table, four pillars, fixed side panels and a top frame;
- four doors on revolute joints;
- a Universal Robots arm (UR5e by default); and
- a Schunk EGU50 (default) or EGP64 gripper mounted on the robot flange.

The package does not include cameras, a tool changer, MoveIt configuration, controllers or
simulation configuration. The collision shapes of the cell structure are the same as its visual shapes.

**The robot position is a placeholder.** The UR base is at the centre of the tabletop, turned
180 degrees. Measure the real mounting pose and update `robot_mount_joint` in
`urdf/robot_cell_gripper_01_macro.xacro`.

## Files

| File | Contents |
|---|---|
| `urdf/robot_cell_gripper_01.urdf.xacro` | Top-level file with the arguments |
| `urdf/robot_cell_gripper_01_macro.xacro` | The cell: structure, robot and gripper |
| `urdf/schunk_egu50_block_fingers.xacro` | EGU50 with block fingers, from `simple_ur_cell_description` |
| `urdf/materials.xacro` | Material colours the EGP64 needs, from `simple_ur_cell_description` |

## Dependencies

The description reuses models from these packages:

- `cell_01_description` (the cell structure and door joints)
- `ur_description`
- `schunk_gripper_description`

## View in RViz

Build and source the workspace, then run:

```bash
ros2 launch robot_cell_gripper_01_description view_cell.launch.py
```

Use the Joint State Publisher window to move the robot, the doors and the gripper.

The robot model can be changed with the `ur_type` argument:

```bash
ros2 launch robot_cell_gripper_01_description view_cell.launch.py ur_type:=ur10e
```

Supported values are `ur3`, `ur3e`, `ur5`, `ur5e`, `ur10`, `ur10e`, `ur16e`,
`ur20`, and `ur30`.

Select the Schunk EGP64 instead of the default EGU50 with:

```bash
ros2 launch robot_cell_gripper_01_description view_cell.launch.py gripper_type:=egp64
```

The supported `gripper_type` values are `egu50` and `egp64`.

Rotate the selected gripper around the robot flange X (tool) axis by specifying an
angle in radians with `gripper_rotation:=1.5708`.
