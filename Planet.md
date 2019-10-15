### **Description**

A planet is an astronomical body orbiting a star or stellar remnant that is massive enough to be rounded by its own gravity, is not massive enough to cause thermonuclear fusion, and has cleared its neighbouring region of planetesimals.

### **Specification**

* [ ] Targetable
* [X] Movable
* [X] Place for landing

### **Abilities**

_Orbital Rotation_ ([Watch](https://www.youtube.com/watch?v=H0-0eLuvLIE))  

The planet rotates in orbit around its <a href="star">Star</a>

> Affected: `Planet`  
> Formula: `Speed = 0.02 / Radius`

_Population Growth_

The planet generates +1 million population and produced minerals every 20 minutes.

> Affected: `Planet`  
> Formula: `Minerals += population (every 20 mins)`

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

interface IDeal {
    uuid: string,
    type: string,
    price: number,
    
    expected?: CargoType,
    target?: string,
    count?: string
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
        deals   : Array<IDeal>;
        ctzn    : number,
        radius  : number
    },
    nodes : Array<Ship | Cargo>
}

class Planet extends Base {
    async explore(): Promise<IPlanetDetails>;
    async make(type: CargoType, level: number): Promise<string>;
    async sell(price: number, target: string): Promise<string>;
    async buy(price: number, expected: string, count: number): Promise<string>;
    async close(uuid: string);
}

```

### **Methods**
***
``` javascript
make(type: CargoType, level: number): Promise<string>
```
Potential errors 
``` javascript
[ACCESS_DENIED, MINERALS_ARE_MISSING, NOT_ENOUGH_MINERALS]
```
Method calls the procedure for creating a <a href="cargo">cargo</a> with the specified type and generation and returns uuid of the <a href="cargo">cargo</a>. Consumes <a href="minerals">minerals</a>. Declared amount of <a href="minerals">minerals</a> must be on the planet at the time the method is called. The quantity is shown in the table below.

| Quality  | Level | Amount |
| - | - | - |
| Trash  | 1 | 200 |
| Low  | 2  | 800 |
| Medium | 3 | 1600 |
| High | 4 | 3200 |
| Best | 5 | 6400 |
| Perfect | 6 | 12800 |
| Ultra | 7 | 25600 |
| Incredible | 8 | 51200 |
***
``` javascript
sell(target: string, price: number): Promise<string>
```
Potential errors 
``` javascript
[ACCESS_DENIED, CARGO_DOESNT_EXIST]
```
Method creates a deal for the sale of <a href="cargo">cargo</a> on the planet with the specified uuid (target) and price. Returns uuid of the deal.
***
``` javascript
buy(expected: CargoType, price: number, count?: number): Promise<string>
```
Potential errors 
``` javascript
[ACCESS_DENIED]
```
Method creates a deal for the purchase of <a href="cargo">cargo</a> on the planet with the specified uuid (target) and price. Returns uuid of the deal.
***
``` javascript
close(uuid: string)
```
Potential errors 
``` javascript
[ACCESS_DENIED, DEAL_DOESNT_EXIST]
```
Method closes a deal by uuid.

### **Commands (can be executed by ship.apply)**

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