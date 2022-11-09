NOT IMPLEMENTED YET

### **Slots**
| Slot | Type | Max Level |
| - | - | - |
| ENGINE | 2202 | 6 |
| TANK | 2203 | 6 |
| RADAR | 2204 | 7 |
| SCANNER | 2205 | 7 |
| DROID | 2206 | 5 |
| GRIPPER | 2207 | 5 |
| PROTECTOR | 2208 | 5 |
| WEAPON1 | 22091 | 8 |
| WEAPON2 | 22091 | 8 |
| WEAPON3 | 22091 | 8 |
| WEAPON4 | 22091 | 8 |
| WEAPON5 | 22091 | 8 |
| ARTIFACT1 | 2210 | 1 |
| ARTIFACT2 | 2210 | 1 |
| ARTIFACT3 | 2210 | 1 |
| ARTIFACT4 | 2210 | 1 |

### **Types**

``` typescript
export enum T65Dreadnought {
    DREADNOUGHT_MASSIVE = 651,
    WARSHIP = 652
}
```

### **Abilities** (can be learned by ship.learn)

| Type | Usage | Points | Name | Description | Power | Cool down |
| - | - | - | - | - | - | - |
| 6521 | Active | 1 | Group | Creates a group that allows you to group ships. | 0 | 0 |
| 65293 | Active | 1 | Stargate | Opens temporary stargate to relocate ships into the other system. | 50 | 120 |