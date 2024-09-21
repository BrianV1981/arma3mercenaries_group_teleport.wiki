### Script Description: Group Teleportation with Confirmation Dialog

This script provides functionality to teleport AI-controlled group members to a safe position near the player after displaying a confirmation dialog. It is designed to streamline the process of regrouping AI units, allowing players to recall their teammates in various mission scenarios. The script features a simple confirmation dialog to prevent accidental actions and ensures that only AI units are teleported.

#### **Functionality**:
1. **Confirmation Dialog**:
   - A confirmation dialog asks the player, "Are you sure you want to recall your group members?" with options to confirm or cancel the recall.

2. **Safe Position Calculation**:
   - Upon confirmation, the script calculates a **safe position** near the player using the `BIS_fnc_findSafePos` function, ensuring that AI units are teleported to a safe and obstacle-free area.

3. **Selective AI Teleportation**:
   - Only AI-controlled units from the player's group are teleported to the calculated position, ensuring human players are unaffected.

4. **Player Feedback**:
   - The player is notified via on-screen hints whether the recall was successful or canceled.

#### **Features**:
- **User-Friendly Confirmation**: Prevents unintended recalls by confirming the action with the player.
- **Dynamic Safe Positioning**: Automatically finds a safe location for the group near the player.
- **Selective Teleportation**: Only AI units are moved, preserving human player positions.
- **Visual Feedback**: On-screen hints notify the player of the action taken.

#### **Use Cases**:
1. **Tactical Group Regrouping**: Quickly recall dispersed AI teammates.
2. **Emergency Situations**: Instantly pull AI units to safety during dangerous encounters.
3. **Navigating Complex Terrain**: Regroup AI units when they struggle with pathfinding.
4. **Training/Testing Environments**: Reposition AI after testing different scenarios.

---

### Installation Instructions

The script can be executed differently depending on how you want to trigger the group recall. Below are two methods: using an **in-game object with addAction** or triggering it via the **ACE self-interaction menu**.

---

#### **Method 1: Executing via an AddAction on an In-Game Object**

You can attach the script to an in-game object, such as a laptop, and trigger the group teleport action when the player interacts with the object.

##### Steps:
1. **Place the following code** in the object’s initialization field (or execute it via a script like `init.sqf`):
   
   ```sqf
   // Example using an in-game object named "recallGroupCPU_1" (a laptop)
   recallGroupCPU_1 addAction ["Recall Group", "arma3mercenaries\group_teleport\groupTeleport.sqf", [], 1.5, false, true, "", "_this distance recallGroupCPU_1 < 5"];
   ```

2. **Remove the Action After Use**:
   - If you want to make the action only available once per server restart, add the following line in the script to remove the action after it’s used:

   ```sqf
   recallGroupCPU_1 removeAction _this select 2;
   ```

#### Example Scenario:
- You have a laptop (object `recallGroupCPU_1`) that the player can interact with to recall their group when they are within 5 meters of the object. If the removeActiona code snippet was added, once the action is used, it disappears until the server is restarted.

---

#### **Method 2: Executing via ACE Self-Interaction Menu**

You can also add the group recall action to the **ACE self-interaction menu**, allowing the player to trigger the script directly from their interaction menu.

##### Steps:
1. **Place the following code** in the `initPlayerLocal.sqf` file:

   ```sqf
   // Create the action for the ACE self-interaction menu
   _action = ["groupTeleport","Group Recall","",{execVM "arma3mercenaries\group_teleport\groupTeleport.sqf"},{true}] call ace_interact_menu_fnc_createAction;
   
   // Add the action to the ACE Self Actions menu
   [player, 1, ["ACE_SelfActions"], _action] call ace_interact_menu_fnc_addActionToObject;
   ```

2. **Explanation**:
   - **_action**: Defines the ACE action. The action is labeled "Group Recall," and when triggered, it runs the `groupTeleport.sqf` script.
   - **ACE Menu Integration**: The action is added to the **ACE Self Actions** menu for the player.

#### Example Scenario:
The player opens the ACE self-interaction menu, finds the **Group Recall** option, and selects it to recall all AI group members to their location.

---

### Conclusion

This script is flexible and can be used in a variety of situations, including both object-based interactions and through the ACE interaction menu. Whether using it for immersive scenarios where players interact with in-game objects or for streamlined gameplay via ACE, the script provides a quick and effective way to recall AI units to the player's location.