Ray Tracing simulates a beam of light traveling from an origin in a specific direction or towards a target point. It detects if the light is interrupted.

## Tracing in a Direction

To create a simple Ray Trace in the direction the player is looking:

```csharp
Vector result = Player.RayTrace(drawResult: true);
```

<img src="https://github.com/user-attachments/assets/9daa10e7-5085-4375-bc83-abe3e8d50cbf" alt="Ray Trace Example" width="50%" /><br/>
*The ray hits the car in the distance, and returns the exact position of the collision.*

## Tracing Towards a Point

You can also trace from one position to another to check for a clear line of sight. For example, checking if the player can see the soccer ball in Dust2:

```csharp
var ball = Utilities.FindAllEntitiesByDesignerName<CPhysicsPropMultiplayer>("prop_physics_multiplayer").FirstOrDefault();
var ballPosition = ball.AbsOrigin;

// Calculate a position slightly ahead of the player, avoiding their collision box.
var rayStartPosition = Player.CalculatePositionInFront(20, Player.EyeHeight());

var result = RayTracer.Trace(rayStartPosition, ballPosition, true);

if (ball.CollisionBox().Contains(result))
{
   Console.WriteLine("Clear line of sight to the ball!");
}
else
{
   Console.WriteLine("No line of sight to the ball!");
}
```

*We check if the ball's collision box contains the point where the trace ended, to determine if there's a clear line of sight.*

![Line of Sight Example 1](https://github.com/user-attachments/assets/f2c184e7-be0d-424a-a2ac-f64a7a0ddb86)
![Line of Sight Example 2](https://github.com/user-attachments/assets/85891ec9-59da-4d21-9b1f-918e64882714)