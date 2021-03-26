### **Description**

A starship, starcraft or interstellar spacecraft is a theoretical spacecraft designed for traveling between planetary systems, as opposed to an aerospace-vehicle designed for orbital spaceflight or interplanetary travel.

### **Specification**

* [X] Targetable
* [X] Moving / Movable
* [ ] Place for landing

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

interface IAttackResult {
    status: boolean, 
    reason: string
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

interface IEntityModel {
    uuid    : string,
    type    : string,
    owner   : string,
    body    : IShipStructure | IPlanetStructure | IAsteroidStructure |
        ICargoStructure | IBusinessStationStructure | IScientificStationStructure,
    nodes?  : Array<IEntityModel>,
    parent? : {uuid: string, type: string}
}

class Ship {

    async explore(): Promise<IShipDetails>;

    async radar(): Promise<IEntityModel>;

    async scan(uuid: string): Promise<IEntityModel>;

    async equip(slot: string, uuid: string);

    async unequip(slot: string);

    async landing(uuid: string);

    async move(x: number, y: number);

    async grab(uuid: string);

    async drop(uuid: string);

    async warp(uuid: string);

    async attack(uuid: string, weapons: Array<number>): Promise<Array<IAttackResult>>;   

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
The method returns <a href="ship">SHIP</a> details.
***
``` javascript
radar(): Promise<IEntityModel>
[ACCESS_DENIED, NO_RADAR]
```
The method returns simple data (only necessary data, if you want to see full details, pls see .scan) about space objects near you.
``` typescript
[NO_RADAR] 
// Your [RADAR] is not equipped, please check 'body.radar' slot on your [SHIP]
```
***
``` javascript
scan(uuid: string): Promise<IEntityModel>
[ACCESS_DENIED, NO_RADAR, NO_TARGET, NOT_ENOUGH_POWER_OR_DISTANCE]
```
The method returns full data about a space object if your <a href="equipment">SCANNER</a> is stronger than its <a href="equipment">PROTECTOR</a>. The distance depends on the power of <a href="equipment">RADAR</a>.
``` typescript
[NO_RADAR]
// Your [RADAR] is not equipped, please check 'body.radar' slot on your [SHIP]
[NO_TARGET]
// You're trying to scan non-existent object in space
[NOT_ENOUGH_POWER_OR_DISTANCE]
// Your [RADAR] doesn't have enough power or distance
```
***
``` javascript
equip(slot: string, uuid: string)
[ACCESS_DENIED, INCORRECT_CARGO_TYPE]
```
The method equips specified <a href="equipment">EQUIPMENT</a> to specified slot.
> This method doesn't work for <a href="equipment">HULL</a> equipment, to change <a href="equipment">HULL</a> equipment you should use the corresponding service in the <a href="scientific-station">SCIENTIFIC STATION</a>.
``` typescript
[INCORRECT_CARGO_TYPE]
// You're sending incorrect slot or the [CARGO] with the specified uuid does not exist
```
***
``` javascript
unequip(slot: string)
[ACCESS_DENIED, CANT_UNEQUIP_HULL, SLOT_IS_EMPTY]
```
The method dismantles a specified slot. 
> This method doesn't work for <a href="equipment">HULL</a>, to change <a href="equipment">HULL</a> you should use the corresponding service in the <a href="scientific-station">SCIENTIFIC STATION</a>. 
``` typescript
[CANT_UNEQUIP_HULL]
// You're trying to unequip [HULL] please see the corresponding service in the [SCIENTIFIC STATION]
[SLOT_IS_EMPTY]
// You're trying to unequip empty slot.
```
***
``` javascript
landing(uuid: string)
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM, CANT_LANDING]
```
The method initiates the procedure of landing on the <a href="planet">PLANET</a> or <a href="stations">STATION</a>. ([Watch](https://www.youtube.com/watch?v=DKllNJD-nVs)) 
``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// You should use this method only in space
[CANT_LANDING]
// The distance between the [SHIP] and a target should be less than 50.
```
***
``` javascript
move(x: number, y: number)
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM, CARGO_TOO_HEAVY]
```
The method initiates the process of moving the <a href="ship">SHIP</a>. ([Watch](https://www.youtube.com/watch?v=0NBBoC0eAr4))
> Affected: `Ship`  
> Formula: `Speed = (Hull.TOTAL_HP - Hull.WEIGHT) / Hull.TOTAL_HP * Engine.SPEED * 0.8 + Engine.SPEED * 0.2`
``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// You should use this method only in space
[CARGO_TOO_HEAVY]
// The sum of the sizes of the [EQUIPMENT] on the [SHIP] should not exceed the [TOTAL_HP] of your [HULL]
// Check body.mods of your [HULL]
```
***
``` javascript
grab(uuid: string)
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM, NOT_CARGO, 
OUT_OF_RANGE, GRIPPER_DOESNT_EXIST, NOT_ENOUGH_POWER]
```
The method grabs <a href="cargo">CARGO</a> from the space. ([Watch](https://www.youtube.com/watch?v=jf-UE72DSA4))

> If you want to grab [MINERALS] but the power (traction) of your [GRIPPER] is not enough then you can use the .attack method to split them into smaller pieces. Example: ship.attack('uuid', [1]);

``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// You should use this method only in space 
[NOT_CARGO]
// The uuid is not a [CARGO]
[OUT_OF_RANGE]
// The distance between your [SHIP] and the [CARGO] must be less than 100
[GRIPPER_DOESNT_EXIST]
// Your [GRIPPER] is not equipped, please check 'body.gripper' slot on your [SHIP]
[NOT_ENOUGH_POWER]
// Your [GRIPPER] equipment must have a [traction] modifier greater than the size of the [CARGO]
``` 
***
``` javascript
drop(uuid: string)
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM, CANT_DROP]
```
The method drops <a href="cargo">CARGO</a> from the <a href="ship">SHIP</a>. ([Watch](https://www.youtube.com/watch?v=J4CoNlh9gy8))
``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// You should use this method only in space
[CANT_DROP]
// You can't drop a [CARGO] because it's currently equipped, please unequip and try again
```
***
``` javascript
warp(uuid: string)
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM, INCORRECT_DATA, 
ENGINE_NOT_EXIST, NOT_ENOUGH_POWER, INCORRECT_POSITION]
```
The method warps to another star <a href="system">SYSTEM</a>. ([Watch](https://www.youtube.com/watch?v=qcMMSCskKZc))
``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// You should use this method only in space
[INCORRECT_DATA]
// You're trying to warp to non-existent start
[ENGINE_NOT_EXIST]
// Your [ENGINE] is not equipped, please check 'body.engine' slot on your [SHIP]
[NOT_ENOUGH_POWER]
// Your [ENGINE] equipment must have a [warp] modifier greater than the distance between stars
[INCORRECT_POSITION]
// You must be in the correct position to warp, see error description
```
> How can I get the coordinates of star systems? Please see code below
``` typescript
const quadrant = await Sector.connect(Quadrants.FEDERATION);
const sector = await quadrant.sector('<your sector>, for example: PEGASUS');
console.log(sector);
```
***
``` javascript
attack(uuid: string, weapons: Array<number>): Promise<Array<IAttackResult>>
[ACCESS_DENIED, LOCATION_SHOULD_BE_SYSTEM, ZERO_WEAPONS]
```
The method attacks the target with specified <a href="equipment">WEAPON</a>. ([Watch](https://www.youtube.com/watch?v=XdKpRDNGOT8))
``` typescript
[LOCATION_SHOULD_BE_SYSTEM]
// You should use this method only in space
[ZERO_WEAPONS]
// You're sending incorrect array of [WEAPONS]
```
> Why array of weapons is incorrect ? <br> You should send slot indexes -> weapon[index], for example: [1,2,3] - if you want to use slots weapon1, weapon2, weapon3. If you want to attack with a single weapon please send array with only one index, for example: [1] or [3].

> Which reasons can be returned from the method if status is false ? <br> All of internal statuses described below.

``` typescript
[NOT_READY]
// You can use this [WEAPON] only once per period of time, see [countdown] modifier of your [WEAPON]
[TARGET_DOESNT_EXIST]
// You're sending incorrect uuid of the target
[NOT_ALLOWED]
// You're trying to attack target in protected system (GREEN), you can use method only in (RED) system
[OUT_OF_RANGE]
// Distance between your [SHIP] and target should be less then [distance] modifier of your [WEAPON]
```
***
``` javascript
escape()
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, CARGO_TOO_HEAVY]
```
The method escapes from the current <a href="planet">PLANET</a> or <a href="planet">STATION</a>. ([Watch](https://www.youtube.com/watch?v=Uf5IF5vN08k))
``` typescript
[LOCATION_SHOULD_BE_PLANET]
// You should use this method only on [PLANET] or [STATION]
[CARGO_TOO_HEAVY]
// The sum of the sizes of the [EQUIPMENT] on the [SHIP] should not exceed the [TOTAL_HP] of your [HULL]
// Check body.mods of your [HULL]
```
***
``` javascript
fuel()
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
NO_TANK, NOT_ENOUGH_MONEY]
```
The method fills a full <a href="equipment">TANK</a>. Method consumes 10 in-game coins for each unit of volume.
``` typescript
[LOCATION_SHOULD_BE_PLANET]
// You should use this method only on [PLANET] or [STATION]
[PLANET_IS_UNINHABITED]
// You're trying to fill-up on uninhabited [PLANET]
[NO_TANK]
// Your [TANK] equipment doesn't exist, please check 'body.tank' slot on your [SHIP]
[NOT_ENOUGH_MONEY]
// Your [SHIP] doesn't have enough in-game coins on the balance
```
***
``` javascript
repair()
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
NO_HULL, NOT_ENOUGH_MONEY]
```
The method repairs the <a href="equipment">HULL</a>. Method consumes 1 in-game coin for each missing point.
``` typescript
[LOCATION_SHOULD_BE_PLANET]
// You should use this method only on [PLANET] or [STATION]
[PLANET_IS_UNINHABITED]
// You're trying to fill-up on uninhabited [PLANET]
[NO_HULL]
// Your [HULL] equipment doesn't exist, please check 'body.tank' slot on your [SHIP]
[NOT_ENOUGH_MONEY]
// Your [SHIP] doesn't have enough in-game coins on the balance
```
***
``` javascript
accept(uuid: string, count?: number)
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, PLANET_IS_UNINHABITED, 
DEAL_DOESNT_EXIST, NO_REQUIRED_ITEM, INCORRECT_COUNT, NOT_ENOUGH_MONEY]
```
The method accepts the deal on a <a href="planet">PLANET</a>, if you want to buy/sell <a href="minerals">MINERALS</a>, you can specify their quantity.
``` typescript
[LOCATION_SHOULD_BE_PLANET]
// You should use this method only on [PLANET] or [STATION]
[PLANET_IS_UNINHABITED]
// You're trying to fill-up on uninhabited [PLANET]
[DEAL_DOESNT_EXIST]
// The specified deal does not exist
[NO_REQUIRED_ITEM]
// You do not have an item as expected for this deal
[INCORRECT_COUNT]
// You specified incorrect count
[NOT_ENOUGH_MONEY]
// Your [SHIP] doesn't have enough in-game coins on the balance
```
***
``` javascript
transfer(uuid: string, type: string)
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET, INCORRECT_OWNERSHIP, 
CARGO_DOESNT_EXIST, CURRENTLY_EQUIPPED]
```
Transfer <a href="cargo">CARGO</a> from your <a href="ship">SHIP</a> to the <a href="planet">PLANET</a> you own.
``` typescript
[LOCATION_SHOULD_BE_PLANET]
// You should use this method only on [PLANET] or [STATION]
[INCORRECT_OWNERSHIP]
// You can transfer equipment only to your own [PLANET].
[CARGO_DOESNT_EXIST]
// You are trying to transfer a non-existent [CARGO].
[CURRENTLY_EQUIPPED]
// You should unequip [CARGO] before you will be able to transfer it.
```
***
``` javascript
apply(type: CommandType, payload?: any)
[ACCESS_DENIED, LOCATION_SHOULD_BE_PLANET]
```
The method applies a specific command in a specific place.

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