# SER Assignment 3: Robile Obstacle Avoidance in NVIDIA Isaac Sim

Welcome to our submission for **SER Assignment 3: An Investigation of Simulators**. 

While many teams might stick to familiar territory, we decided to tackle **NVIDIA Isaac Sim**. It is a gorgeous, incredibly powerful simulator, but as we quickly learned, it also has a steep learning curve. This README documents our journey from importing a lifeless USD model to successfully programming a reactive, omnidirectional obstacle-avoidance system.

---

## The Approach: Skipping ROS2 for the Python API

Our initial goal was to use ROS2 topics to control the robot. However, we quickly hit a wall: the Robile USD model didn't have pre-configured ROS2 nodes, and setting up the OmniGraph ROS2 bridge from scratch for this specific 12-DOF (Degree of Freedom) robot was going to take more time than the assignment allowed. 

Instead of banging our heads against the middleware, we pivoted. We used Isaac Sim's native **Python API (`isaacsim.core.prims.Articulation`)**. This gave us direct, low-level access to the robot's 4 steering joints and 8 wheel joints.

---

## How the Code Works (The "Eyes, Brain, and Legs")

Rather than using complex path-planning like Artificial Potential Fields (APF)—which requires a known goal destination—we built a **Discrete Reactive Controller**. It’s simple, effective, and takes full advantage of the Robile’s unique omnidirectional wheels.

* **The Eyes (Multi-Ray LiDAR Sweep):** Isaac Sim treats LiDAR as a camera under the hood, and we couldn't easily visualize raw LiDAR scans. So, we simulated a LiDAR sweep using `physx_query.raycast_closest`. Instead of firing a single laser beam (which caused the robot's wide chassis to clip the edges of boxes), we cast an array of **five parallel rays** (Center, Slight Left/Right, Wide Left/Right). The robot only considers the path "clear" if its *entire physical width* has cleared the obstacle.
* **The Brain (Finite State Machine):** We used a continuous `on_update` loop with binary `if/else` logic. If any of the 5 rays detect an obstacle within 1.0 meter, trigger an avoidance maneuver. Otherwise, drive forward.
* **The Legs (Omnidirectional Strafing):** Because the Robile has swerve drive, we didn't have to rotate the chassis to turn. When an obstacle is detected, the 4 steering joints snap to `1.57` radians (90 degrees), and the wheels spin. The robot **strafes directly sideways**, sliding past the box while its sensors remain locked facing forward.

---

## The "Hair-Pulling" Problems We Faced

Transitioning to Isaac Sim wasn't easy. Here are the main roadblocks we had to debug:

1.  **The Missing Physics Scene:** Our code initially kept crashing because the simulation couldn't build an articulation view. The fix? We had to manually create a `/World/PhysicsScene` in the stage.
2.  **Ghost Collisions:** At first, our robot drove straight through the concrete boxes! It turns out the default meshes in Isaac Sim don't interact with physics. We had to manually apply `Collider` and `Rigid Body` properties to every obstacle.
3.  **Self-Collisions:** Our distance sensor constantly read `0.0m`. Why? The raycast was spawning inside the robot's own chassis and instantly hitting itself. We fixed this by adding a `0.20m` forward offset to the ray's origin.
4.  **Driving Backwards (Coordinate Inversion):** Once the robot could "see," it tried to drive away from the obstacles—but moved backward. The wheel joint orientation in the USD was flipped 180 degrees relative to the LiDAR's forward axis. We fixed this by inverting the commanded wheel velocities (e.g., `-5.0` instead of `5.0`).
5.  **The "Ping-Pong" Jitter:** In our early tests, we only used a single laser ray and steered diagonally. The robot would clear the box with the single laser, try to drive forward, immediately see the box again, and violently jitter back and forth alongside the obstacle. Upgrading to a multi-ray sweep and 90-degree strafing completely cured this.
6.  **Stale Callbacks:** If our script threw an error, Isaac Sim's `create_subscription_to_pop` would keep running the broken callback in the background, flooding the console with errors until we fully restarted the simulator.

---

## Current Limitations

While we achieved the goal of the assignment, our implementation has a few accepted limitations:
* **No Global Path Planning:** The robot is purely reactive. It doesn't know where it's going; it just knows what it shouldn't hit. It could easily get stuck in a "U-shaped" dead end.
* **No Mapping:** We are not generating an Occupancy Grid or SLAM map.
* **Hardcoded Strafing:** It defaults to strafing left. In a more complex environment, it would need logic to decide whether left or right is the better escape route.

---

## 🎉 Conclusion

Despite the challenges of missing documentation and coordinate frame quirks, getting a complex 12-DOF robot to smoothly glide past obstacles in a high-fidelity simulator like Isaac Sim was incredibly rewarding. The physics are solid, the omnidirectional movement looks great, and the assignment is complete!
