# **📚 Table of Contents**

### 📝 Custom Scripts
* [👤VRPlayerReposition](#-vrplayerreposition)
* [👁️EyeCalibration](#%EF%B8%8F-eyecalibration)
* [⛔ AbortRun](#-abortrun)
* [👀 GazePlotter](#-GazePlotter)


## Available Custom Scripts

## 👤 VRPlayerReposition

The `VRPlayerReposition` script ensures the VR player starts at a consistent, intentional location within the virtual environment. In SteamVR setups, users can begin anywhere within their tracked play space, which may misalign the camera from the desired starting point. This script corrects that by offsetting the position of the `xrRig` based on a predefined reference object.

### ⚙️ How It Works

When the scene starts, the script waits 1.5 seconds to ensure all objects are fully initialized. It then repositions the `xrRig` so the VR camera is aligned directly above the `cameraSpawnPoint`.

> 🔍 Note: Only the **X** and **Z** axes are adjusted. The **Y** position (height) remains unchanged to preserve the player's natural standing height.

### 🛠️ Setup

1. Select the **`XR Origin (XR Rig)`** object in the **Hierarchy**.
2. In the **Inspector** scroll down and click **Add Component**.
3. Search for **VR Player Reposition** and add the script.

### 🔧 Parameters

The script takes in the following public fields:

* **`xrRig`**: The XR Rig GameObject that represents the player rig.
* **`xrCamera`**: The Main Camera used for VR rendering (typically inside the XR Rig).
* **`cameraSpawnPoint`**: An empty GameObject placed at the desired starting location for the VR camera.

By aligning the player's camera with the `cameraSpawnPoint`, this script helps ensure smooth and consistent player positioning across sessions and devices.

## 👁️ EyeCalibration

The `EyeCalibration` script is used to auto-launch the Vive Pro Eye Eye Calibration and VR adjustment software. Everyone comes in with different IPD (inter-pupillary distance) and eyes (glasses/contacts). With the Vive Pro Eye Eye Calibration software, it ensures that everyone can have a comfortable experience in VR and ensures that researchers are getting the most accurate data.

### ⚙️ How It Works

When the scene starts, the script waits until `SRanipal_Eye_Framework.Status` becomes `WORKING`. Once true, the `EyeCalibration()` will launch, allowing for adjustment of the VR headset and the calibration of eye tracking hardware. 

> 🔍 Note: The script will continue to try and get the `SRanipal_Eye_Framework.Status` to become `WORKING` for 5s. After 5s, if enabled, it will retry after a 0.5s delay. Else, it will throw a debug error.

### 🛠️ Setup

1. Create an empty Gameobject in the **Hierarchy**.
2. In the **Inspector**, scroll down and click **Add Component**.
3. Search for **EyeCalibration.cs** and add the script.

### 🔧 Parameters

The script takes in the following public fields:

* **`EyeCalibration`**: Click the check mark to true if you want EyeCalibration, else unclick to turn it off (default is set to true).
* **`calibrationTimeout`**: This determines how long you want the script to wait for `SRanipal_Eye_Framework.Status` to become `WORKING`(default is set to 5s).
* **`enableRetry`**: Click the check mark to true if you want the script to retry and get `SRanipal_Eye_Framework.Status` to become `WORKING` after the `calibrationTimeout`.

By calibrating the VR headset and the eye tracker, the script ensures a comfortable experience for the participant and accurate data collection for the researcher.

## ⛔ AbortRun

The `AbortRun` script allows participants to safely end a VR experiment by holding down a controller trigger, mouse button, or keyboard input for a set duration. This provides a controlled way to stop the experiment without needing to remove the headset or force-close the application.

The script also gives an on-screen warning before quitting, ensuring participants are aware that holding the button will end the session.

### ⚙️ How It Works

When the scene is running, the script constantly checks for input from:

* **Controller trigger** (via `sxr.CheckController`)
* **Keyboard** (`Fire1` input axis)
* **Mouse** (left click)

If any of these inputs are held for **2.5 seconds**, a warning image appears to alert the participant.
If the input is held for **5 seconds**, the experiment will immediately end via `Application.Quit()`.

If the user releases the input before reaching 5 seconds, the timer resets and the warning image disappears.

### 🛠️ Setup

1. Create an empty GameObject in the **Hierarchy**.
2. In the **Inspector**, click **Add Component**.
3. Search for **`AbortRun.cs`** and attach the script.
4. Make sure your project has the **sxr** input system and UI images set up for `"WarningMessage"`.

### 🔧 Parameters

This script does not have public adjustable fields by default, but you can modify the following values in the code if needed:

* **`holdDuration >= 5.0f`** → How long to hold before quitting (default: **5 seconds**).
* **`holdDuration >= 2.5f`** → When to show the warning image (default: **2.5 seconds**).

By providing both a visual warning and a time buffer before quitting, `AbortRun` prevents accidental experiment termination while ensuring that participants and researchers have a quick escape method if needed.

## 👀 GazePlotter

The `GazePlotter` script allows researchers to **visualize participant gaze data** directly in the 3D environment.

### ⚙️ How It Works

* The script reads a **CSV file** exported from either **Tobii** or another compatible eye tracker.
* While the scene is running, it spawns **purple spheres** (or a custom prefab you provide) at the gaze points where the participant looked.

> 🔍 **Note**: It is recommended to **disable the `MainDriver` GameObject** when using `GazePlotter` to avoid conflicts.

### 🛠️ Setup

1. In the **Hierarchy**, create an empty `GameObject`.
2. With the new object selected, open the **Inspector** panel.
3. Click **Add Component** → search for `GazePlotter.cs` → attach it.

### 🔧 Parameters

The script exposes the following public fields:

* **`csvFilePath`** – The full path to the CSV file containing gaze data.
* **`pointPrefab`** – The prefab to use for gaze points (e.g., a sphere, cube, or custom object).
