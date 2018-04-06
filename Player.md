The Player class is going to be very simple. The only things we care about it (for now) are:

* The player’s current hit points (in case they’ve lost any during battle)
* The player’s maximum hit points (when they are fully healed)
* The amount of gold the player has
* The amount of experience points the player has
* The player’s current level

```
public int CurrentHitPoints { get; set; }
public int MaximumHitPoints { get; set; }
public int Gold { get; set; }
public int ExperiencePoints { get; set; }
public int Level { get; set; }