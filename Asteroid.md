### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/68/1/preload.png)

Asteroids are minor planets, especially of the inner star system. Larger asteroids have also been called planetoids. These terms have historically been applied to any astronomical object orbiting the Sun that did not resemble a planet-like disc and was not observed to have characteristics of an active comet such as a tail.

### **Specification**

* [X] Targetable
* [X] Moving / Movable
* [ ] Place for landing

### **Abilities**

Collision ([Watch](https://www.youtube.com/watch?v=0kkFFAMd1Nw))  
An asteroid collides with a celestial body and falls asunder into many minerals causing damage to the target.

> Affected: `Ship / Star / Planet`  
> Formula: `Damage = Asteroid Size`

### **Types**

``` typescript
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
```