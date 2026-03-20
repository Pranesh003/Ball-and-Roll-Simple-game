
#Demo video
https://github.com/user-attachments/assets/7e128608-555c-44d0-a612-01a6133ec9cd


# Ball and Roll Simple Game

![Game Banner](https://img.shields.io/badge/Unity-2022+-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)

A simple, fun, and engaging 3D game built with Unity! The objective is simple: navigate your player to collect objects while evading the chasing enemy. 

## 🎮 Gameplay Overview

- **Player:** The user controls a rolling ball using standard inputs (keyboard/controller).
- **Goal:** Collect all the required PickUp objects (Count >= 2) to win the game.
- **Enemy:** An AI-controlled enemy uses Unity's `NavMeshAgent` to constantly track and chase the player.
- **Win Condition:** Collect enough PickUp objects before the enemy catches you.
- **Lose Condition:** Collide with the enemy.

---

## 🏗️ Architecture & Flowcharts

The following flowcharts describe the core loop and mechanics of the game.

### 1. Game State Flow

```mermaid
graph TD
    A[Start Game] --> B[Initialize Player & Enemy]
    B --> C[Player Movement Loop]
    C --> D{Collision Detected?}
    
    D -- Yes, with PickUp --> E[Increase Score]
    E --> F{Score >= 2?}
    F -- Yes --> G[WIN: Destroy Enemy, Show 'You Win']
    F -- No --> C
    
    D -- Yes, with Enemy --> H[LOSE: Destroy Player, Show 'You Lose']
    
    D -- No --> C
```

### 2. Player Controller Logic

```mermaid
flowchart LR
    Input[Player Input] --> Move(Apply Force to Rigidbody)
    Move --> UpdatePos[Update Speed & Position]
    UpdatePos --> Check[Trigger/Collision Checks]
    Check -->|Trigger PickUp| UpdateUI(Update Score UI)
    Check -->|Collide Enemy| GameEnd(Trigger Lose State)
```

### 3. Enemy AI Logic

```mermaid
sequenceDiagram
    participant Enemy
    participant NavMeshAgent
    participant Player
    
    loop Every Frame Update
        Enemy->>Player: Get Current Position
        Enemy->>NavMeshAgent: SetDestination(Player.position)
        NavMeshAgent-->>Enemy: Calculate Path & Move
    end
```

---

## 🛠️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Pranesh003/Ball-and-Roll-Simple-game.git
   ```
2. **Open in Unity:**
   - Launch Unity Hub.
   - Click **Add** and select the cloned folder.
   - Open the project using an appropriate Unity Editor version (recompilation might occur if versions differ).
3. **Play the Game:**
   - Open the main scene located in `Assets/Scenes/`.
   - Click the **Play** button at the top of the Unity Editor.

---

## 📁 Project Structure

- `Assets/Scripts/PlayerController.cs`: Handles player movement, input detection, and collision with pickups/enemies.
- `Assets/Scripts/EnemyMovement.cs`: Uses Unity's AI features (`NavMeshAgent`) to track player position.
- `Assets/Scripts/CameraController.cs`: Ensure the camera follows the player smoothly.
- `Assets/Scripts/Rotator.cs`: Applies continuous rotation to the collectible PickUp items.

---

### Credits
Developed by Pranesh003
