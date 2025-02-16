## Event-Driven Architecture

In this environment, your code responds to in-game events by executing designated methods. This event-driven approach lets you add custom behavior based on game-specific actions.

### Registering Event Hooks
Within your hero class's `Register()` method, you can subscribe to events. For example, to run a method every time your hero spawns, use:

```csharp
HookEvent<EventPlayerSpawn>(PlayerSpawn);
```
This triggers `PlayerSpawn(EventPlayerSpawn spawnEvent)` every time your hero spawns, providing event-specific data.  

The editor will suggest available events when you start typing `Event` in the hook.  

## Hook Modes  
You can optionally set `HookMode` to `Post`, which runs the method **after** the event occurs. However, in most cases it can be left as the default `Pre`.
