This documentation goes over what the config can do and how the user can edit it to their needs. Below is a list of both config features that all classes will use as well as individual class-specific features.

## Features
* **Mod Key:** Used in conjunction with another key (default key: `CTRL`) for more keyboard functionality.
* **Wait Tester:** Checks to see if the server has the wait command enabled.
* **Interp:** Sets the interp for different classes based on if they use projectiles or not.
* **Auto Crouch-Jump:** Automatically crouch-jump when pressing the spacebar.
* **Netgraph:** Provides you with info such as latency (ping in ms), server speeds, fps, interpolation and tickrate when you have pressed the `TAB` key.
* **Viewmodel Toggler:** Toggles the display of the active weapons' viewmodel by pressing the `DELETE` key.
* **Class Switcher:** Uses the `modKey` and keys 1 through 9 to quickly switch classes.
* **Loutout Switcher:** Uses the `modKey` and arrow keys to switch loadouts.
* **Medic/Über Switcher:** Switches between calling for either a Medic or Übercharge when `modKey` has been pressed down or not (default key: `E` to call).
* **Null Cancelling Movement:** Prevents you from pressing two opposing directions, which causes you to stop moving.

## Class-Specific Features
* **Scout**:
  * **Secondary Weapon Toggle**: This allows the Scout to quickly throw the secondary weapon (e.g. mad milk), or switch to the winger for a greater jump height.
* **Soldier**:
  * **Rocket Jump:** A simple rocket jump script that doesn't use the wait command but still provides a decent jump. Jump script bound to `MOUSE2` when toggled on (use `R` to toggle).
* **Demoman**:
  * **Sticky Jump:** A simple sticky jump script based on the Soldier's Rocket Jump script. Jump script bound to `MOUSE2` when toggled on (use `R` to toggle).
* **Engineer**:
  * **Eureka Effect Teleport:** Press `Q` to go to spawn. Hold the `modKey` and Press `Q` to go to the teleporter exit.
* **Spy:**
  * **Taunt:** Automatically decloaks the spy before performing a taunt. Bound to `G`.
  * **Keypad Disguise:** Quickly disguise as a class by pressing `1-9` on the keypad. Pressing the `DELETE` keypad key will switch teams.
  * **Auto Disguise:** Automatically disguises the Spy when clicking `MOUSE1`. If this is not desirable, use `MOUSE3` to perform a normal left-click. Press `R` at any time to disable all auto disguise functions. This script also automatically changes the disguise's current weapon when switching weapons.