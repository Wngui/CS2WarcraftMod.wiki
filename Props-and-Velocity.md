## Spawning Props

Spawning props with physics properties can be done like so:

```csharp
var prop = Utilities.CreateEntityByName<CPhysicsPropMultiplayer>("prop_physics_multiplayer");
prop.SetModel("models/props/cs_italy/bananna.vmdl");
prop.DispatchSpawn();

// Optional prop rotation, here it's 90 degrees offset from the player's eye angles
var rotation = new QAngle(0, Owner.PlayerPawn.Value.EyeAngles.Y + 90, 0);

prop.Teleport(Player.PlayerPawn.Value.AbsOrigin.Add(z: 35), rotation, new Vector());
```

Ensure the props are preloaded, add the following line to your custom class
```csharp
public override List<string> PreloadResources => ["models/props/cs_italy/bananna.vmdl"];
``` 

**Tip:** Not all models have physics properties. To add physics to a non-physics model, spawn a physics-enabled prop, make it invisible, and use `SetParent` to attach the non-physics model to it.

## Spawning in Front of Player

Right now, we're spawning the prop inside the player, which is not super useful. In most cases, you want to spawn something in front of the player, in the direction they're looking:

```csharp
var distance = 10;
var height = 60;
Vector positionInFront = Player.CalculatePositionInFront(new Vector(distance, distance, height));
```

**Red line** is the distance. <br/>
**Green line** is the height.
![image](https://github.com/user-attachments/assets/b68898a3-08a7-4a3a-97a0-884f89275811)

You can also specify different distances for `x` and `y`, which become offsets if you want to position the prop slightly to the left or right.

## Applying Velocity Away from Player

Now this is fine, but we want to see this prop go flying! You can always adjust the prop's velocity properties manually, but if you want to launch it away from the player's viewing angles, here's how:

```csharp
var power = 1800;
Vector velocity = Player.CalculateVelocityAwayFromPlayer(power);
prop.Teleport(null, null, velocity);
```

`Teleport` is used here to apply the velocity, as it's a quick way to do it. It can also be used to apply rotation and position.

![image](https://github.com/user-attachments/assets/e6d44932-3bd8-4363-aadd-454792ffff95)


## Applying Velocity from A to B

If you want to launch the prop towards a specific entity or position, you can use:

```csharp
var propPosition = prop.AbsOrigin;
var target = victim.PlayerPawn.Value.AbsOrigin;
var time = 1;
Vector velocity = Warcraft.CalculateTravelVelocity(propPosition, target, time);
prop.Teleport(null, null, velocity);
```

Supply the origin, target, and time. The lower the `time` value, the quicker it travels towards the target.

![image](https://github.com/user-attachments/assets/1cf5c22e-bd53-486f-a3d5-90841f100aab)
