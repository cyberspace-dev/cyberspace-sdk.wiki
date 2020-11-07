### **Description**

A starship, starcraft or interstellar spacecraft is a theoretical spacecraft designed for traveling between planetary systems, as opposed to an aerospace-vehicle designed for orbital spaceflight or interplanetary travel.

### **Specification**

* [X] Targetable
* [X] Moving / Movable
* [ ] Place for landing

### **Abilities**

_Escape_ ([Watch](https://www.youtube.com/watch?v=Uf5IF5vN08k))

Ship escapes from the planet into space.

> Affected: `Ship`  

_Landing_ ([Watch](https://www.youtube.com/watch?v=DKllNJD-nVs))

Ship enters the atmosphere of the planet.

> Affected: `Ship`  

_Drop_ ([Watch](https://www.youtube.com/watch?v=J4CoNlh9gy8))

Drop cargo into the space.

> Affected: `Ship`  

_Warp_ ([Watch](https://www.youtube.com/watch?v=qcMMSCskKZc))

Warp to another star system.

> Affected: `Ship`  

_Attack_ ([Watch](https://www.youtube.com/watch?v=XdKpRDNGOT8))

Attack a target with a selected weapon.

> Affected: `Ship`  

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

enum CommandType {
    INFO          = 'INFO',
    DEPOSIT       = 'DEPOSIT',
    DEPOSIT_CLOSE = 'DEPOSIT_CLOSE',
    CREDIT        = 'CREDIT',
    CREDIT_REPAY  = 'CREDIT_REPAY',
    GET_EMBRYO    = 'GET_EMBRYO',
    GET_VIRUS     = 'GET_VIRUS',
    COLONIZATION  = 'COLONIZATION',
    EXTERMINATION = 'EXTERMINATION'
}

interface ISlot {
    uuid: string,
    type: CargoType
}

interface IShipDetails {
    uuid  : string,
    type  : string,
    owner : string,
    body  : {
        vector    : {x: number, y: number, a: number},
        view      : string;
        size      : number;
        balance   : number,
        hull      : ISlot;
        engine    : ISlot;
        tank      : ISlot;
        radar     : ISlot;
        scanner   : ISlot;
        droid     : ISlot;
        gripper   : ISlot;
        protector : ISlot;
        weapon1   : ISlot;
        weapon2   : ISlot;
        weapon3   : ISlot;
        weapon4   : ISlot;
        weapon5   : ISlot;
        artifact1 : ISlot;
        artifact2 : ISlot;
        artifact3 : ISlot;
        artifact4 : ISlot;
        target    : any;
        boost     : number;
    },
    nodes : Array<Cargo>
}

class Ship {

    async explore(): Promise<IShipDetails>;

    async radar(): Promise<any>;

    async scan(uuid: string): Promise<any>;

    async equip(slot: string, uuid: string);

    async unequip(slot: string);

    async landing(uuid: string);

    async move(x: number, y: number);

    async grab(uuid: string);

    async drop(uuid: string);

    async warp(uuid: string);

    async attack(target: string, weapons: Array<number>);   

    async escape();

    async fuel();

    async repair();

    async accept(uuid: string, count?: number);

    async transfer(uuid: string, type: string);

    async apply(type: CommandType, payload?: any);

}

```

### **Methods**
``` javascript
explore(): Promise<IShipDetails>
[ACCESS_DENIED]
```
Method returns ship details.
***
``` javascript
radar(): Promise<any>
[ACCESS_DENIED, NO_RADAR]
```
Method returns simple data (only necessary data, if you want to see full details, pls see .scan) about space objects near you.
``` typescript
[NO_RADAR]
// it means that your [RADAR] is not equipped
// please check 'body.radar' slot on your ship
```
***
``` javascript
scan(uuid: string): Promise<any>
[ACCESS_DENIED, NO_TARGET, NO_RADAR, LOCATION_SHOULD_BE_SYSTEM]
```
Method returns full data about a space object if your <a href="equipment">scanner</a> is stronger than its <a href="equipment">protector</a> The distance depends on the power of <a href="equipment">radar</a>.
``` typescript
[NO_TARGET]
// it means that you're trying to scan non-existent 
// object in space
[NO_RADAR]
// it means that your [RADAR] is not equipped
// please check 'body.radar' slot on your ship
[LOCATION_SHOULD_BE_SYSTEM]
// it means that you must be in space
// if you want to scan something
```
***
``` javascript
equip(slot: string, uuid: string)
[ACCESS_DENIED, CANT_EQUIP]
```
Method equips specified <a href="equipment">equipment</a> to specified slot.
> This method doesn't work for [<a href="equipment">HULL</a>] equipment, to change [<a href="equipment">HULL</a>] equipment you should use the corresponding service in the Scientific Station.
``` typescript
[CANT_EQUIP]
// it means you're sending the wrong slot name or the cargo with the specified id does not exist
```
***
``` javascript
unequip(slot: string)
[ACCESS_DENIED, CANT_UNEQUIP]
```
Method dismantles a specified slot. 
> This method doesn't work for [<a href="equipment">HULL</a>], to change [<a href="equipment">HULL</a>] you should use the corresponding service in the Scientific Station. 
``` typescript
[CANT_UNEQUIP]
// it means you're sending the wrong slot name
```
***
``` javascript
landing(uuid: string)
[ACCESS_DENIED, CANT_LANDING, LOCATION_SHOULD_BE_SYSTEM]
```
Method initiates the procedure of landing on the <a href="planet">planet</a> or <a href="station">station</a>. 
``` typescript
[CANT_LANDING]
// it means that the distance between the ship and a target should be less than 50.
[LOCATION_SHOULD_BE_SYSTEM]
// it means that you should use this method only in space
```
***
``` javascript
move(x: number, y: number)
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM]
```
Method initiates the process of moving the ship. ([Watch](https://www.youtube.com/watch?v=0NBBoC0eAr4))
> Affected: `Ship`  
> Formula: `Speed = (Hull.TOTAL_HP - Hull.WEIGHT) / Hull.TOTAL_HP * Engine.SPEED * 0.8 + Engine.SPEED * 0.2`
``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// it means that you should use this method only in space
```
***
``` javascript
grab(uuid: string)
[ACCESS_DENIED, NOT_READY, NOT_CARGO, OUT_OF_RANGE, 
GRIPPER_DOESNT_EXIST, NOT_ENOUGH_POWER]
```
Grab <a href="cargo">cargo</a> from the space. ([Watch](https://www.youtube.com/watch?v=jf-UE72DSA4))
``` typescript 
[NOT_READY]
// it means that you should use grab only one time per 1000ms
[NOT_CARGO]
// it means that the uuid is not a Cargo
[OUT_OF_RANGE]
// it means that the distance between your ship and the cargo 
// must be less than 100
[GRIPPER_DOESNT_EXIST]
// it means that your [GRIPPER] is not euqipped,
// please check 'body.gripper' slot on your ship
[NOT_ENOUGH_POWER]
// it means that your [GRIPPER] equipment must have a [traction]
// modifier greater than the size of the cargo you want to grab
``` 
***
``` javascript
drop(uuid: string)
[ACCESS_DENIED, CANT_DROP, LOCATION_SHOULD_BE_SYSTEM]
```
Drop <a href="cargo">cargo</a> from the ship.
***
``` javascript
warp(uuid: string)
[ACCESS_DENIED, INCORRECT_DATA, ENGINE_NOT_EXIST, NOT_ENOUGH_POWER,
INCORRECT_POSITION, LOCATION_SHOULD_BE_SYSTEM]
```
Warp to another star <a href="system">system</a>.
***
``` javascript
attack(target: string, weapons: Array<number>)
[ACCESS_DENIED, CANT_ATTACK, ZERO_WEAPONS, LOCATION_SHOULD_BE_SYSTEM]
```
Attack the target with specified <a href="equipment">weapons</a>.
***
``` javascript
escape()
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET]
```
Escape from the current <a href="planet">planet</a>.
***
``` javascript
fuel()
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
NO_TANK, NOT_ENOUGH_MONEY]
```
Fill a full <a href="equipment">tank</a>. Consume 10 credits for each unit of volume.
***
``` javascript
repair()
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
NO_HULL, NOT_ENOUGH_MONEY]
```
Repair the <a href="equipment">hull</a>. Consumes 1 credit for each missing point. 
***
``` javascript
accept(uuid: string, count?: number)
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
DEAL_DOESNT_EXIST, NO_REQUIRED_ITEM, INCORRECT_COUNT, NOT_ENOUGH_MONEY]
```
Accept the deal on a <a href="planet">planet</a>, if you want to buy/sell <a href="minerals">minerals</a>, you can specify their quantity.
***
``` javascript
transfer(uuid: string, type: string)
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, INCORRECT_OWNERSHIP, 
CARGO_DOESNT_EXIST, CURRENTLY_EQUIPPED]
```
Transfer <a href="cargo">cargo</a> from your ship to the <a href="planet">planet</a> you own.
***
``` javascript
apply(type: CommandType, payload?: any)
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET]
```
Apply a specific command in a specific place.

```typescript
export enum CommandType {
    INFO           = 'INFO',
    DEPOSIT        = 'DEPOSIT',
    DEPOSIT_CLOSE  = 'DEPOSIT_CLOSE',
    CREDIT         = 'CREDIT',
    CREDIT_REPAY   = 'CREDIT_REPAY',
    GET_EMBRYO     = 'GET_EMBRYO',
    GET_VIRUS      = 'GET_VIRUS',
    COLONIZATION   = 'COLONIZATION',
    EXTERMINATION  = 'EXTERMINATION'
}
```