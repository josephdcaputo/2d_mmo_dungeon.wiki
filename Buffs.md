# Sections

1. [How To Create Buffs](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#how-to-create-buffs).
1. [General Overview](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#general-overview)
1. [Buff Class](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#buff-class).
1. [BuffEffect Interfaces](https://github.com/josephdcaputo/2d_mmo_dungeon/wiki/Buffs#buffeffect-interfaces).

# How To Create Buffs

1. All Buffs are created in Unity. Right-Click > Create > HBCsystem > Buff. This will create a BuffScriptablObject for you to edit in the inspector  
2. Give the new file a name. Click on the file and edit the values in the inspector  
![image](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Buff%20System.drawio#R7Vpde5owFP41Xm4PSQD1slbbfbh1ndvaXaYSkTUSF2LV%2FfolEgQkVelEcduV5OQkIe95z%2BFNHhvocrK45ng6%2FsA8QhvQ8hYN1G1ACGxkyx9lWcaWFgSxweeBp51SwyD4RbTR0tZZ4JEo5ygYoyKY5o1DFoZkKHI2zDmb591GjOZXnWKfFAyDIaZF613giXGyi2Zqf0MCf5ysDNx23DPBibPeSTTGHptnTKjXQJecMRE%2FTRaXhCrwElzu3i7vaP%2FRvX53G%2F3EXzvvv3z89iqe7KrMkPUWOAnFi6e%2BHXS%2B3jrdbv%2FGJ599exh%2B%2BTjTQ6wnTGcarwZ0qVykM2JyLblpsdRIuj9nLOl4Fa3ifCEdoDOVXOmk%2FfLJV7%2Bd2Wj0BoceJTyZU75cPG3soWFdrwA5m4UeUe9rye75OBBkMMVD1TuX7JS2sZhQ2QLyEdPAD%2BXzUIIil0CdJ8JFIAN%2FoTsEm64X2YmdxljNQRYZ5mgsrwmbEMGX0kX32khjp%2FMCOLo9T1mGkiQYZxhmu9qINbP99dxp9OSDDqA5mJRGXfZIPnzi9u3o8embfX%2Fj%2FDPBLARp3%2Fg%2BG0wAoFO3aDqFaKogDIY8mAr8QMnNww9VL%2F8IdhVAXbIlAEXUJ4HnqYkrA74FdmcRdAy4A1ged6YRsyh%2BIDQe1sdLwvVetlbKXDnQ8StXkeWDfoMSBRoWk1rRoB9EFYf%2Bueq5BZxS5dPNBx66hsC7hsAju6qEAzVAekeG7WamqbY5R4T62RyD%2B%2BQYPEmOudV%2BNyv5YO7LDVg6Mdt5ttiwyBbQNrClWVleggJUxJMaXzcZF2PmsxDTXmrt5MFMffpMZdsKwh9EiKVOTDwTLA8wWQTiPvP8XU312tGt7kLPvGosk0Yo93ufbWRGqWY6bNVKxkWCy10nxxOk%2BBVQesko46v9IstqYSv1zPU4zVVPjJECpmT10AyJ2IwPyTZHLUgE5j4Ru4RLkV%2BcUCyCp%2FzrmciyGnrBOV5mHKYsCEWUmfmTMqS0bTbztEWukyXeTv%2FkvJoSNX6DlLbrrezF5K0Q%2Fq80pkqD0BErjXkPTaME6I1GB1falaHaasLX%2BbOMbcI1oWLuLFMVrrZZWp05rqh5clzRX4krOCKuZsUBC%2BAdQ3EcTD0k2iURKN%2BzYsWoXDb0BnjAgECz3nB7F1fH0BtJdLN6Y0vV%2FlPBUVAIrU1F0d6gW7wDPSplXFnlsnkFYjuHVSJmhqOTMLw0LytT1GfFcPuZElqtpN4kZpIA1RLT%2Fk%2FMMyImqgUx0RHObgkmdbqPr0KObX6N2kUxdrAL%2Bf1Kgl0A%2FlwOzS%2B6zYVb4wNA64SnZmN82rWp2Ptez4FyNbv8ZVyxyh%2ByZm%2FLkt0l2zLzq9qSDYBV7n6uMMA5iiy2TsnlMlfNZ3Fl7Naak5tXwLZT7sr4OIx06sJIUEltrZse3vZXjJrKYWC5B9XDspn%2BqS12T%2F8aiHq%2FAQ%3D%3D)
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