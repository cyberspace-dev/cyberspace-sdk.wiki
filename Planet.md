### **Description**

A planet is an astronomical body orbiting a star or stellar remnant that is massive enough to be rounded by its own gravity, is not massive enough to cause thermonuclear fusion, and has cleared its neighbouring region of planetesimals.

### **Parameters**

* [ ] Targetable
* [X] Movable
* [X] Place for landing

### **Abilities**

_Orbital Rotation_ ([Watch](https://www.youtube.com/watch?v=H0-0eLuvLIE))  

The planet rotates in orbit around its <a href="star">Star</a>

> Affected: `Planet`  
> Formula: `Speed = 0.08 / Radius`

### **Types**

``` typescript
interface IDetails {

}

class Base {

    // receive object details  
    async explore(): Promise<IDetails>;

}

class Planet extends Base {

    // make cargo by type and level
    async make(type: string, level: number): Promise<string>;

    // sell cargo on the planet for 3rd part players, target - uuid of cargo
    async sell(price: number, target: string): Promise<string>;

    // buy cargo from 3rd part players, expected - CargoType
    async buy(price: number, expected: string, count: number): Promise<string>;

    // close the deal by uuid
    async close(uuid: string);

}

```

### **Questions**

1. How do i receive instance of Planet ?

``` typescript
let planet = await SDK.Sector.get('uuid');
```

2. Describe class