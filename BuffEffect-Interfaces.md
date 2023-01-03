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