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

Note that not all models have physics properties. A trick to using a non-physics model and applying physics to it is to spawn a known physics prop, make it invisible, then use `SetParent` to attach the non-physics model to the invisible physics model.

## Spawning in Front of Player

Right now, we're spawning the prop inside the player, which is not super useful. In most cases, you want to spawn something in front of the player, in the direction they're looking. There's a helper function for that:

```csharp
var distance = 10;
var height = 60;
Vector positionInFront = Player.CalculatePositionInFront(new Vector(distance, distance, height));
```

I think the easiest way to illustrate this is with a picture:

![image](https://github.com/user-attachments/assets/b68898a3-08a7-4a3a-97a0-884f89275811)

- The **red line** is the distance.
- The **green line** is the height.

You can also specify different distances for `x` and `y`, which become offsets if you want to position the prop slightly to the left or right.

## Applying Velocity Away from Player

Now this is great and all, but we want to see this prop go flying. Of course, you can always adjust the prop's velocity properties manually, but if you want to launch it away from the player's viewing angles, here's how:

```csharp
var power = 1800;
Vector velocity = Player.CalculateVelocityAwayFromPlayer(power);
prop.Teleport(null, null, velocity);
```

I use `Teleport` here to apply the velocity, as it's a quick way to do it. It can also be used to adjust the rotation and position.

## Applying Velocity from A to B

If you want to launch the prop towards a specific entity or position, you can use another helper function:

```csharp
var propPosition = prop.AbsOrigin;
var target = victim.PlayerPawn.Value.AbsOrigin;
var time = 1;
Vector velocity = Warcraft.CalculateTravelVelocity(propPosition, target, time);
prop.Teleport(null, null, velocity);
```

You supply the origin, target, and time. The lower the `time` value, the quicker it travels towards the target.