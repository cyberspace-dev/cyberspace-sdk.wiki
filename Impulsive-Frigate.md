### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/62/1/preload.png)

Can be upgraded from <a href="Frigate">Frigate</a> 10+ level. Tactical Frigate - powerful medium-range tactical ship designed to disable enemy ships.

### **Slots**
| Slot | Type | Max Level |
| - | - | - |
| ENGINE | 2202 | 7 |
| TANK | 2203 | 7 |
| RADAR | 2204 | 8 |
| SCANNER | 2205 | 8 |
| DROID | 2206 | 6 |
| GRIPPER | 2207 | 6 |
| PROTECTOR | 2208 | 5 |
| WEAPON1 | 22092 | 5 |
| WEAPON2 | 22092 | 5 |
| WEAPON3 | 22092 | 5 |
| WEAPON4 | 22091 | 0 |
| WEAPON5 | 22091 | 0 |
| ARTIFACT1 | 2210 | 1 |
| ARTIFACT2 | 2210 | 1 |
| ARTIFACT3 | 2210 | 1 |
| ARTIFACT4 | 2210 | 1 |

### Types

``` typescript
export enum T63Frigate {
    FRIGATE_TACTICAL = 631,
    FRIGATE_IMPULSIVE = 632
}
```

### **Abilities** (can be learned by ship.learn)

| Type | Usage | Points | Name | Description | Power | Cool down |
| - | - | - | - | - | - | - |
| 63291 | Active | 1 | Blink | Directs the core's energy flow to the engines and teleports the ship to a specified point within a 1000 radius | 100 | 60 |