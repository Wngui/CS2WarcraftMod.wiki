Particles can spice up your abilities, serving as visual effects in the game world.  

### **Spawning a Particle Effect**  
Use the following helper function to create a particle effect:  

```csharp
private void PlayerHurtOther(EventPlayerHurtOther @event)
{
   var victim = @event.UserId;
   var victimPosition = victim.PlayerPawn.Value.AbsOrigin.Clone();
   var fireParticle = "particles/inferno_fx/molotov_fire01_cheap.vpcf";
   var duration = 10f;
   Warcraft.SpawnParticle(victimPosition, fireParticle, duration);
}
``` 
   
This spawns a **burning fire effect** at the player's position, which disappears after 10 seconds.  

- `duration` is **optional** (default: **5s**).  
- Some effects may have a built-in lifespan and expire naturally.    

A mostly complete list of preloaded particle effects, is available **[here](https://github.com/Wngui/CS2WarcraftMod/blob/master/WarcraftPlugin/Resources/Particles.cs)**, with descriptions. You can also use **Source2Viewer** to explore more effects.  

## Preloading Particles ⚡  
If you want to use a particle that isn't in the provided list, you need to preload it. This is simple—just add the following line to your custom class:  

```csharp
public override List<string> PreloadResources => ["particles/path/name", "particles/path/name2"];
``` 

## Attaching Particles to Players & Entities 🔗  
Particles can be attached to players or entities using the `SetParent` method. 

```csharp
// Spawn the particle effect
particle = Warcraft.SpawnParticle(victimPosition, fireParticle, duration);
particle.SetParent(victim);
``` 

This keeps the particle effect **locked to the player's position**, moving with them automatically.
<img width="839" height="322" alt="particle" src="https://github.com/user-attachments/assets/dd0c4288-760a-40b9-b6b6-07e31800d6ef" />

