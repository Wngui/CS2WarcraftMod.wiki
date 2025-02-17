## Event-Driven

When implementing your custom hero, you often want to respond to in-game events by executing designated methods. This event-driven approach lets you add custom behavior based on game-specific actions.

### Registering Event Hooks
Within your hero class's `Register()` method, you can subscribe to events. For example, to run a method every time your hero spawns, use:

```csharp
public override void Register()
{
    HookEvent<EventPlayerSpawn>(PlayerSpawn);
}
```
This triggers `PlayerSpawn(EventPlayerSpawn spawnEvent)` every time your hero spawns, providing event-specific data.  
```csharp
private void PlayerSpawn(EventPlayerSpawn spawn)
{
    Console.WriteLine("MonkeyDude has spawned!");
}
```

If you want to trigger an event whenever you **deal damage** to another player, hook into `EventPlayerHurtOther` and create a corresponding method:  

```csharp
private void PlayerHurtOther(EventPlayerHurtOther @event)
{
    Console.WriteLine("MonkeyDude has just shot: " + @event.Userid.PlayerName);
}
``` 

Most player-specific events contain a `Userid`, but its reference **depends on the context**. In this case, it refers to **the player you just shot**.  

The editor will suggest available events when you start typing `Event` in the hook.  

## Validity Checking
Proper validity checks are **crucial** to prevent **exceptions** or **server crashes**.  

### **Key Checks to Use:**  
- `player.IsValid()` → Ensures **both** the player and pawn are valid.  
- `player.IsAlive()` → Same as `IsValid()`, but **also** checks if the pawn is alive.  

### **Warning ⚠️**  
**Never** reference events directly inside **anonymous timer functions**—this will lead to crashes!  

## Hook Modes  
You can optionally set `HookMode` to `Post`, which runs the method **after** the event occurs. However, in most cases it can be left as the default `Pre`.
```csharp
HookEvent<EventPlayerSpawn>(PlayerSpawn, HookMode.Post);
```