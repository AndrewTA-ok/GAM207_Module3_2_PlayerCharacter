⭐ Refined README.md (GAM207 Module 3‑2 Player Character Project)

GAM207 Module 3‑2 – Player Character Project
Andrew Todd Anderson (AndrewTA-ok)
This repository contains my work for GAM207 – Module 3‑2, where I built a basic Player Character in Unreal Engine 5 using Blueprints. Over the past week, I focused on player movement, input mappings, projectile behavior, collision debugging, and proper Git version control workflows for game development.

📌 Module 3‑2 Update: Projectile & Collision Improvements
What I Improved
Projectile now travels at correct speed and distance

Gravity removed for bullet‑like behavior

Collision box added to Target_01

Floor collision restored after accidental override

DestroyActor re‑added to the projectile EventGraph

Game stability improved after fixing an infinite collision loop

What I Learned
How Unreal handles parent–child transforms

How projectile movement interacts with collision

How mesh scaling affects collision accuracy

How to debug floor collision issues

How to stabilize Blueprints after errors

How Unreal’s viewport input capture affects testing

Why “Use Pawn Control Rotation” is essential for proper camera behavior

## **Next Steps**
##  Fix muzzle forward‑vector alignment

##  Confirm projectile spawn transform

##  Review with instructor

##  Continue refining hit detection and target feedback

🧩 Project Overview
This project implements a simple controllable player character using:

Character Blueprint (PlayerCharacter_BP)

Player Controller Blueprint (PlayerController_BP)

Custom GameMode (ArenaMode)

The character includes:

Capsule/cylinder collision body

Forward‑facing camera

Movement logic (MoveForward, MoveRight)

Look controls (Turn, LookUp)

Jump action (Jump / StopJumping)

All input mappings were created through Project Settings → Input, following the Module 3‑2 video.

🎮 Input Mappings Implemented
Axis Mappings
MoveForward – W (+1), S (–1)

MoveRight – D (+1), A (–1)

LookUp – Mouse Y (–1)

Turn – Mouse X (+1)

Action Mappings
Jump – Spacebar

Fire – Left Mouse Button

ShowScore – Tab

🛠️ Blueprint Logic Summary
Movement
Get Control Rotation

Break Rotator

Forward Vector → Add Movement Input

Right Vector → Add Movement Input

Look Controls
Add Controller Pitch Input

Add Controller Yaw Input

Camera set to Use Pawn Control Rotation

Jump
InputAction Jump (Pressed → Jump)

InputAction Jump (Released → StopJumping)

📁 Project Structure & Git Hygiene
This repository contains only essential Unreal project files.
Temporary and machine‑specific folders are excluded using a proper .gitignore:

Intermediate/

Saved/

DerivedDataCache/

Binaries/

Build/

Plugin intermediates

This keeps the repo clean and within GitHub’s size limits.

Git Cleanup & History Rewrite
Unreal Engine generated a 118 MB CachedAssetRegistry file inside Intermediate/.
GitHub rejects files over 100 MB, so I:

Added a proper Unreal .gitignore

Removed Intermediate/ from Git tracking

Rewrote branch history using git filter-branch

Force‑pushed the cleaned history

📚 Additional Unreal Engine Lessons Learned
1. Click inside the viewport to enable movement
Unreal requires the mouse to be “captured” before movement and look controls work.

2. The Play button initializes the world
Blueprint logic, input mappings, and GameMode only activate when the level is running.

3. EventGraph mastery takes practice
Understanding execution flow, node connections, rotator splitting, and axis values is essential.

4. “Use Pawn Control Rotation” matters
Without it, the camera won’t rotate with the controller, breaking look controls.1. Click inside the viewport to enable movement
Unreal requires the mouse to be “captured” before movement and look controls work.
