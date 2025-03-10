<h1 id="overview">Welcome to the VR-LAB wiki!</h1>

This research project is a joint collaboration between the Psychology, Neuroscience, and Computer Science departments at Baldwin Wallace University. The aim is to explore fear conditioning and fear extinction using realistic 3D environments developed in Unity.

## Table of Contents
- [Scripts](#1-scripts)
  - [VRCameraPathMover.cs](#vrcamerapathmovercs)
  - [Trigger.cs](#triggercs)
  - [ExperimentScript.cs](#experimentscriptcs)

---

# 1. Scripts

## **All custom Unity scripts for the VR Lab project are located in the `Asset/scripts` folder.**

### [VRCameraPathMover.cs](#vrcamerapathmovercs)
  - **Description:** Controls the movement of the `sXR_prefab` along predefined paths in the VR environment.
  - **Functionality:** Moves the VR camera smoothly along a specified path, simulating guided movement for the user without the need for the user to control movement.

### How It Works

1. **Attach the `VRCameraPathMover.cs` Script**  
   Drag the `VRCameraPathMover.cs` script onto the top of the `sXR_prefab`.

   ![Screenshot of script](https://github.com/user-attachments/assets/3ead36c7-eaeb-40d6-806c-dc6435f7f968)

2. **Create Empty 3D Objects for Waypoints**  
   In your game world, create empty 3D objects and position them where you want the camera to be. Make sure these objects are placed at floor level to accommodate the collider on the `sXR_prefab`.

3. **Add Waypoints**  
   Click the **plus icon** under the **Waypoints** section to add waypoints.

4. **Assign Empty 3D Objects to Waypoints**  
   Drag the empty 3D objects you created into the waypoint slots. This will make the camera move toward each object in the order you place them.

5. **Adjust Movement Speed**  
   Set the **movement speed** to your desired value to control how fast the camera moves between waypoints.

6. **Adjust Rotation Speed**  
   Set the **rotation speed** to your preference. A higher rotation speed helps smooth out any jitter when the camera transitions between waypoints.

7. **Set Initial Wait Time**  
   You can set an initial **wait time** at the start (note: this time is in seconds).

8. **Add Wait Times Between Waypoints**  
   You can also add **wait times** between waypoints. Click the **plus icon** at the waypoint where you want the camera to pause and enter the desired wait time (also in seconds).

By following these steps, you can easily create smooth, guided camera paths for the `sXR_prefab` to follow in your Unity VR environment.

**[Back to Table of Contents](#table-of-contents)**

---

### [Trigger.cs](#triggercs)
  - **Description:** Manages triggers in the environment that interact with the user, such as activating fear stimuli.
  - **Functionality:** Detects collisions and triggers specific actions (e.g., sound, visual effects) when the user enters the trigger zone.

### How It Works

#### 1. Setting Up the Trigger Object

1. **Create a New Empty 3D Object**  
   In your game world, create a new empty 3D object and position it where you want the player to interact with it. Adjust the size to ensure the player will pass through it.

   ![Trigger Object Setup](https://github.com/user-attachments/assets/afb2a590-9c43-4d9e-b2e4-d8aadb6d3a2e)

2. **Add a Box Collider Component**  
   Select the 3D object, click **Add Component**, and add a **Box Collider**. Make sure to check the box next to **Is Trigger** to allow it to function as a trigger.

3. **Attach the `trigger.cs` Script**  
   Drag the `trigger.cs` script onto the empty 3D object you created. This script will handle the logic for triggering events when the player enters or exits the area.

#### 2. Configuring Trigger Events

4. **Set Up Initial Trigger Events**  
   In the **Trigger** component, click the **plus icon** under **Initial Trigger Events**. Drag the action you want to trigger into the field and select the specific action you want to perform. This event will trigger when the player enters the 3D object.

   - **On Trigger Exit:** The same process applies to **On Trigger Exit**, but this will trigger when the player exits the 3D object.

#### 3. Adding Audio and Synchronizing Events

5. **Add Audio to the Trigger**  
   Optionally, create another empty 3D object in your scene and drag an **Audio Clip** onto it. In the **Trigger** component, under **Audio Settings**, drag the new 3D object into the **Audio Source** field. This will auto-fill the trigger sound.

   If you want the audio to play before the action happens, set the **Initial Audio Duration** to your desired length (in seconds).

6. **Set Up Delayed Actions**  
   Under **Delayed Action**, you can configure actions that will occur after the initial audio duration. Click the **plus icon**, drag the action you want to happen after the delay, and select what you want to do with it.

7. **Syncing Actions with Delays**  
   If needed, you can set a delay between actions to synchronize them (e.g., syncing an animation with the sound).

#### 4. Object Destruction

8. **Destroy an Object After a Delay**  
   If you want to destroy an object after a certain amount of time, drag the object you want to destroy into the **Object to Destroy** field. Then set the **Destroy After Time** field (in seconds) to determine when the object should be destroyed.

---

By following these steps, you can easily set up trigger events, audio, and actions in Unity, adding interactive and immersive elements to your VR environment.

**[Back to Table of Contents](#table-of-contents)**

---

### [ExperimentScript.cs](#experimentscriptcs)
  - **Description:** Orchestrates the sequence of events during the fear conditioning experiment.
  - **Functionality:** Controls the flow of the experiment, tracking responses, and managing experiment phases.
  - **Link:** [ExperimentScript.cs](https://github.com/simpleOmnia/sXR?tab=readme-ov-file#variable-management)

---

**[Back to Table of Contents](#table-of-contents)**
