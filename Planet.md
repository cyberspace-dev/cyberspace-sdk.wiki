**Description**

A planet is an astronomical body orbiting a star or stellar remnant that is massive enough to be rounded by its own gravity, is not massive enough to cause thermonuclear fusion, and has cleared its neighbouring region of planetesimals.

**Parameters**

* [ ] Targetable
* [X] Movable
* [X] Place for landing

**Abilities**

_Orbital Rotation_ ([Watch](https://www.youtube.com/watch?v=H0-0eLuvLIE))  

The planet rotates in orbit around its star

> Affected: `Planet`  
> Formula: `Speed = 0.08 / Radius`

***

**API References**
``` typescript
class Planet {

    // Receive object details  
    public async explore(): Promise<PlanetDetails>;

}

interface PlanetDetails {

}
```

**Questions**

1. How to receive instance of Planet ?

``` typescript
let planet = await SDK.Sector.get('uuid');
```

2. Describe class