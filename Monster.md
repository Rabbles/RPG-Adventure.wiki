The Monster class properties are;
* A unique ID for the monster
* The name of the monster
* The monsters maximum hit points
* The monsters current hit points 
* The maximum amount of damage the monster can inflict upon the player
* The amount of experience points the player will receive
* The amount of gold the player will receive
```
public int ID { get; set; }
public string Name { get; set; }
public int MaximumHitPoints { get; set; }
public int CurrentHitPoints { get; set; }
public int MaximumDamage { get; set; }
public int RewardExperiencePoints { get; set; }
public int RewardGold { get; set; }