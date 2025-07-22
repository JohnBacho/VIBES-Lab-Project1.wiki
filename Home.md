<h1 id="overview">Welcome to the VIBES-LAB wiki!</h1>

This research project is a joint collaboration between the Psychology, Neuroscience, and Computer Science departments at Baldwin Wallace University. The aim is to explore fear conditioning and fear extinction using realistic 3D environments developed in Unity.

# **📚 Table of Contents**

### 🧩 Custom Scripts
* [👤VRPlayerReposition](#-vrplayerreposition)
* [👁️EyeCalibration](#%EF%B8%8F-eyecalibration)


# 🧩 Custom Scripts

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