# Sections

1. [BuffEffect Interfaces](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#buffeffect-interfaces).
1. [How To Create Buffs](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#how-to-create-buffs).

# How To Create Buffs

1. All Buffs are created in Unity. Right-Click > Create > HBCsystem > Buff. This will create a BuffScriptablObject for you to edit in the inspector  
2. Give the new file a name. Click on the file and edit the values in the inspector  
![image](https://user-images.githubusercontent.com/78826905/210455852-52c59d02-2d79-49e8-a99d-ec8356e8f271.png)
3. After editing the values, you add the desired BuffEffects to the list by pressing the + at the bottom right of the Buff Effect List. Then select the Buff Effect you want. You can add as many BuffEffect as you want, but only one of each type of effect, i.e., only one Stun effect.
4. The Buff can then be added to any Ability_V2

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