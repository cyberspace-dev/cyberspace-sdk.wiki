### **Description**

Cargo is something that you can grab and transfer to another point for your needs, or you can improve your ship's performance capability by equipping it.

In essence, cargo refers to goods or produce being transported – generally for commercial profit.

In the game model cargo is some type of equipment dropped into space (in case someone dropped it or a spacecraft was destroyed), encased in a container, or just an abandoned asteroid's part that appeared when an asteroid was somehow destroyed. 

### **Specification**

* [X] Targetable
* [ ] Moving / Movable
* [ ] Place for landing

### **Types**

```typescript
export enum TObject {
    SYSTEM = 1,
    CARGO = 2,
    ASTEROID = 3,
    PLANET = 4,
    STATION = 5,
    SHIP = 6,
    TRAP = 7,
    ROCKET = 8,
    DRONE = 9
}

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

interface IBCargo {
    uuid  : string,
    type  : TObject,
    owner : string,
    body: {
        vector  : {x: number, y: number, a: number},
        view    : string;
        size    : number;
        gen     : number;
        type    : CargoType;
        mods    : Array<{name: string, value: number};
    }
}
```

```typescript
CargoType.MINERALS
```
This means that cargo is a mineral or something else that cannot provide any benefits except for commercial profit.

```typescript
[CargoType.HULL, CargoType.ENGINE, CargoType.TANK, CargoType.RADAR, 
CargoType.SCANNER, CargoType.DROID, CargoType.GRIPPER, CargoType.PROTECTOR, 
CargoType.WEAPON, CargoType.ARTIFACT]
```
This means that cargo is some sort of a technical thing that can provide not only some commercial benefits, but can also somehow improve your ship's characteristics. You can equip that type of cargo on your ship by calling a specified method.

### **Lifecycle**

It should be noted that any cargo can be destroyed if and only if it is situated in open space. In that case `size` specification represents the health points of a current cargo. By using a weapon on your ship you can destroy the cargo by calling `Ship.attack()` method one or several times.

For example, if cargo size specification has 9 points and your ship's weapon attack specification has 5 points, after the first attack cargo `size` specification will become 4 points and after the second attack the cargo will be fully destroyed.

Out of open space each cargo is permanent and indestructible.
