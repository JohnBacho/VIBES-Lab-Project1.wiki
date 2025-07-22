# **📚 Table of Contents**

## 🧩 ScriptHandler Overview

`ScriptHandler.cs` acts as a central interface that simplifies interaction with multiple environment control systems—including doors, elevators, and lighting. It consolidates these functionalities into a single script, enabling easier management of environment behavior based on context and stimulus location.

---

## ✅ Available Functions

### 🚪 Door Controls
1. [ShutDoor](#shutdoor)  
2. [OpenDoor](#opendoor)

### 🛗 Elevator Controls
3. [ShutElevator](#shutelevator)  
4. [OpenElevator](#openelevator)

### 💡 Lighting Controls
5. [SetStop](#setstop)  
6. [StartLightPattern](#startlightpattern)  
7. [ChangeLightColor](#changelightcolor)  
8. [RestAllLights](#restalllights)

### 🧠 Context-Based Behavior
9. [AssignLightingAndDoorControllerForStimulusLocation](#assignlightinganddoorcontrollerforstimuluslocation)  
10. [TriggerEntryOpen](#triggerentryopen)  
11. [TriggerEntryClose](#triggerentryclose)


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
