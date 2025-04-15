### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/62/1/preload.png)

Can be upgraded from <a href="Ship">Shuttle</a> 5+ level. Destroyer - strong ship designed for close combat, able to withstand a lot of damage. Moves slowly and has heavy weapons.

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
| WEAPON1 | 22091 | 4 |
| WEAPON2 | 22091 | 4 |
| WEAPON3 | 22091 | 4 |
| WEAPON4 | 0 | 0 |
| WEAPON5 | 0 | 0 |
| ARTIFACT1 | 0 | 0 |
| ARTIFACT2 | 0 | 0 |
| ARTIFACT3 | 0 | 0 |
| ARTIFACT4 | 0 | 0 |

### **Types**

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
| 621 | Passive | 3 | Turret | Creates an additional weapon that deals (25,50,100) fragmentary damage automatically to targets within 500 radius | 0 | 1 |
| 622 | Passive | 1 | Structure 1 | Increases an additional +250 HULL_STRUCTURE_TOTAL | 0 | 0 |
| 623 | Passive | 1 | Structure 2 | Increases an additional +500 HULL_STRUCTURE_TOTAL | 0 | 0 |
| 624 | Passive | 1 | Structure 3 | Increases an additional +1000 HULL_STRUCTURE_TOTAL | 0 | 0 |
| 625 | Active | 1 | Endure | Increases damage absorption to 20% and gives +5 defense for 15 seconds | 50 | 100 |
| 626 | Active | 1 | Blast | Fires a projectile charged with antimatter that deals 150 damage and slows the enemy by 20% for 5 seconds| 50 | 30 |
| 627 | Active | 1 | Blind | Blinds enemy for 10 seconds and deals 300 damage | 100 | 60 |
| 628 | Passive | 1 | Defense | Increases defense +10 HULL_DEFENSE | 0 | 0 |