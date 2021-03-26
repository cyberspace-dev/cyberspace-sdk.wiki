### **Description**

A planet is an astronomical body orbiting a star or a stellar remnant that is massive enough to be rounded by its own gravity, is not massive enough to cause thermonuclear fusion, and has cleared its neighbouring region of planetesimals.

### **Specification**

* [ ] Targetable
* [X] Moving / Movable
* [X] Place for landing

### **Abilities**

_Orbital Rotation_ ([Watch](https://www.youtube.com/watch?v=2lFcXFvXCgw))  

The planet rotates in orbit around its <a href="star">Star</a>

> Affected: `Planet`  
> Formula: `Speed = 0.02 / Radius`

_Population Growth_

The planet generates +1 million population and produces minerals every 10 minutes.

> Affected: `Planet`  
> Formula: `Minerals += population (every 10 mins)`

### **Types**

``` typescript
enum CargoType {
    MINERALS  = 'MINERALS',
    HULL      = 'HULL',
    ENGINE    = 'ENGINE',
    TANK      = 'TANK',
    RADAR     = 'RADAR',
    SCANNER   = 'SCANNER',
    DROID     = 'DROID',
    GRIPPER   = 'GRIPPER',
    PROTECTOR = 'PROTECTOR',
    WEAPON    = 'WEAPON',
    ARTIFACT  = 'ARTIFACT'
}

interface IDeal {
    price     : number,
    expected? : CargoType,
    uuid      : string,
    type      : string,
    target?   : string,
    count?    : string
}

interface IPlanetDetails {
    uuid  : string,
    type  : string,
    owner : string,
    body  : {
        vector  : {x: number, y: number, a: number},
        view    : string;
        size    : number;
        balance : number;
        ctzn    : number,
        radius  : number,
        deals   : Array<IDeal>;
    },
    nodes : Array<Ship | Cargo>
}

class Planet {

    async explore(): Promise<IPlanetDetails>;

    async make(type: CargoType, level: number): Promise<string>;

    async sell(uuid: string, price: number): Promise<string>;

    async buy(expected: CargoType, price: number, count?: number): Promise<string>;

    async close(uuid: string);

}

```

### **Methods**

``` javascript
explore(): Promise<IPlanetDetails>
[ACCESS_DENIED]
```
Method returns <a href="planet">PLANET</a> details.
***
``` javascript
make(type: CargoType, level: number): Promise<string>
[ACCESS_DENIED, INCORRECT_PAYLOAD, MINERALS_ARE_MISSING, NOT_ENOUGH_MINERALS]
```
This method initiates the procedure of creating a <a href="cargo">CARGO</a> with the specified type and generation and returns uuid of the <a href="cargo">CARGO</a>. It consumes <a href="minerals">MINERALS</a>. Declared amount of <a href="minerals">MINERALS</a> must be on the <a href="cargo">PLANET</a> at the time the method is called. The quantity is shown in the table below.

| Quality  | Level | Amount |
| - | - | - |
| Trash  | 1 | 100 |
| Low  | 2  | 200 |
| Medium | 3 | 400 |
| High | 4 | 800 |
| Best | 5 | 1600 |
| Perfect | 6 | 3200 |
| Ultra | 7 | 6400 |
| Incredible | 8 | 12800 |
``` typescript
[INCORRECT_PAYLOAD]
// You're sending incorrect type or level
[MINERALS_ARE_MISSING]
// [MINERAL] doesn't exist on the [PLANET]
[NOT_ENOUGH_MINERALS]
// [MINERAL] counts are not as expected for this level
```
***
``` javascript
sell(uuid: string, price: number): Promise<string>
[ACCESS_DENIED, INCORRECT_DATA, CARGO_DOESNT_EXIST]
```
This method creates a deal for the sale of <a href="cargo">CARGO</a> on the <a href="cargo">PLANET</a> with the specified uuid and price. Returns uuid of the deal.
``` typescript
[INCORRECT_DATA]
// You're sending incorrect uuid or price, the price must be a positive integer
[CARGO_DOESNT_EXIST]
// The [CARGO] with this uuid doesn't exist on the [PLANET]
```
***
``` javascript
buy(expected: CargoType, price: number, count?: number): Promise<string>
[ACCESS_DENIED, INCORRECT_DATA]
```
This method creates a deal for the purchase of <a href="cargo">CARGO</a> on the <a href="planet">PLANET</a> with the specified type and price. Returns uuid of the deal.
``` typescript
[INCORRECT_DATA]
// You're sending incorrect type, price or count
```
***
``` javascript
close(uuid: string)
[ACCESS_DENIED, DEAL_DOESNT_EXIST]
```
This method closes a deal by uuid.
``` typescript
[DEAL_DOESNT_EXIST]
// The deal with this uuid does not exist on [PLANET]
```

### **Commands (can be executed by ship.apply)**

```typescript 
CommandType.COLONIZATION
[PLANET_IS_INHABITED, SYSTEM_SHOULD_BE_RED, REQUIRED_EMBRYO]
```
Consumes <a href="artifact">ARTIFACT</a> Embryo and makes the <a href="planet">PLANET</a> habitable. In addition, you get full control of the <a href="planet">PLANET</a>.
``` typescript
[PLANET_IS_INHABITED]
// You cannot colonize an already inhabited [PLANET]
[SYSTEM_SHOULD_BE_RED]
// You cannot colonize a [PLANET] that is in a protected [SYSTEM]
[REQUIRED_EMBRYO]
// You don't have [ARTIFACT] Embryo on your [SHIP]
```
***
```typescript 
CommandType.EXTERMINATION
[PLANET_IS_UNINHABITED, SYSTEM_SHOULD_BE_RED, REQUIRED_VIRUS]
```
Consumes <a href="artifact">ARTIFACT</a> Virus and makes the <a href="planet">PLANET</a> uninhabited. In addition, the previous owner of the <a href="planet">PLANET</a> loses control over it.
``` typescript
[PLANET_IS_UNINHABITED]
// You cannot exterminate an already uninhabited [PLANET]
[SYSTEM_SHOULD_BE_RED]
// You cannot colonize a [PLANET] that is in a protected [SYSTEM]
[REQUIRED_VIRUS]
// You don't have [ARTIFACT] Virus on your [SHIP]
```