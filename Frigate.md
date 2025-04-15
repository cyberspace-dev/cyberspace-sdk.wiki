### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/62/1/preload.png)

Can be upgraded from <a href="Ship">Shuttle</a> 5+ level. Frigate - ship designed for combat at medium range, medium durability. Moves at medium speed and has laser weapons.

### **Slots**
| Slot | Type | Max Level |
| - | - | - |
| ENGINE | 2202 | 4 |
| TANK | 2203 | 4 |
| RADAR | 2204 | 4 |
| SCANNER | 2205 | 4 |
| DROID | 2206 | 4 |
| GRIPPER | 2207 | 4 |
| PROTECTOR | 2208 | 4 |
| WEAPON1 | 22092 | 4 |
| WEAPON2 | 22092 | 4 |
| WEAPON3 | 22092 | 4 |
| WEAPON4 | 0 | 0 |
| WEAPON5 | 0 | 0 |
| ARTIFACT1 | 0 | 0 |
| ARTIFACT2 | 0 | 0 |
| ARTIFACT3 | 0 | 0 |

### Types

``` typescript
export enum T6Ship {
    SHUTTLE = 61,
    DESTROYER = 62,
    FRIGATE = 63,
    CRUISER = 64,
    DREADNOUGHT = 65,
    INTERCEPTOR = 66,
    CORVETTE = 67,
    CORSAIR = 68
}
```

### **Abilities** (can be learned by ship.learn)

| Type | Usage | Points | Name | Description | Power | Cool down |
| - | - | - | - | - | - | - |
| 631 | Passive | 2 | Booster | Provides 100/250 power and 5/15 speed, also provides on second point 50 attack range. | 0 | 0 |
| 631 | Passive | 1 | Shield | Redirects the core's energy flow to the shield, giving +10% damage absorption and +300 power | 0 | 0 |