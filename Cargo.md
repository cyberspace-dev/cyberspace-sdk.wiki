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
CargoType.RESOURCE
```
Means that the cargo is a mineral or something else that cannot bring you some profit except for merchant benefits.

```typescript
CargoType.EQUIPMENT
```
Means that the cargo is a some sort of technique thing that can bring you not only some merchant benefits, but also can somehow improve your ship's characteristics. You can equip that type of cargo on your ship by calling `Ship.equip()` method.

### **SubTypes**

```typescript
[CargoType.RESOURCE]

CargoSubType.MINERALS
```
There is only one subtype for `CargoType.RESOURCE`. That type called mineral and means some type of resources that can represent abandoned asteroids' parts or can be produced by planets or another game's players.

```typescript
[CargoType.EQUIPMENT]

CargoSubType.CORPUS
CargoSubType.ENGINE
CargoSubType.TANK
CargoSubType.RADAR
CargoSubType.SCANNER
CargoSubType.DROID
CargoSubType.GRIPPER
CargoSubType.PROTECTOR
CargoSubType.WEAPON
CargoSubType.ARTIFACT
```
Each subtype of type `CargoType.EQUIPMENT` represent some part of the ship and somehow improves its technique characteristics.

### **Structure**

Each cargo gratify to the same structure
```typescript
interface ICargoStructure {
    size         : number;
    generation   : number;
    cargoType    : CargoType;
    cargoSubType : CargoSubType;
    modifiers    : IModifier[];
}
```

### **Lifecycle**

It should be noted that any cargo can be destroyed if and only if it situated in open space only. In that case `size` specification is represent the health points of current cargo. By using a weapon on your ship you can destroy cargo by calling `Ship.attack()` method one or several times.

For example, if cargo `size` specification has 9 points and your ship's weapon `attack` specification has 5 points, so after the first attack `size` specification will be 4 points and after the second attack the cargo will be fully destroyed.

In not open space each cargo is permanent and undestroyable.