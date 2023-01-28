# Sections

1. [How To Create Buffs](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#how-to-create-buffs).
1. [General Overview](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#general-overview)
1. [Buff Class](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#buff-class).
1. [BuffEffect Interfaces](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#buffeffect-interfaces).

# How To Create Buffs

1. All Buffs are created in Unity. Right-Click > Create > HBCsystem > Buff. This will create a BuffScriptablObject for you to edit in the inspector  
2. Give the new file a name. Click on the file and edit the values in the inspector  
![image](https://user-images.githubusercontent.com/78826905/210455852-52c59d02-2d79-49e8-a99d-ec8356e8f271.png)
3. After editing the values, you add the desired BuffEffects to the list by pressing the + at the bottom right of the Buff Effect List. Then select the Buff Effect you want. You can add as many BuffEffects as you want.
4. The Buff can then be added to any Ability_V2

# General Overview
The BuffHandler or other container stores a list of buffs. Each buff maintains a reference to a single BuffScriptableObject. Buffs on different BuffHandlers can reference the same BuffScriptableObject and often will. The BuffScriptableObject stores a list of BuffEffects which define how the buff is applied through various interfaces.
![Buff System drawio](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#G1x_ETsnToP5I1QOe_dGSwAanB2v0x85YA)

# Buff Class
The Buff class stores the instance data of a buff like remaining time, last tick, and target. It also maintains a reference to a BuffScriptableObject which it uses to get the name, tick rate, and duration of the buff. It is in charge of **WHEN** a buff starts, ticks, ends, and injects the target into the BuffScriptableObject.

# BuffEffect Interfaces
Each BuffEffect will operate on values defined by an interface. The Stun BuffEffect operates on IStun values:

Stun.cs
```
    public override void StartEffect(IBuff t, float s)
    {
        var target = t as IStun;
        if (target != null)
        {
            target.Stunned++;
        }
    }
```

If the target does not implement the IStun interface, the BuffEffect will do nothing. Every BuffEffect interface extends IBuff, meaning only objects implementing IBuff can be buffed.

Current interfaces:

![BuffEffectInterfaces drawio(1)](https://user-images.githubusercontent.com/78826905/210453093-65dc3415-4491-4a70-be80-ba03bfb39883.png)