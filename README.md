# GAME_PROGRAM-EXP-6
# AI Random Roam with Chase - Unreal Engine
## NAME: KAVIRAJ P
## RG.NO:212225230135
# Aim:
To create an AI character in Unreal Engine that roams randomly within a NavMesh area and chases the player when they come within a certain range, using Behavior Trees, Blackboard, and AI Perception.

# Procedure:
1. Setup Navigation:
• Add a NavMeshBoundsVolume to your level and scale it to cover the roamable area. • Press P to confirm the green nav area is visible (indicating navigable space).

2. Create AI Character:
• Create a Blueprint character (e.g., BP_AIEnemy) with a skeletal mesh and AIController class. • Create an AI Controller Blueprint (e.g., BP_AIController) and assign it to the character.

3. Enable AI Perception:
• In BP_AIController, add an AIPerception component. • Configure a Sight sense (set detection range, lose sight range, peripheral vision angle). • Bind OnPerceptionUpdated to update a blackboard value (e.g., CanSeePlayer and PlayerActor).

# Set Up Blackboard:
Create a Blackboard with the following keys:
• TargetLocation (Vector) • PlayerActor (Object) • CanSeePlayer (Bool)

Create Behavior Tree (BT_AI)
Structure it like this:
  Root
    └── Selector
          ├── Sequence (Chase Player)
          │   ├── Blackboard Check: CanSeePlayer == true
          │   └── Move To: PlayerActor
          └── Sequence (Random Roam)
          ├── Task: Find Random Location → TargetLocation
          └── Move To: TargetLocation
Custom Task: Find Random Location
• Create a new BTTask_BlueprintBase to get a random reachable point using: • UNavigationSystemV1::GetRandomReachablePointInRadius() • Set the result to the TargetLocation blackboard key.

Test the AI
• Add a player character to the level. • Place the AI enemy in the map and assign its controller and behavior tree. • Press Play: the AI should roam when the player is far and chase the player when within sight.

# Output:
<img width="820" height="555" alt="Screenshot 2026-09-08 174106" src="https://github.com/user-attachments/assets/6d645c48-5459-41a6-a383-4a33e83ed8e6" />
<img width="772" height="305" alt="Screenshot 2026-09-08 174159" src="https://github.com/user-attachments/assets/85320775-0e7c-46ae-9f2a-e0433394d438" />
<img width="767" height="222" alt="Screenshot 2026-09-08 174203" src="https://github.com/user-attachments/assets/29ea0eb3-b7fd-4939-9b1c-510b37e0cf4b" />

# Result:
The AI character roams randomly within a defined area. When the player enters its sight range, the AI stops roaming and begins to chase the player until the player is out of sight, after which it resumes roaming.
