### **Description**

A starship, starcraft or interstellar spacecraft is a theoretical spacecraft designed for traveling between planetary systems, as opposed to an aerospace-vehicle designed for orbital spaceflight or interplanetary travel.

### **Specification**

* [X] Targetable
* [X] Movable
* [ ] Place for landing

### **Abilities**

_Move_ ([Watch](https://www.youtube.com/watch?v=CFD3oTbBbeU))  

Ship moves between two points in space.

> Affected: `Ship`  
> Formula: `Speed = (Corpus.TOTAL_HP - Corpus.WEIGHT) / Corpus.TOTAL_HP * Engine.SPEED * 0.8 + Engine.SPEED * 0.2`

_Escape_ ([Watch](https://www.youtube.com/watch?v=I4eihhDhAns))

Ship takes off from the planet into space.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Landing_ ([Watch](https://www.youtube.com/watch?v=ufUPD6N3Qz4))

Ship enters the atmosphere of the planet.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Drop_ ([Watch](https://www.youtube.com/watch?v=iF6zHsvJWV8))

Drop cargo into the space.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Grab_ ([Watch](https://www.youtube.com/watch?v=HsYX9_u03Xs))

Grab cargo from the space.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Warp_ ([Watch](https://www.youtube.com/watch?v=qZhKwpeyYyo))

Warp to another star system.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Attack_ ([Watch](https://www.youtube.com/watch?v=nZ-fggI_AS4))

Attack target with selected weapon.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

### **Types**

``` typescript
enum CargoType {
    MINERALS = 'MINERALS',
    CORPUS = 'CORPUS',
    ENGINE = 'ENGINE',
    TANK = 'TANK',
    RADAR = 'RADAR',
    SCANNER = 'SCANNER',
    DROID = 'DROID',
    GRIPPER = 'GRIPPER',
    PROTECTOR = 'PROTECTOR',
    WEAPON = 'WEAPON',
    ARTIFACT = 'ARTIFACT'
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
        corpus    : ISlot;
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
    // usable anywhere
    async radar(): Promise<any>
    async scan(uuid: string): Promise<any>;
    async equip(slot: string, uuid: string);
    async unequip(slot: string);

    // usable in the space
    async landing(uuid: string);
    async move(x: number, y: number);
    async grab(uuid: string);
    async drop(uuid: string);
    async warp(uuid: string);
    async attack(target: string, weapons: Array<number>);   

    // usable on the planet
    async escape();
    async fuel();
    async repair();
    async accept(uuid: string, count?: number);

    // usable only on your own planet
    async transfer(uuid: string, type: string);

    // usable in the specific places (Planet | BusinessStation | ScientificStation)
    async apply(type: string, payload?: any);
}

```

### **Methods**
***
``` javascript
radar(): Promise<any>
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_RADAR, NO_RADAR]
```
Method returns simple data (only necessary data, if you want to see full details pls see .scan) about space objects near you. The distance depends on the power of the equipment.
***
``` javascript
scan(uuid: string): Promise<any>
```
Potential errors 
``` javascript
[ACCESS_DENIED, NO_TARGET, NO_RADAR, LOCATION_SHOULD_BE_SYSTEM]
```
Method returns full data about a space object if your scanner is stronger than its protector. The distance depends on the power of radar.
***
``` javascript
equip(slot: string, uuid: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_EQUIP]
```
Method equips specified equipment to specified slot. This method doesn't work for corpus, to change corpus you should use the corresponding service in the PilotStation (not implemented yet).
***
``` javascript
unequip(slot: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_UNEQUIP]
```
Method dismantles specified slot. This method doesn't work for corpus, to change corpus you should use the corresponding service in the PilotStation (not implemented yet).
***
``` javascript
landing(uuid: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_LANDING, LOCATION_SHOULD_BE_SYSTEM]
```
Method calls the procedure of landing on the planet or station. Distance between ship and target should be less than 50.
***
``` javascript
move(x: number, y: number)
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM]
```
Method initiates the process of moving the ship.
***
``` javascript
grab(uuid: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_GRAB, LOCATION_SHOULD_BE_SYSTEM]
```
Grab cargo from the space.
***
``` javascript
drop(uuid: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_DROP, LOCATION_SHOULD_BE_SYSTEM]
```
Drop the cargo from the ship.
***
``` javascript
warp(uuid: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, INCORRECT_DATA, ENGINE_NOT_EXIST, NOT_ENOUGH_POWER,
INCORRECT_POSITION, LOCATION_SHOULD_BE_SYSTEM]
```
Warp to another star system.
***
``` javascript
attack(target: string, weapons: Array<number>)
```
Potential errors 
``` javascript
[ACCESS_DENIED, CANT_ATTACK, ZERO_WEAPONS, LOCATION_SHOULD_BE_SYSTEM]
```
Attack the target by specified weapons.
***
``` javascript
escape()
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET]
```
Escape from the current planet.
***
``` javascript
fuel()
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
NO_TANK, NOT_ENOUGH_MONEY]
```
Fill a full tank. Consume 10 credits for each unit of volume.
***
``` javascript
repair()
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
NO_CORPUS, NOT_ENOUGH_MONEY]
```
Repair the corpus. Consume 1 credit for each unit of missing point. 
***
``` javascript
accept(uuid: string, count?: number)
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
DEAL_DOESNT_EXIST, NO_REQUIRED_ITEM, INCORRECT_COUNT, NOT_ENOUGH_MONEY]
```
Accept the deal on the planet, if you want to buy/sell minerals you can specify their quantity.
***
``` javascript
transfer(uuid: string, type: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, INCORRECT_OWNERSHIP, CARGO_DOESNT_EXIST]
```
Transfer cargo from your ship to the planet owned by you.
***
``` javascript
apply(type: string, payload?: any)
```
Potential errors 
``` javascript
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET]
```
Apply specific command in the specific place.

```typescript
export enum CommandType {
    COLONIZATION = 'COLONIZATION',
    EXTERMINATION = 'EXTERMINATION',
    INFO = 'INFO',
    DEPOSIT = 'DEPOSIT',
    DEPOSIT_CLOSE = 'DEPOSIT_CLOSE',
    CREDIT = 'CREDIT',
    CREDIT_REPAY = 'CREDIT_REPAY',
    EXCHANGE = 'EXCHANGE',
    EXCHANGE_CANCEL = 'EXCHANGE_CANCEL',
    GET_EMBRYO = 'GET_EMBRYO',
    GET_VIRUS = 'GET_VIRUS'
}
```