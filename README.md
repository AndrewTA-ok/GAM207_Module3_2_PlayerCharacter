# GAM207 Module 3-2 – Player Character Project
### Andrew Todd Anderson (AndrewTA-ok)

This repository contains my work for **GAM207 – Module 3-2**, where I built a basic Player Character in Unreal Engine 5 using Blueprints. Over the past week, I focused on understanding how Unreal handles player movement, input mappings, and character setup, while also learning proper Git version control workflows for game development.

---

## 🧩 Project Overview

This project implements a simple controllable player character using:
- **Character Blueprint (PlayerCharacter_BP)**
- **Player Controller Blueprint (PlayerController_BP)**
- **Custom GameMode (ArenaMode)**

The character includes:
- A capsule/cylinder collision body
- A forward-facing camera
- Movement logic (MoveForward, MoveRight)
- Look controls (Turn, LookUp)
- Jump action (Jump / StopJumping)

All input mappings were created through **Project Settings → Input**, following the Module 3-2 video.

---

## 🎮 Input Mappings Implemented

### **Axis Mappings**
- **MoveForward** – W (+1), S (–1)
- **MoveRight** – D (+1), A (–1)
- **LookUp** – Mouse Y (–1)
- **Turn** – Mouse X (+1)

### **Action Mappings**
- **Jump** – Spacebar
- **Fire** – Left Mouse Button (placeholder)
- **ShowScore** – Tab (placeholder)

---

## 🛠️ Blueprint Logic Summary

### **Movement**
- Get Control Rotation  
- Break Rotator  
- Forward Vector → Add Movement Input  
- Right Vector → Add Movement Input  

### **Look Controls**
- Add Controller Pitch Input  
- Add Controller Yaw Input  
- Camera set to **Use Pawn Control Rotation**

### **Jump**
- InputAction Jump (Pressed → Jump)
- InputAction Jump (Released → StopJumping)

---

## 📁 Project Structure

This repository contains only the essential Unreal project files.  
Temporary and machine‑specific folders have been excluded using a proper `.gitignore`:

- `Intermediate/`
- `Saved/`
- `DerivedDataCache/`
- `Binaries/`
- `Build/`
- Plugin intermediates

This keeps the repo clean and within GitHub’s size limits.

---

## 🧹 Git Cleanup & History Rewrite (Important)

During initial commits, Unreal Engine generated a **118 MB CachedAssetRegistry file** inside the `Intermediate` folder. GitHub rejects files over **100 MB**, so I had to:

1. Add a proper Unreal `.gitignore`
2. Remove the `Intermediate` folder from Git tracking
3. Rewrite the branch history using `git filter-branch`
4. Force-push the cleaned history to GitHub

This commit is documented in the repo:
## **Additional Unreal Engine Lessons Learned**
## **Throughout this module, I picked up several practical lessons about how Unreal Engine behaves during development. These are small details, but they make a big difference in workflow and understanding how the engine expects the player to interact with the world:**

1. To move the player in the viewport, you must click off the mouse cursor
When entering Play mode, Unreal keeps the mouse cursor active until you click inside the viewport.
Only then does the engine “capture” the mouse so you can:

Look around

Turn the camera

Move the character normally

This is a simple detail, but it’s essential for testing movement.

2. The Play button in the Unreal interface must be used to initialize the world
Movement, input mappings, and Blueprint logic only activate when the level is actually running.
Pressing Play in the Arena level:

Spawns the player

Activates the GameMode

Enables the PlayerController

Starts the input system

Without pressing Play, nothing in the EventGraph will fire.

3. The Blueprint EventGraph is powerful, but takes experience to master
The EventGraph is where:

Input events fire

Movement logic runs

Camera rotation is applied

Jump actions trigger

It’s extremely flexible, but it requires practice to understand:

Execution flow

Node connections

Reroute nodes

Splitting rotators

Passing axis values

This module was my first real experience wiring gameplay logic in the EventGraph.

4. “Use Pawn Control Rotation” is an important setting to remember
In the Camera component, enabling Use Pawn Control Rotation allows the camera to follow the controller’s rotation.
Without this setting:

The camera won’t rotate with the mouse

LookUp and Turn won’t behave correctly

The character feels “locked”

This was a key detail in getting proper first-person/third-person camera behavior.
