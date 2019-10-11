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
class Base {

    // receive object details  
    async explore(): Promise<any>;

}

class Planet {

    // sell cargo on the planet for 3rd part players, target - uuid of cargo
    async sell(price: number, target: string): Promise<string>;

    //
    async buy(price: number, expected: string, count: number): Promise<string>;

    //
    async close(uuid: string);

    //
    async make(type: string, level: number): Promise<string>;

}

```