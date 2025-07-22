<h1 id="overview">Welcome to the VIBES-LAB wiki!</h1>

This research project is a joint collaboration between the Psychology, Neuroscience, and Computer Science departments at Baldwin Wallace University. The aim is to explore fear conditioning and fear extinction using realistic 3D environments developed in Unity.

# **📚 Table of Contents**
### 🔌 SXR Functions
[SXR](https://github.com/simpleOmnia/sXR), developed by `Justin Kasowski`, serves as the primary backbone of this project. It provides research-driven pre-built functions that significantly expediting our development process.

1. [Play Sound](#play-sound)
2. [Check Collision](#check-collision)
3. [Distance Between Objects](#distance-between-objects)
4. [Launch Eye Calibration](#launch-eye-calibration)
5. [Controller Visual](#controller-visual)
6. [Send Haptic](#send-haptic)
7. [Get Full Gaze Info](#get-full-gaze-info)
8. [Get Gaze Screen Pos](#get-gaze-screen-pos)
9. [Input Slider](#Input-Slider)
10. [Input Dropdown](#Input-Dropdown)
11. [Parse Input UI](#Parse-Input-UI)
12. [Display Text](#Display-Text)
13. [Hide All Text](#Hide-All-Text)
14. [Display Image](#Display-Image)
15. [Hide Image UI](#Hide-Image-UI)
16. [Get Trigger](#Get-Trigger)
17. [Stage](#Stage)
18. [Context](#Context)
19. [Timer](#Timer)

### ScriptHandler Functions
ScriptHandler acts as a interface for the consolidation of multiple scripts into just one script.
1. [AssignLightingAndDoorControllerForStimulusLocation](#assignlightinganddoorcontrollerforstimuluslocation)
2. [ShutDoor](#ShutDoor)
3. [OpenDoor](#OpenDoor)
4. [ShutElevator](#ShutElevator)
5. [OpenElevator](#OpenElevator)
6. [SetStop](#SetStop)
7. [StartLightPattern](#StartLightPattern)
8.[ChangeLightColor](#ChangeLightColor)
9. [RestAllLights](#RestAllLights)
10. [TriggerEntryOpen](#TriggerEntryOpen)
11. [TriggerEntryClose](#TriggerEntryClose)

### 🧩 Custom Scripts
* [👤VRPlayerReposition](#-vrplayerreposition)
* [👁️EyeCalibration](#%EF%B8%8F-eyecalibration)

## **Play Sound**

To play a sound using the `PlaySound` method, you can use one of the following syntaxes:

* `PlaySound(ProvidedSounds.soundName)`: Play a built-in sound effect (e.g., `.Beep`, `.Buzz`, etc.)
* `PlaySound("soundName")`: Search for a custom sound file with the specified filename in the `Resources` folder
* `PlaySound(SoundFile soundFile)`: Load and play a specific sound file

Example:
```csharp
// Play a built-in sound effect
sxr.PlaySound(sxr_internal.ProvidedSounds.Ding);

// Play a custom sound file
sxr.PlaySound("mySound");

// Load and play a specific sound file
SoundFile soundFile = Resources.Load<SoundFile>("soundName");
sxr.PlaySound(soundFile);
```
## **Check Collision**

To check if two objects are colliding using the `CheckCollision` method, you can use one of the following syntaxes:

* `CheckCollision(GameObject obj1, GameObject obj2)`: Check for collision between two specific objects
* `CheckCollision(string obj1, string obj2)`: Check for collision between two objects with specified names

Example:
```csharp
// Check for collision between a cube and a sphere
GameObject cube = GameObject.Find("Cube");
GameObject sphere = GameObject.Find("Sphere");
bool isColliding = sxr.CheckCollision(cube, sphere);
```
## **Distance Between Objects**

To get the distance between two objects using the `DistanceBetween` method, you can use the following syntax:

* `DistanceBetween(GameObject obj1, GameObject obj2)`: Calculate the distance between two specific objects

Example:
```csharp
// Get the distance between a cube and a sphere
GameObject cube = GameObject.Find("Cube");
GameObject sphere = GameObject.Find("Sphere");
float distance = sxr.DistanceBetween(cube, sphere);
```
## **Launch Eye Calibration**

To launch the eye calibration tool using the `LaunchEyeCalibration` method, you can use the following syntax:

* `LaunchEyeCalibration()`: Launchs the SRanipal eye calibration tool and returns a bool depending on if the calibration was successful

Example:
```csharp
// Launch the eye calibration tool
if (sxr.LaunchEyeCalibration())
{
    // Calibration was successful
}
```
## **Controller Visual**

To set the visual state of the controller using the `ControllerVisual` method, you can use one of the following syntaxes:

* `ControllerVisual(bool active, ControlVisualType visualization)`: Set the visual state for a specific controller type

Example:
```csharp
// Enable the left controller's laser UI visual
sxr.ControllerVisual(true, ControlVisualType.LaserLeftUI);
```
## **Send Haptic**

To send haptic feedback to the user using the `SendHaptic` method, you can use one of the following syntaxes:

* `SendHaptic(float amp, float dur, bool rightHand, uint chan)`: Send a haptic pulse

Example:
```csharp
// Send a haptic pulse to the right hand
sxr.SendHaptic(0.5f, 1.0f, true, 0);
```
## **Get Full Gaze Info**

To get the full gaze information using the `GetFullGazeInfo` method, you can use the following syntax:

* `GetFullGazeInfo()`: Get the full gaze information

Example:
```csharp
// Get the full gaze information
string gazeInfo = sxr.GetFullGazeInfo();
```
## **Get Gaze Screen Pos**

To get the gaze screen position using the `GetGazeScreenPos` method, you can use the following syntax:

* `GetGazeScreenPos()`: Get the gaze screen position

Example:
```csharp
// Get the gaze screen position
Vector2 gazePos = sxr.GetGazeScreenPos();
```
## **Input Slider**

To use the input slider using the `InputSlider` method, you can use the following syntax:

* `InputSlider(int min, int max, string questionText, bool wholeNumbers)`: Displays a input slider that the participant can change the value of using a controller or mouse

Example:
```csharp
// Displays Inputslider
sxr.InputSlider(0, 9, $"Rate this on a scale of 0 to 9 [{Number}]", true);
```
## **Input Dropdown**

To use the Input Dropdown using the `InputDropdown` method, you can use the following syntax:

* `InputDropdown(string[] options, string questionText)`: Displays a input Dropdown that the participant can change the value of using a controller or mouse

Example:
```csharp
// Displays InputDropdown
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
sxr.InputDropdown(cars, "Select your favorite car brand");
```
## **Parse Input UI**

To use the Parse InputUI using the `ParseInputUI` method, you can use the following syntax:

* `ParseInputUI<T>(out T output)`: Returns a bool response from either [Input Slider](#Input-Slider) or [Input Dropdown](#Input-Dropdown)

Example:
```csharp
// Displays InputDropdown
sxr.InputSlider(0, 10, "What is your favorite number? [" + favoriteNumber + "]", true);
if (sxr.ParseInputUI(out favoriteNumber)){
    // do something
}
```
In this example, the `ParseInputUI` method returns a boolean value indicating whether the user input was submitted.
## **Display Text**

To display text using the `DisplayText` method, you can use the following syntax:

* `DisplayText(string text, TextPosition position)`: This method displays the specified text in front of the participant.

Example:
```csharp
// All TextPositions: Top, MiddleTop, MiddleBottom, Bottom, TopLeft
// By default, MiddleTop is used if no position is specified
sxr.DisplayText("Hello World", Bottom)
```
## **Hide All Text**

To hide text using the `HideAllText` method, you can use the following syntax:

* `HideAllText()`: This method hides all text created by [DisplayText](#Display-Text).

Example:
```csharp
sxr.DisplayText("Hello World", Bottom);
sxr.HideAllText();
// Hides "Hello World"
```
## **Display Image**

To display a image using the `DisplayImage` method, you can use the following syntax:

* `DisplayImage(string imageName, UI_Position position, bool overridePrevious)`: This method displays an image at the specified location in the VR headset. Images should be placed in **GUI_Images** folder. Do not include the file exenstion when entering imageName (eg use `"Image"` not `"Image.jpeg"`).

Example:
```csharp
//All UI positions FullScreen1, FullScreen2, FullScreen3, FullScreen4, FullScreen5, PartialScreenMiddle1, PartialScreenMiddle2, PartialScreenMiddle3, PartialScreenMiddle4, PartialScreenBottomLeft, PartialScreenBottom, PartialScreenBottomRight, PartialScreenTopLeft, PartialScreenTop, PartialScreenTopRight, PartialScreenLeft, PartialScreenRight, VRcamera
sxr.DisplayImage("Image2", sxr_internal.UI_Position.FullScreen1);
```
## **Hide Image UI**

To hide a image using the `HideImageUI` method, you can use the following syntax:

* `HideImageUI(UI_Position position)` or `HideImageUI()`: This method hides an image created by the [DisplayImage](#Display-Image) method at the specified location within the VR headset. If the method is left blank, the most recent DisplayImage will be hidden.

Example:
```csharp
sxr.DisplayImage("Image2", sxr_internal.UI_Position.FullScreen1);
sxr.HideImageUI();
//hides Image2
```
## **Get Trigger**

To detect when the trigger is pulled using the `GetTrigger` method, you can use one of the following syntaxes:

* `GetTrigger(float frequency)`: Call this method with a frequency parameter to set how often the system checks for a triggered state.
* `GetTrigger()`: Call this method without any parameters to check if the trigger has been pulled at the default frequency. The default frequency is 1 second.

Example:
```csharp
if (sxr.GetTrigger()){
//do something
}
```
## **Stage**

The `Stage` function is a custom implementation that provides a clear and concise description 
of the current state of the 3D environment. This function is written to all data files, 
including eyetracker.csv and cameratracker.csv.

* `SetStage(string stage)`: Call this method with a string as a parameter (examples `Intertrial`, `CS+`, or 
`CS-`) to set the current stage of the experiment.
* `GetStage()`: Call this method without any parameters to retrieve the current stage of the 
experiment as a string.

Example:
```csharp
// Set the current stage to Intertrial
sxr.SetStage("Intertrial");

// Get the current stage and print it
string currentStage = sxr.GetStage();
Debug.Log(currentStage); // Output: "Intertrial"
```

## **Context**

The `Context` function is a custom implementation that provides a clear and concise description 
of the current Context the user is in, in the 3D environment. This function is written to all data files, 
including eyetracker.csv and cameratracker.csv.

* `SetContext(string currentContext)`: Call this method with a string as a parameter (examples `A` or `B`) 
to set the current context of the experiment.
* `GetContext()`: Call this method without any parameters to retrieve the current context of the 
experiment as a string.

Example:
```csharp
// Set the current context to to the value of ActiveContext
sxr.SetContext(ActiveContext.ToString());

// Get the current stage and print it
string currentContext = sxr.GetContext();
Debug.Log(currentContext); // Output: "A"
```

## **Timer**

The `StartTimer` function allows you to set a timer with a specified duration. You can use this 
timer to control the flow of your experiment or task.

* `StartTimer(string timerName, float duration)`: Call this method with two parameters: a 
string representing the name of the timer (e.g., "Timer1", "Intertrial_Timer"), and a float 
value specifying the desired duration of the timer. For example:
```csharp
sxr.StartTimer("Timer1", 10.0f);
//This will start a timer named "Timer1" that lasts for 10 seconds.
```

* `StartTimer(float duration)`: Call this method with a single float parameter representing the 
desired duration of the timer. This is equivalent to calling the previous method without a 
string parameter:
```csharp
sxr.StartTimer(20.0f);
//This will start a timer that lasts for 20 seconds.
```

* `CheckTimer(string timerName)`: Call this method with a single string parameter representing 
the name of the timer you want to check. If the timer has completed, this method returns 
`true`; otherwise, it returns `false`. For example:
```csharp
if (sxr.CheckTimer("Timer1")) {
    Debug.Log("Timer 1 has completed!");
}
//Note that the `CheckTimer` method allows you to check the status of any previously started timer.
```
* `CheckTimer()`: Call this method with no parameters and it will check the default timer. If the timer has completed, this method returns 
`true`; otherwise, it returns `false`. For example:
```csharp
if (sxr.CheckTimer()) {
    Debug.Log("Timer has completed!");
}
```
* `TimePassed(string timerName)`: Call this method with a single string parameter representing 
the name of the timer you want to check. This method returns a float value indicating the 
amount of time that has passed since the `StartTimer(string timerName, float duration)` was started.
```csharp
if (sxr.TimePassed("Timer1") > 2f) {
    Debug.Log("Timer1 has elapsed 2 seconds");
}
```
* `TimePassed()`: Call this method with no parameter to check the default timer. This method 
returns a float value indicating the amount of time that has passed since the `StartTimer` was 
started.
```csharp
if (sxr.TimePassed() > 3f) {
    Debug.Log("Timer1 has elapsed 3 seconds");
}
```
Note that by calling `TimePassed` without an argument, you are checking the default timer. If 
you want to check a specific timer named "Timer1", for example, you need to call it with that 
name as an argument.

# 🧪 ScriptHandler

## **AssignLightingAndDoorControllerForStimulusLocation**

The `AssignLightingAndDoorControllerForStimulusLocation` function is a custom method used to set up the appropriate lighting, door, or elevator controller based on the specified stimulus location and the current context. When the context is set to **A**, the method assigns a door controller. If the context is **B**, it assigns an elevator controller instead.

* `AssignLightingAndDoorControllerForStimulusLocation(StimulusLocation position, ContextType ActiveContext)`: Use this method with the correct `StimulusLocation` and `ContextType` values to configure the corresponding door or elevator controller along with the appropriate light handler.

For example:
```csharp
AssignLightingAndDoorControllerForStimulusLocation(StimulusLocation.Middle, ContextType.B)
// Assigns the appropriate elevator controller and adjusts lighting based on the selected position
```

## **ShutDoor**

The `ShutDoor` method triggers the `ShutDoor` action on the assigned door controller.
Used when the context involves a standard door.

```csharp
// Closes the assigned door
ShutDoor();
```
## **OpenDoor**

The `OpenDoor` method calls the `OpenDoor` function on the assigned door controller.
Used to open the door during context type A.

```csharp
// Opens the assigned door
OpenDoor();
```

## **ShutElevator**

The `ShutElevator` method calls `ShutDoors` on the elevator controller associated with the active location.
Used when context is set to type B.

```csharp
// Closes the elevator doors
ShutElevator();
```

## **OpenElevator**

The `OpenElevator` method triggers the `OpenDoors` function on the assigned elevator controller.

```csharp
// Opens the elevator doors
OpenElevator();
```

## **SetStop**

The `SetStop` method disables the stop flag on the current lighting handler.

```csharp
// Turns off the stop flag in the light handler
SetStop();
```

## **StartLightPattern**

The `StartLightPattern` method begins a coroutine that runs a light pattern in the specified color.

```csharp
// Starts a color light pattern
StartLightPattern(Color.red);
```

## **ChangeLightColor**

The `ChangeLightColor` method immediately changes the color of the active light handler.

```csharp
// Instantly changes light color
ChangeLightColor(Color.green);
```

## **RestAllLights**

The `RestAllLights` method resets all three light handlers (left, middle, right) back to their default state.

```csharp
// Resets all lighting to default
RestAllLights();
```

## **TriggerEntryOpen**

The `TriggerEntryOpen` method opens either a door or an elevator depending on the active context.

* **Context A** → opens a door
* **Context B** → opens an elevator

```csharp
// Opens door or elevator based on context
TriggerEntryOpen(ContextType.B);
```

## **TriggerEntryClose**

The `TriggerEntryClose` method closes either a door or an elevator depending on the active context.

* **Context A** → shuts a door
* **Context B** → shuts an elevator

```csharp
// Closes door or elevator based on context
TriggerEntryClose(ContextType.A);
```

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