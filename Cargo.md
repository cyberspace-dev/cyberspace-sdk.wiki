### **Description**

Cargo is something that you can grab and transfer to another point for your needs or you can improve your ship's technique characteristics by equip it.

More generally, cargo refers to goods or produce being conveyed – generally for commercial gain. Container units, designed as reusable carriers to facilitate unit load handling of the goods contained.

In the game model cargo is a dropped equipment into space (someone drop it or just spacecraft was destroyed) wrapped into container or just abandoned asteroid's part that was appeared when asteroid was somehow destroyed. 

### **Specification**

* [X] Targetable
* [ ] Movable
* [ ] Place for landing

### **Types**

```typescript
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
```

```typescript
CargoType.MINERALS
```
Means that the cargo is a mineral or something else that cannot bring you some profit except for merchant benefits.

```typescript
[CargoType.CORPUS, CargoType.ENGINE, CargoType.TANK, CargoType.RADAR, 
CargoType.SCANNER, CargoType.DROID, CargoType.GRIPPER, CargoType.PROTECTOR, 
CargoType.WEAPON, CargoType.ARTIFACT]
```
Means that the cargo is a some sort of technique thing that can bring you not only some merchant benefits, but also can somehow improve your ship's characteristics. You can equip that type of cargo on your <a href="ship">ship</a> by calling specified method.

### **Structure**

Each cargo gratify to the same structure
```typescript
interface ICargoDetails {
    uuid: string,
    type: string,
    owner: string,
    body: {
        vector  : {x: number, y: number, a: number},
        view    : string;
        size    : number;
        gen     : number;
        type    : CargoType;
        mods    : Array<{name: string, value: number};
    },
    nodes: Array<Ship | Cargo>
}
```

### **Lifecycle**

It should be noted that any cargo can be destroyed if and only if it situated in open space only. In that case `size` specification is represent the health points of current cargo. By using a weapon on your ship you can destroy cargo by calling `Ship.attack()` method one or several times.

For example, if cargo `size` specification has 9 points and your ship's weapon `attack` specification has 5 points, so after the first attack `size` specification will be 4 points and after the second attack the cargo will be fully destroyed.

In not open space each cargo is permanent and undestroyable.