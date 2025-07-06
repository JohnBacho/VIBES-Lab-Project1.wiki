<h1 id="overview">Welcome to the VIBES-LAB wiki!</h1>

This research project is a joint collaboration between the Psychology, Neuroscience, and Computer Science departments at Baldwin Wallace University. The aim is to explore fear conditioning and fear extinction using realistic 3D environments developed in Unity.

# **Table of Contents**
### SXR Functions
1. [Play Sound](#play-sound)
2. [Apply Shaders](#apply-shaders)
3. [Modify Object Physics](#modify-object-physics)
4. [Check Collision](#check-collision)
5. [Distance Between Objects](#distance-between-objects)
6. [Set Shader Variables](#set-shader-variables)
7. [Launch Eye Calibration](#launch-eye-calibration)
8. [Controller Visual](#controller-visual)
9. [Send Haptic](#send-haptic)
10. [Get Full Gaze Info](#get-full-gaze-info)
11. [Get Gaze Screen Pos](#get-gaze-screen-pos)
12. [Set If Null](#set-if-null)

## **Play Sound**

To play a sound using the `PlaySound` method, you can use one of the following syntaxes:

* `PlaySound(ProvidedSounds.soundName)`: Play a built-in sound effect (e.g., `.Beep`, `.Buzz`, etc.)
* `PlaySound("soundName")`: Search for a custom sound file with the specified filename in the `Resources` folder
* `PlaySound(SoundFile soundFile)`: Load and play a specific sound file

Example:
```csharp
// Play a built-in sound effect
sxr.PlaySound(ProvidedSounds.Ding);

// Play a custom sound file
sxr.PlaySound("mySound");

// Load and play a specific sound file
SoundFile soundFile = Resources.Load<SoundFile>("soundName");
sxr.PlaySound(soundFile);
```
## **Apply Shaders**

To apply shaders using the `ApplyShaders` method, you can use one of the following syntaxes:

* `ApplyShaders(List<string> shaderNames)`: Apply a list of full-screen shaders by name
* `ApplyShaders(List<int> shaderIndexes)`: Activate a list of shader indexes

Example:
```csharp
// Apply a list of full-screen shaders by name
List<string> shaderNames = new List<string> { "shader1", "shader2", "shader3" };
sxr.ApplyShaders(shaderNames);

// Activate a list of shader indexes
List<int> shaderIndexes = new List<int> { 0, 1, 2 };
sxr.ApplyShaders(shaderIndexes);
```
## **Modify Object Physics**

To modify the physics of an object using the `ModifyObjectsPhysics` method, you can use the following syntax:

* `ModifyObjectsPhysics(GameObject obj, float bounciness, float staticFriction, float dynamicFriction)`: Set the physics properties for a specific object

Example:
```csharp
// Modify the physics of a cube
GameObject cube = GameObject.Find("Cube");
sxr.ModifyObjectsPhysics(cube, 0.5f, 0.1f, 0.2f);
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
## **Set Shader Variables**

To set shader variables using the `SetShaderVariables` method, you can use one of the following syntaxes:

* `SetShaderVariables(string shaderName, string variableName, T value)`: Set a specific shader variable
* `SetShaderVariables(string shaderName, int variableID, T value)`: Set a specific shader variable by ID

Example:
```csharp
// Set a shader variable for a specific shader
sxr.SetShaderVariables("shader1", "variableName", 0.5f);

// Set a shader variable by ID for a specific shader
sxr.SetShaderVariables("shader2", 0, true);
```
## **Launch Eye Calibration**

To launch the eye calibration tool using the `LaunchEyeCalibration` method, you can use the following syntax:

* `LaunchEyeCalibration()`: Launch the eye calibration tool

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
// Send a haptic pulse to the left hand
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
## **Set If Null**

To set a reference to an object if it is null, you can use the `SetIfNull` method with the following syntax:

* `SetIfNull(ref GameObject gameObj, string objectName)`: Set a reference to a specific object if it is null

Example:
```csharp
// Set a reference to a cube if it does not exist
GameObject cube;
if (sxr.SetIfNull(ref cube, "Cube"))
{
    // Cube exists and can be used
}
else
{
    // Cube does not exist
}
```