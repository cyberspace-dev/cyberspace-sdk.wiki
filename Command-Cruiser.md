### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/62/1/preload.png)

Can be upgraded from <a href="Cruiser">Cruiser</a> 10+ level. Command Cruiser - captain's ship capable of controlling a group of ships, improves the characteristics of ships in the group, can instantly teleport group members to itself from anywhere in space.

### **Slots**
| Slot | Type | Max Level |
| - | - | - |
| ENGINE | 2202 | 8 |
| TANK | 2203 | 8 |
| RADAR | 2204 | 8 |
| SCANNER | 2205 | 8 |
| DROID | 2206 | 5 |
| GRIPPER | 2207 | 5 |
| PROTECTOR | 2208 | 5 |
| WEAPON1 | 22093 | 5 |
| WEAPON2 | 22093 | 5 |
| WEAPON3 | 0 | 0 |
| WEAPON4 | 0 | 0 |
| WEAPON5 | 0 | 0 |
| ARTIFACT1 | 2210 | 1 |
| ARTIFACT2 | 2210 | 1 |
| ARTIFACT3 | 2210 | 1 |
| ARTIFACT4 | 2210 | 1 |

### **Types**

``` typescript
export enum T64Cruiser {
    CRUISER_BATTLE = 641,
    CRUISER_COMMAND = 642
}
```

### **Abilities** (can be learned by ship.learn)

| Type | Usage | Points | Name | Description | Power | Cool down |
| - | - | - | - | - | - | - |
| 6421 | Active | 1 | Group | Creates a group that allows you to group ships. | 0 | 0 |