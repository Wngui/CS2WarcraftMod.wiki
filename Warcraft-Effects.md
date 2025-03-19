Warcraft effects are advanced timers used for abilities with timed effects or triggers at specific intervals. To create an effect, extend the `WarcraftEffect` base class in your hero class. Each effect requires an `owner`, with other base parameters being optional (explained below).

It can look a little scary at first, but I promise you'll get the hang of it quickly!

## Example: Mana Shield Effect

Below is an example of an effect that adds armor to the player every tick for a specified duration:

```csharp
internal class ManaShieldEffect(CCSPlayerController owner, float duration, float onTickInterval) 
    : WarcraftEffect(owner, duration: duration, onTickInterval: onTickInterval)
{
    public override void OnStart()
    {
        if (Owner.PlayerPawn.Value.ArmorValue == 0)
        {
            Owner.GiveNamedItem("item_assaultsuit");
            Owner.SetArmor(1);
        }
    }

    public override void OnTick()
    {
        if (Owner.PlayerPawn.Value.ArmorValue < 100)
        {
            Owner.SetArmor(Owner.PlayerPawn.Value.ArmorValue + 1);
        }
    }

    public override void OnFinish() { }
}
```

Create and start the effect, it will run OnTick() every 1s, and continue until 20s has passed.

```csharp
private void PlayerSpawn(EventPlayerSpawn @event)
{
    var duration = 20;
    var tickRate = 1;
    new ManaShieldEffect(Player, duration, tickRate).Start();
}
```

- **`OnStart()`**: Called when the effect starts. Use for setup.
- **`OnTick()`**: Runs at the defined `onTickInterval` (default: every 0.25s).
- **`OnFinish()`**: Called when the effect ends (either by duration or destruction).

## Automatic Destruction

Effects are automatically destroyed on these events:
- Owner death
- Round end
- Owner changes race
- Owner disconnects
- Owner spawns (effects are destroyed before `EventPlayerSpawn` triggers).

You can customize destruction conditions in the base constructor, e.g.:

```csharp
/*..*/ : WarcraftEffect(owner, destroyOnDeath: false)
```
## Manual Destruction
To end an effect early, call `Destroy()`.<br>
By default the `OnFinish()` method is also executed when an effect is destroyed, but can be disabled with `finishOnDestroy = false`.

## Getting Active Effects

To get a list of globally active effects, you can use this method:

```csharp
WarcraftPlugin.Instance.EffectManager.GetEffects();
```

or if you're looking for a particular effect type, owned by you:

```csharp
WarcraftPlugin.Instance.EffectManager.GetEffectsByType<FlameStrikeEffect>().Where(x => x.Owner.Handle == Player.Handle);
```

## Best Practices & Tips

- Always refer to property names (e.g., `Owner`) instead of constructor values (e.g., `owner`) to avoid warnings.
- Use WarcraftEffects where possible as it reduces complexity and handles cleanup automatically.
- If duration is not set, the effect will run indefinitely, or until automatic destruction is triggered.
- Don't instantiate WarcraftEffects in anonymous timer methods, crashes may occur.