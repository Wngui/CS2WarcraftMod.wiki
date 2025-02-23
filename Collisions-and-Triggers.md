This section will guide you through determining if a point (e.g., a player's position) is inside a specific area, such as the proximity of a trap.
<br/>To achieve this, we use 3D boxes!

### Creating and Visualizing Boxes

```csharp
var height = 50;
var width = 50;
var center = Player.PlayerPawn.Value.AbsOrigin;
var box = Warcraft.CreateBoxAroundPoint(center, width, width, height);

// Show the box for 10 seconds
box.Show(duration: 10);
```

![image](https://github.com/user-attachments/assets/d0cecbb9-b254-43b2-a5d8-b2f01b7680d6)

We create a box around a point, defining its width (length and depth) and height. These units expand outward from the center. Visualizing the box is mostly for debugging purposes. You can optionally specify the duration (default: 5s), color, and line width.

### Checking if Something Has Entered the Box

To check if a player has entered the box, verify if the box contains the player's `AbsOrigin`:

```csharp
public override void OnTick()
{
    // Find players within the area
    var players = Utilities.GetPlayers();
    var playersInBox = players.Where(x => x.PawnIsAlive && box.Contains(x.PlayerPawn.Value.AbsOrigin));

    if (playersInBox.Any())
    {
        Console.WriteLine("Player in Box!");
    }
}
```

In this example, we've placed the check in the `OnTick` method of a `WarcraftEffect` to ensure continuous checking, but this depends on your use case.

### Player Collision Box

You can also convert an entity's collision bounds into a box and visualize it:

```csharp
private void PlayerHurtOther(EventPlayerHurtOther @event)
{
    var playerBox = @event.Userid.PlayerPawn.Value.CollisionBox();
    playerBox.Show(duration: 10);
}
```

![image](https://github.com/user-attachments/assets/badaf5e5-3651-45ad-8ebf-76899bee7a1d)